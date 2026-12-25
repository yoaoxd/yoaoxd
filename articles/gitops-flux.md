[Juan De Sousa](../README.md) / GitOps

# Which directory will Flux deploy?

Imagine reviewing a pull request for a new service. The Deployment has resource limits, the Service points at the right port, and the health checks look sensible. You approve it. Flux keeps reporting a missing path.

The developer and the controller agree on the service name. They disagree about its location.

![The CLI writes to generated/orders-api. Flux looks in clusters/production/orders-api inside its Git source.](../assets/flux-path.svg)

## Reproduce the mismatch locally

My [GitOps Developer Platform](https://github.com/yoaoxd/gitops-developer-platform) turns a service definition into Kubernetes manifests. With a Git URL it also emits two example Flux resources. The generator writes files locally, so you can review the entire example with Python 3.10+ and no cluster credentials.

```sh
git clone https://github.com/yoaoxd/gitops-developer-platform.git
cd gitops-developer-platform
python3 platform.py scaffold examples/service.json \
  --output generated/orders-api \
  --flux-url https://github.com/example/platform-config.git
```

Use a fresh directory. The generator protects existing files from accidental overwrites. Both the image and the repository URL are placeholders for this exercise.

Follow the references in the generated files.

```sh
python3 - <<'PY'
import json
from pathlib import Path

out = Path("generated/orders-api")
source = json.loads((out / "flux-source.json").read_text())
sync = json.loads((out / "flux-kustomization.json").read_text())
ref = sync["spec"]["sourceRef"]
assert ref["kind"] == source["kind"]
assert ref["name"] == source["metadata"]["name"]
assert sync["metadata"]["namespace"] == source["metadata"]["namespace"]
print("Local output:", out)
print("Branch:", source["spec"]["ref"]["branch"])
print("Flux path:", sync["spec"]["path"])
PY
```

```text
Local output: generated/orders-api
Branch: main
Flux path: ./clusters/production/orders-api
```

The two paths can differ on purpose. The output directory is a staging area. The [GitRepository](https://fluxcd.io/flux/components/source/gitrepositories/) tells Flux where to fetch the source. The [Flux Kustomization](https://fluxcd.io/flux/components/kustomize/kustomizations/) resolves its path inside that source artifact. It has no access to the directory on the developer’s laptop.

## Make the handoff visible in Git

I would ask for a delivery repository with an explicit layout like this one.

```text
clusters/production/
├── flux-config/
│   ├── flux-source.json
│   └── flux-kustomization.json
└── orders-api/
    ├── kustomization.yaml
    ├── namespace.json
    ├── deployment.json
    └── service.json
```

An existing bootstrap process must reconcile the two files under `flux-config`. The generated application sync cannot install itself. Keeping its definition outside the application directory also makes it clear which resources belong to the service.

The lowercase `kustomization.yaml` is an extra file I would add to the application directory. It gives [Kustomize an explicit resource list](https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/resource/).

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - namespace.json
  - deployment.json
  - service.json
```

From the delivery repository root, build the exact directory that Flux will read.

```sh
kustomize build clusters/production/orders-api
```

In a local build with Kustomize v5.7.1, this directory produced a Namespace, a Service and a Deployment. Neither Flux resource appeared in the application build. Cluster policy, image availability and runtime health still need verification in the target environment.

## Two decisions before merging

**Who owns the namespace?** The generated Flux configuration enables pruning. If multiple teams share `orders`, I would move its lifecycle to the platform team before the first deployment. An application change should never accidentally remove a shared namespace.

**What warrants a restart?** Both [generated probes](https://github.com/yoaoxd/gitops-developer-platform/blob/main/platform.py) call `/healthz`. If a temporary database outage makes that endpoint fail, restarting every replica may make recovery harder. I would separate [readiness from liveness](https://kubernetes.io/docs/concepts/workloads/pods/probes/) when a process can stay alive while it waits for a dependency.

After merge, I would compare the source revision with the revision Flux applied, check the rollout and send a request through the Service. Those checks tell me whether to investigate the Git source, the reconciliation step or the application itself.

[Previous article — Terraform drift](terraform-drift.md) · [Back to the profile](../README.md)
