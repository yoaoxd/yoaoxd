[Juan De Sousa](../README.md) / Platform engineering

# Building a Kubernetes platform from scratch on AWS, Azure and Google Cloud

A model loads its weights, passes a health check and serves its first prediction. Now take away the zone with the warm GPU. Can a second replica find the model, get credentials, start on another node and serve the next request before the client times out?

That is the test I would design for. The example is a public prediction API with private Kubernetes nodes, a private control plane and a model that takes time to load. I would start with **one cloud, one region and three zones** where the required hardware is available. Each cloud below is an independent implementation. Running three copies only makes sense if the business needs them and the team can operate them.

![A cloud load balancer forwards HTTPS to Kong, then the prediction API and a private GPU pool. GitHub Actions provisions the cloud, Flux reconciles the cluster and the model comes from private storage.](../assets/kubernetes-platform.svg)

I put the private foundation in [DevOps Helper](https://github.com/yoaoxd/devops-helper). Start with one of the three Terraform roots below. Each creates a **private Kubernetes API and private workers** with outbound NAT. The separate Kong installation starts with an **internal HTTPS load balancer**. The public prediction route later in this article is a design for a subsequent, explicitly reviewed change.

| Cloud | Network and cluster code | Terraform root and tests | Kong configuration |
| --- | --- | --- | --- |
| AWS | [EKS Auto Mode](https://github.com/yoaoxd/devops-helper/blob/main/terraform/modules/eks/main.tf) | [AWS stack](https://github.com/yoaoxd/devops-helper/tree/main/terraform/stacks/aws) | [Internal NLB](https://github.com/yoaoxd/devops-helper/blob/main/terraform/modules/kong/aws.yaml) |
| Azure | [AKS with Azure CNI Overlay](https://github.com/yoaoxd/devops-helper/blob/main/terraform/modules/aks/main.tf) | [Azure stack](https://github.com/yoaoxd/devops-helper/tree/main/terraform/stacks/azure) | [Internal Standard LB](https://github.com/yoaoxd/devops-helper/blob/main/terraform/modules/kong/azure.yaml) |
| Google Cloud | [Regional GKE with Dataplane V2](https://github.com/yoaoxd/devops-helper/blob/main/terraform/modules/gke/main.tf) | [GCP stack](https://github.com/yoaoxd/devops-helper/tree/main/terraform/stacks/gcp) | [Internal passthrough LB](https://github.com/yoaoxd/devops-helper/blob/main/terraform/modules/kong/gcp.yaml) |

[Setup guide and OIDC variables](https://github.com/yoaoxd/devops-helper/tree/main/terraform/stacks) · [Kong module](https://github.com/yoaoxd/devops-helper/tree/main/terraform/modules/kong) · [GitHub Actions checks](https://github.com/yoaoxd/devops-helper/blob/main/.github/workflows/private-platform-checks.yml) · [Delivery workflow](https://github.com/yoaoxd/devops-helper/blob/main/.github/workflows/private-platform.yml)

**Try a plan without a cloud account.** With Terraform 1.12.2, Helm 3, Ruby and Git installed, run the following in Bash. Change `aws` to `azure`, `gcp` or `kong` to check another root.

```bash
git clone https://github.com/yoaoxd/devops-helper.git
cd devops-helper
root=terraform/stacks/aws
terraform -chdir="$root" init -backend=false -lockfile=readonly
terraform -chdir="$root" validate
terraform -chdir="$root" test
bash scripts/check_kong.sh
```

These tests exercise mocked plans and render all three Kong variants. A live installation still requires a state store, cloud identity, network connectivity, quota and a staging test. GPU pools, model storage, application credentials, public DNS and the MLOps rollout are separate extensions.

[Networks](#1-reserve-addresses-before-building-the-cluster) · [Terraform](#2-build-the-cloud-foundation-in-order) · [GitHub Actions](#3-plan-with-github-actions-and-short-lived-credentials) · [Kong](#4-expose-one-route-through-kong) · [MLOps](#5-release-a-model-with-a-way-back) · [Failure drills](#6-test-the-failures-that-matter)

## 1. Reserve addresses before building the cluster

Imagine 60 nodes today, room to double and a rolling upgrade while the GPU pool scales out. A count of running Pods would underestimate the address space I need. For example, [Azure CNI Overlay](https://learn.microsoft.com/en-us/azure/aks/concepts-network-azure-cni-overlay) allocates a /24 per node. A /16 gives 256 such blocks. If 120 nodes need another 30 for a surge, 106 blocks remain before other constraints.

I would reserve separate space in the company IP inventory for each environment and check overlaps with VPNs, peers, private endpoints and future regions. These example ranges are for one production region per provider.

Save this as `main.tf` in an empty directory. It uses [Terraform CIDR arithmetic](https://developer.hashicorp.com/terraform/language/functions/cidrsubnet) without a provider or credentials.

```hcl
terraform {
  required_version = ">= 1.6, < 2.0"
}

locals {
  aws   = "10.10.0.0/16"
  azure = "10.20.0.0/16"
  gcp   = "10.30.0.0/16"
  zones = range(3)
}

output "layout" {
  value = {
    eks = {
      workers  = [for i in local.zones : cidrsubnet(local.aws, 3, i)]
      public   = [for i in local.zones : cidrsubnet(local.aws, 8, 128 + i)]
      api_enis = [for i in local.zones : cidrsubnet(local.aws, 8, 144 + i)]
      services = "172.20.0.0/16"
    }
    aks = {
      nodes     = cidrsubnet(local.azure, 4, 0)
      endpoints = cidrsubnet(local.azure, 8, 32)
      pods      = "10.21.0.0/16"
      services  = "172.21.0.0/20"
      dns       = "172.21.0.10"
    }
    gke = {
      nodes    = cidrsubnet(local.gcp, 4, 0)
      pods     = "10.31.0.0/16"
      services = "10.32.0.0/20"
    }
  }
}
```

```sh
terraform init -backend=false
terraform validate
terraform plan
```

The first EKS worker subnet is `10.10.0.0/19`. The next two start at `10.10.32.0` and `10.10.64.0`. Bind those positions to stable zone IDs. Reordering a list of zones later can force subnet replacements.

**A routing boundary matters here.** On AWS the /16 is a VPC CIDR. On Azure the /16 is a VNet address space, with overlay Pods and virtual Services outside it. Google Cloud has a global VPC with regional subnets. Its /16 above is a planning reservation, and the actual node subnet is a /20 with distinct secondary ranges. Never create a VPC-wide subnet and then try to put overlapping smaller subnets inside it.

## 2. Build the cloud foundation in order

I would separate ownership at the Terraform root level. For example, `live/prod/aws/network` owns routes, while `live/prod/aws/cluster` consumes the subnet IDs. Repeat the layout under `azure` and `gcp`. Each root gets its own remote state key, provider lock file and deployment identity.

1. **Bootstrap.** Start with a restricted administrator session. Create the state store, encryption keys, audit logging, version retention and GitHub identity federation. Migrate any initial local state from a protected workspace. Test recovery of an old state version in isolation and remove the need for the initial session.
2. **Network.** Build subnets, routes, DNS, firewall rules, private service endpoints and controlled outbound access. Give the management network a tested private path to the cluster API. NAT handles address translation. Use firewall or proxy rules for outbound restrictions.
3. **Services.** Create the image registry, model object store, secret manager and workload identities. For a model registry such as MLflow, add private PostgreSQL, backups and a private tracking endpoint. Keep datasets, checkpoints and approved models in separately permissioned locations.
4. **Cluster.** Create the private cluster, system pool, application pool and GPU pools. Enable audit logs, metrics, network policy enforcement, autoscaling and supported storage drivers. Reserve reliable CPU nodes for DNS, Flux, monitoring and Kong.
5. **Bootstrap GitOps.** A one-time, private management job installs Flux and its read-only Git source. Flux then reconciles controllers, certificates, policies, observability, Kong and applications in dependency order. Keep each Kubernetes object under one owner so Terraform and Flux cannot undo each other's changes.

Publish only the subnet IDs, cluster names and endpoints needed by the next root. [Remote state readers](https://developer.hashicorp.com/terraform/language/state/remote-state-data) can access the entire snapshot. I would expose selected values through an approved parameter store or provider lookups instead.

### AWS · EKS

**In the [EKS module](https://github.com/yoaoxd/devops-helper/tree/main/terraform/modules/eks)** I use Auto Mode. Each zone gets an outbound NAT gateway. Workers and cluster interfaces share private /19s. Only the private subnets carry the internal load balancer tag. The designated bootstrap role receives access through an EKS access entry. The following design separates the cluster interfaces and uses managed node groups when those controls are needed.

- Use an encrypted, versioned [S3 backend with `use_lockfile = true`](https://developer.hashicorp.com/terraform/language/backend/s3). Create `aws_vpc`, `aws_subnet` and per-zone route tables. Public subnets host the internet-facing network load balancer and one NAT gateway per zone. Private worker subnets send internet egress to the NAT in their own zone. Add private endpoints for S3 and the required AWS APIs.
- Give `aws_eks_cluster` the dedicated [cluster interface subnets](https://docs.aws.amazon.com/eks/latest/userguide/network-reqs.html). Set `endpoint_private_access = true` and `endpoint_public_access = false` inside `vpc_config`. Enable VPC DNS support and hostnames. Permit TCP 443 from the approved management path and required nodes to the [private API](https://docs.aws.amazon.com/eks/latest/userguide/cluster-endpoint.html).
- Place `aws_eks_node_group` workers in the three private /19s. The VPC CNI consumes subnet addresses for Pods, so monitor free addresses and enable [policy enforcement](https://docs.aws.amazon.com/eks/latest/userguide/cni-network-policy.html). Add the [Pod Identity agent](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html), ECR, S3, Secrets Manager and RDS. The [AWS Load Balancer Controller](https://docs.aws.amazon.com/eks/latest/userguide/network-load-balancing.html) manages the public NLB for Kong.

### Azure · AKS

**In the [AKS module](https://github.com/yoaoxd/devops-helper/tree/main/terraform/modules/aks)** I reserve a /20 for private endpoints instead of the smaller /24 in the sizing example. The cluster has a private DNS zone, Cilium, a user-assigned identity and a zonal system pool. Link or forward private DNS to the management network before the Kong job.

- Create a resource group, a storage account and a private [Blob state backend using Entra ID](https://developer.hashicorp.com/terraform/language/backend/azurerm). Provision `azurerm_virtual_network`, separate node and private endpoint subnets, network security groups and private DNS links. For this VNet, attach a [user-assigned NAT gateway](https://learn.microsoft.com/en-us/azure/aks/egress-outboundtype) before creating AKS.
- Set `private_cluster_enabled = true` on `azurerm_kubernetes_cluster`. Use [private DNS](https://learn.microsoft.com/en-us/azure/aks/private-clusters) reachable from management and disable the public FQDN where appropriate. Set the Azure network plugin to overlay mode, use the Pod and Service ranges above and set `dns_service_ip` inside the Service range. Enable a compatible policy engine.
- Spread system and application pools across zones. Add GPU capacity through `azurerm_kubernetes_cluster_node_pool` in supported zones. Enable the OIDC issuer and [Microsoft Entra Workload ID](https://learn.microsoft.com/en-us/azure/aks/workload-identity-overview). Use ACR, Blob Storage, Key Vault, PostgreSQL Flexible Server and the Standard Load Balancer for Kong. Verify each private endpoint resolves to its private address.

### Google Cloud · GKE

**In the [GKE module](https://github.com/yoaoxd/devops-helper/tree/main/terraform/modules/gke)** I reuse the network module’s compact reservation. Nodes occupy `10.30.0.0/20`, Services use `10.30.16.0/20` and Pods use `10.30.128.0/17`. The control plane reserves `172.22.0.0/28`. Use these actual ranges when configuring routes and firewall rules. The larger layout in section 1 is an alternative for growth.

- Use a versioned [Cloud Storage backend](https://developer.hashicorp.com/terraform/language/backend/gcs). Enable the required APIs, create `google_compute_network` in custom mode and a regional `google_compute_subnetwork` with [named secondary ranges](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/alias-ips) for Pods and Services. Enable Private Google Access. Add Cloud Router and Cloud NAT for approved external destinations.
- Use a regional `google_container_cluster` with VPC-native routing, private nodes and [restricted control-plane access](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/latest/network-isolation). Disable the external IP endpoint, restrict internal access to approved sources and review the DNS endpoint separately. Reserve any control-plane range needed by the chosen connectivity mode. Reference the secondary range names in `ip_allocation_policy`.
- Use `google_container_node_pool` for separate CPU and GPU capacity. Enable Dataplane V2 and [Workload Identity Federation for GKE](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/workload-identity). Use Artifact Registry, Cloud Storage, Secret Manager and Cloud SQL. Kong gets an [external passthrough Network Load Balancer](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/service-load-balancer) through its Service.

### First deployment gates

For the first region, I would promote each layer only after its outputs pass a test. On AWS, that means proving a route from each worker subnet to ECR and S3. On Azure, resolve the registry and storage account names from the node network and verify they point to private endpoints. On Google Cloud, pull an image and read a permitted bucket object from a node without an external address.

Start the cluster with the CPU system pool. Use a dedicated node identity for image pulls, separate from the application identity that reads model files. Before onboarding a service, require a namespace owner, resource quota, default resource limits, restricted Pod Security settings and a service account with scoped permissions. Run a small CPU workload first so a failed networking test is easy to distinguish from a driver or GPU quota issue.

Before provisioning a GPU, I would verify that an ordinary internet client cannot reach the Kubernetes API, a management job can resolve and reach it, and a test workload can read only its own test object. A private IP alone cannot prove all three.

## 3. Plan with GitHub Actions and short-lived credentials

**How I would run the repository.** The [checks workflow](https://github.com/yoaoxd/devops-helper/blob/main/.github/workflows/private-platform-checks.yml) runs four Terraform test suites and renders the Kong chart without cloud access. The [manual workflow](https://github.com/yoaoxd/devops-helper/blob/main/.github/workflows/private-platform.yml) runs only in an explicitly enabled private deployment copy. Use the [environment setup guide](https://github.com/yoaoxd/devops-helper/tree/main/terraform/stacks#3-configure-github-actions) to configure OIDC, state and restricted runners.

1. Select a cloud and run `cluster` in `plan` mode. Review the network, identity grants and costs.
2. Approve the same commit and rerun with `apply` and its review digest. The [plan guard](https://github.com/yoaoxd/devops-helper/blob/main/scripts/plan_guard.py) rejects destructive changes or a different change set.
3. Check the new management path and private DNS. Repeat `plan` and `apply` for `kong`. The [driver](https://github.com/yoaoxd/devops-helper/blob/main/scripts/platform.sh) uses a separate state, installs missing Gateway API CRDs on apply and checks the internal proxy after rollout.

The smaller workflow below illustrates just the planning step for a team that chooses to split network, services and cluster ownership even further.

I separate untrusted pull requests from deployment. A public PR can run formatting and isolated tests on a disposable GitHub-hosted runner without cloud access. Only a reviewed commit from a protected branch enters the infrastructure workflow, which belongs in a dedicated, access-controlled repository.

The first network needs a runner before the target network exists. Use an existing management network with a route to the state store, or bootstrap that network separately. Keep the runner outside the cluster it might have to repair.

<details>
<summary><strong>Example workflow for one cloud and one Terraform root per run</strong></summary>

Preconfigure an ephemeral Linux runner group restricted to this trusted workflow. Give its pools the labels `infra-aws`, `infra-azure` and `infra-gcp`. Create protected environments such as `plan-aws-network` for each allowed pair. Each environment supplies the approved Terraform version and its own cloud identity. The corresponding Terraform directory must already contain its backend, providers, resources and committed `.terraform.lock.hcl`.

```yaml
name: Plan a platform layer
on:
  workflow_dispatch:
    inputs:
      cloud:
        type: choice
        required: true
        options: [aws, azure, gcp]
      layer:
        type: choice
        required: true
        options: [network, services, cluster]

permissions: {}

jobs:
  plan:
    if: github.ref == 'refs/heads/main'
    environment: plan-${{ inputs.cloud }}-${{ inputs.layer }}
    runs-on:
      group: platform-infra
      labels: infra-${{ inputs.cloud }}
    timeout-minutes: 30
    concurrency:
      group: prod-${{ inputs.cloud }}-${{ inputs.layer }}
      cancel-in-progress: false
    permissions:
      contents: read
      id-token: write
    env:
      TF_IN_AUTOMATION: "true"
      ROOT: live/prod/${{ inputs.cloud }}/${{ inputs.layer }}
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1
        with:
          persist-credentials: false
      - uses: hashicorp/setup-terraform@dfe3c3f87815947d99a8997f908cb6525fc44e9e
        with:
          terraform_version: ${{ vars.TF_VERSION }}
          terraform_wrapper: false
      - if: inputs.cloud == 'aws'
        uses: aws-actions/configure-aws-credentials@789683517d297d8e6dae7a179e3ab5483a61a739
        with:
          role-to-assume: ${{ vars.PLAN_ROLE_ARN }}
          aws-region: ${{ vars.REGION }}
          allowed-account-ids: ${{ vars.AWS_ACCOUNT_ID }}
      - if: inputs.cloud == 'gcp'
        uses: google-github-actions/auth@9f7340860df7cdfaba9f643d21e26ff0024a5e77
        with:
          workload_identity_provider: ${{ vars.WIF_PROVIDER }}
          service_account: ${{ vars.PLAN_SERVICE_ACCOUNT }}
      - name: Validate and plan
        shell: bash
        env:
          ARM_USE_OIDC: "true"
          ARM_USE_AZUREAD: "true"
          ARM_CLIENT_ID: ${{ vars.PLAN_CLIENT_ID }}
          ARM_TENANT_ID: ${{ vars.TENANT_ID }}
          ARM_SUBSCRIPTION_ID: ${{ vars.SUBSCRIPTION_ID }}
        run: |
          set -euo pipefail
          umask 077
          terraform -chdir="$ROOT" init -input=false -lockfile=readonly
          terraform -chdir="$ROOT" validate
          terraform -chdir="$ROOT" plan -input=false -lock-timeout=5m \
            -out="$RUNNER_TEMP/proposed.tfplan" > "$RUNNER_TEMP/review.txt"
```

This job stops at a local plan. Its files disappear with the ephemeral runner. The Azure provider and backend use native OIDC. AWS exchanges the job identity for a role, and [Google Cloud uses workload federation](https://github.com/google-github-actions/auth). The plan principals need infrastructure read access plus the narrowly scoped state and lock operations their backends require.

</details>

For an actual delivery pipeline, I would add four controls.

1. **Trust.** Match the [GitHub OIDC subject and audience](https://docs.github.com/en/actions/reference/security/oidc) issued for that repository and environment. Restrict deployment branches in GitHub. Protect workflow changes with review. Never let arbitrary PR code reach a [private runner](https://docs.github.com/en/actions/reference/security/secure-use).
2. **Review.** Before the plan runner exits, put the [sensitive saved plan](https://developer.hashicorp.com/terraform/cli/commands/plan) and review text in restricted encrypted storage. Record the commit, root, state key, cloud account, tool versions, expiry and artifact digest. Reject public control planes, unexpected deletions and broad access rules in policy checks.
3. **Apply.** Require an independent reviewer in a [protected environment](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments). A separate job checks out the same commit, uses the same lock file, verifies the artifact and target account, assumes the apply role and runs `terraform apply proposed.tfplan` in the matching initialized root. Discard stale plans. Use the same concurrency group and backend lock for that root.
4. **Verify.** Probe DNS, private connectivity, policy enforcement and one authenticated request through Kong. Run scheduled drift reports and route findings to owners. If an apply stops halfway, inspect the actual resources and state before replanning. Reverting Git alone cannot recover deleted data.

## 4. Expose one route through Kong

**Test the private route first.** The [Kong Helm release](https://github.com/yoaoxd/devops-helper/blob/main/terraform/modules/kong/main.tf) and [shared values](https://github.com/yoaoxd/devops-helper/blob/main/terraform/modules/kong/values.yaml) deploy three gateways and two controllers. With a trusted certificate and a private DNS record, use the [sample HTTPS route](https://github.com/yoaoxd/devops-helper/blob/main/terraform/stacks/route.yaml) and [smoke test](https://github.com/yoaoxd/devops-helper/tree/main/terraform/stacks#5-test-one-tls-route) to verify the path from a permitted client. Confirm a denied client cannot connect. Terraform owns this Helm release. If Flux takes over, migrate ownership before enabling reconciliation.

A Gateway named `public` does not change the load balancer’s scheme. To expose the following route, I would provision a separately reviewed public edge, configure authentication and quotas, then validate the certificates, source restrictions, target health and DNS before directing traffic to it.

The public path is HTTPS on port 443 to a regional layer-four load balancer, then Kong Gateway, then a private prediction API. That API validates the request and calls a model server over a cluster-only Service. Keep the Kong Admin API, Kubernetes API, model ports, metrics and training jobs off the public listener.

Install the standard Gateway API CRDs before [Kong Ingress Controller](https://developer.konghq.com/kubernetes-ingress-controller/install/). In Flux, pin the `kong/ingress` Helm chart, use DB-less gateways and expose only the proxy Service. Give the proxy three replicas across zones, a disruption budget for voluntary maintenance, readiness checks and capacity for one zone to disappear. Run redundant controller replicas with leader election.

Issue the certificate in `kong`, configure DNS to point to the public load balancer and allow the required health checks. In this example the platform owns the `serving` namespace label `edge-access: approved`. Restrict who can change that label and create routes.

<details>
<summary><strong>HTTPS listener and a 95/5 rollout using the Kubernetes Gateway API</strong></summary>

Substitute an owned hostname and a valid TLS Secret. The two ClusterIP Services in `serving` listen on 8080. Each selects its own API revision and points at its matching model version. Deploy the stable route first and add the candidate only after it is warm.

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: kong
  annotations:
    konghq.com/gatewayclass-unmanaged: "true"
spec:
  controllerName: konghq.com/kic-gateway-controller
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata: {name: public, namespace: kong}
spec:
  gatewayClassName: kong
  listeners:
    - name: https
      hostname: predict.example.com
      port: 443
      protocol: HTTPS
      tls:
        mode: Terminate
        certificateRefs:
          - name: prediction-tls
      allowedRoutes:
        namespaces:
          from: Selector
          selector:
            matchLabels:
              edge-access: approved
---
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata: {name: predictions, namespace: serving}
spec:
  parentRefs:
    - name: public
      namespace: kong
      sectionName: https
  hostnames: [predict.example.com]
  rules:
    - matches:
        - method: POST
          path: {type: Exact, value: /v1/predict}
      backendRefs:
        - {name: api-stable, port: 8080, weight: 95}
        - {name: api-candidate, port: 8080, weight: 5}
```

The [weights](https://developer.konghq.com/kubernetes-ingress-controller/routing/weights/) describe an approximate request split. They do not guarantee that a returning user sees the same version. For conversations I would assign a stable cohort at the application layer. Check the route's `Accepted` and `ResolvedRefs` conditions and verify the [TLS listener](https://gateway-api.sigs.k8s.io/guides/user-guides/tls/) with a real client.

</details>

**The route alone has no authentication.** Before pointing public DNS at it, attach an authentication policy, request size limits, quotas and timeouts. Reject unauthorized requests at Kong and authorize each tenant again in the application. Set an explicit policy for proxy-to-backend encryption. Terminating TLS at the gateway covers only the first leg.

Start with default-deny ingress and egress in application namespaces. Add DNS, workload identity, artifact access, telemetry and the exact service-to-service paths needed. This [NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/) shows the inbound half of the proxy-to-API path. Apply the example labels to the actual workloads and allow matching proxy egress. Both selectors in the same list item must match.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: {name: from-kong, namespace: serving}
spec:
  podSelector:
    matchLabels: {app: prediction-api}
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels: {kubernetes.io/metadata.name: kong}
          podSelector:
            matchLabels: {role: edge-proxy}
      ports:
        - {protocol: TCP, port: 8080}
```

From an authenticated management runner, I would check the selected cluster context and inspect all four hops before sending traffic.

```sh
kubectl config current-context
kubectl -n kong get gateway public -o yaml
kubectl -n serving get httproute predictions -o yaml
kubectl -n serving get service api-stable api-candidate
kubectl -n serving get endpointslices \
  -l kubernetes.io/service-name=api-stable
```

The route should attach to the intended listener and each Service should have ready endpoints. Repeat the last check for the candidate before changing its weight.

Verify that a Pod in an unrelated namespace cannot call the API directly. Repeat for the model server, allowing only the prediction API. Test an expired credential, an oversized payload and a valid inference request through Kong. Review every other allow rule because network policies are additive.

## 5. Release a model with a way back

For a text classifier, I would promote a specific combination of code, data and weights. Two releases with the same container can produce different answers.

1. **Train.** A workflow validates the dataset schema, records the dataset version and submits an isolated Kubernetes Job. Give training its own quota, service account and GPU node pool. Taint GPU nodes, install the supported drivers and device plugin, and request the [GPU resource](https://kubernetes.io/docs/tasks/manage-gpus/scheduling-gpus/) explicitly. Checkpoint long jobs in object storage.
2. **Evaluate.** Keep a holdout set out of training. Compare precision and recall by class and language, memory usage, throughput and tail latency at a fixed concurrency. Reject a candidate that regresses on a critical class even if its average improves.
3. **Register.** Record the dataset ID, code commit, tokenizer, image digest, model digest, evaluation report and owner in a [model registry](https://mlflow.org/docs/latest/ml/model-registry/workflow/). Resolve a mutable alias to an immutable version in the promotion PR. Only the promotion identity may publish to the approved bucket.
4. **Serve.** Flux deploys the candidate with read-only artifact access. Verify its digest, load the model and complete a synthetic prediction before readiness passes. Allow time for startup. Scale on queue age and concurrency, keep a warm minimum and reserve enough GPU capacity for the stable and candidate versions together.
5. **Promote or reverse.** Start at 5%, compare by revision, then consider 25%, 50% and 100%. An example gate is 1,000 candidate predictions, at least 30 minutes of observation, p95 below 800 ms and an error rate within 0.2 percentage points of stable. Tune the gate to the workload. At 5%, 1,000 candidate requests take roughly 20,000 total requests, so low traffic may require a longer test.

If the candidate fails, restore the stable-only route in Git and confirm the observed traffic split. Keep the previous replica set warm until queues drain. Roll back the model, tokenizer and preprocessing together. For database changes, use backward-compatible migrations across the rollback window.

## 6. Test the failures that matter

I would rehearse the following scenarios in staging before promising availability.

- **Zone or GPU shortage.** Drain one zone. Measure ready capacity and queue age in the others. A replica that cannot obtain a GPU provides zero failover capacity. Bound the queue and shed excess work before clients start a retry storm.
- **Egress or private DNS failure.** A warm Pod can keep serving while every replacement fails to pull weights. Start a cold replica during the exercise. Check DNS, NAT, private endpoints, workload credentials and artifact availability separately.
- **Kong or certificate failure.** Stop one proxy, monitor load balancer targets and test renewal with a staging certificate. Compare external probes with internal Service probes to locate the failing hop.
- **Controller or Git outage.** Check whether the last accepted configuration still serves requests. Alert on reconciliation lag. Maintain an audited emergency path and reconcile emergency changes back to Git.
- **Corrupt model or registry outage.** Reject a digest mismatch before readiness. Keep the last known good weights available independently of the registry UI. Restore registry metadata from backup and test a cold start.
- **Regional loss.** Three zones still share a region. A second region needs its own state, quota, private network, replicated artifacts, data recovery plan and tested traffic switch. Measure recovery time and recoverable data age before advertising a target.

The first milestone I would fund is a **cold start during a simulated zone loss**. It forces the network, identity, storage, scheduler, model and gateway to work together. I would record time to first successful prediction and the number of failed customer requests alongside the infrastructure events.

[Next — Grafana dashboards for the teams running this platform](grafana-dashboards.md) · [Back to profile](../README.md)
