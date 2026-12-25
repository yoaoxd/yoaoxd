[Juan De Sousa](../README.md) / Observability

# Grafana dashboards for the CTO, DevOps, CFO and the teams they support

At 10:05 a new model starts receiving 5% of prediction requests. At 10:12 an engineer sees timeouts. Support wants to know who is affected. The CTO has to decide whether to keep rolling out. At the weekly review, Finance asks why serving costs rose 50%.

I would give each person a different starting point in Grafana and a way to follow the same release through the system. This example uses the [Kubernetes and Kong architecture](kubernetes-platform.md) from my previous article. **All figures are synthetic.** The incident window, rolling reliability window and closed billing periods answer different questions.

![Illustrative Grafana design. The CTO sees 20% of the error budget remaining. On-call sees 18 times the normal burn rate. Finance sees a rise from five to six cents per successful prediction.](../assets/grafana-dashboards.svg)

[CTO](#1-should-the-cto-pause-the-rollout) · [DevOps](#2-how-devops-locates-the-failure) · [CFO](#3-how-the-cfo-explains-the-cost-increase) · [Product and Support](#4-how-product-and-support-measure-impact) · [Security and ML](#5-what-security-and-ml-teams-should-check) · [Implementation](#6-build-and-operate-the-dashboards)

## Try the nine dashboards

Each screenshot below comes from **Grafana OSS 12.3.1**. Choose **Demo JSON** to replay the example with the bundled [TestData source](https://grafana.com/docs/grafana/latest/datasources/testdata/). Add that connection once, then save the raw JSON or copy its contents. In Grafana, open **Dashboards → New → Import**, upload or paste the JSON, select TestData and keep the saved UTC window. The sample data is embedded in each file.

For your own data, use the **PostgreSQL JSON** next to each image with the [schema, fixtures and access guidance](https://github.com/yoaoxd/devops-helper/tree/main/grafana#connect-your-own-sources). A separate [Prometheus dashboard](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/live/prediction-prometheus.json) reads the prediction counters and histogram below. The demo and connected versions can coexist.

[All dashboards and previews](https://github.com/yoaoxd/devops-helper/tree/main/grafana) · [Engineering](#engineering-managers) · [Sales](#sales-operations) · [Import instructions](https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/import-dashboards/)

## Define one customer outcome

I would settle the denominator before opening Grafana. Suppose one prediction times out at the gateway, the client retries and the second attempt succeeds within the agreed deadline. The gateway saw two attempts. The customer completed one operation. The GPU may have done the work twice.

I want all three facts to survive.

- **Operations.** One eligible prediction gets one final outcome. A timely valid result is good. A server failure, capacity rejection or missed deadline is bad. Document which invalid inputs and unauthorized requests are excluded. Finalize abandoned timeouts too, so failures cannot vanish from the denominator.
- **Attempts.** Keep retries, status codes and queue times for diagnosis. A ratio of attempts to completed operations can explain growing cost even when success remains high.
- **Cost.** Include the cost of failures, retries and idle capacity in the numerator. Count each successful operation once in the denominator. Use the same service, environment, currency and closed time interval on both sides.

I would emit a bounded counter called `prediction_operations_total` with `service`, `environment`, `region` and `outcome` labels. Initialize both `good` and `bad` series. Use a durable, deduplicated event ledger to reconcile monthly totals and billing. Prometheus counters are useful for fast detection and can be affected by sampling gaps.

Keep request IDs in access-controlled traces. Never turn user identifiers, prompts, emails or arbitrary URLs into metric labels. A request that cannot even reach the gateway needs separate external probes and client telemetry.

## 1. Should the CTO pause the rollout?

Engineering leadership owns the rolling 30-day view. I would add a live incident strip and a link to the last hour.

The first row should fit on one screen. I use a Stat panel for attainment, a bar gauge for the remaining error budget, a time series for consumption and a short table of affected customer journeys. Every row in the table has an owner and an action.

![CTO dashboard. Attainment is still above 99.9%, but both burn windows end at 18×. I would pause the rollout.](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/previews/cto.png)

**CTO** · [Demo JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/demo/cto.json) · [PostgreSQL JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/live/cto.json)

With a **99.9% reliability objective** and **1,000,000 eligible operations**, the allowed number of bad outcomes is 1,000. We observed 800.

- Attainment is 999,200 ÷ 1,000,000 = **99.92%**.
- The budget remaining is (1,000 − 800) ÷ 1,000 = **20%**.
- The last hour contains 180 failures in 10,000 operations. Its 1.8% error ratio is **18 times** the sustainable rate of 0.1%.

The monthly Stat panel can still be green while the service is spending its budget quickly. I would pause the rollout, ask for the stable-versus-candidate breakdown and let the incident lead decide whether to restore the previous route. An 18× burn rate describes a ratio. Predicting an exhaustion time also requires a forecast of traffic and of events leaving the rolling window.

Below the live strip, I would show release frequency, changes requiring intervention, recovery duration and cost per successful operation by product. Put deployment markers on the trend and link them to the release record. Use those measures to improve the delivery process, never to rank individual engineers.

## 2. How DevOps locates the failure

The on-call team owns this dashboard. I would open it on the last hour and refresh every 30 seconds during an incident.

I would arrange the panels in request order. A click on an affected region should retain that region and time range as the engineer follows the request.

1. **Client and Kong.** Compare external probe failures, request rate, authentication rejections, 429s and upstream 5xx responses. A healthy internal API with failing external probes points toward DNS, certificates, load balancer targets or the proxy.
2. **Prediction API.** Show latency distributions, error ratio, retries per operation and requests in flight by revision. Overlay the deployment and the moment the weight changed.
3. **Model server.** Plot queue age, batch size, time to first result, accelerator memory, out-of-memory events and warm replicas. A long queue with low GPU usage is a reason to inspect input processing and storage.
4. **Infrastructure.** Show unschedulable Pods by reason, available GPU capacity per zone, node pressure, address headroom, DNS failures and artifact download time. Link to the relevant runbook and sampled trace.

![DevOps dashboard. The candidate took 500 operations and failed 150. Stable failed 30 out of 9,500. Check the route weights after rollback.](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/previews/devops.png)

**DevOps** · [Demo JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/demo/devops.json) · [PostgreSQL JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/live/devops.json) · [Prometheus JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/live/prediction-prometheus.json)

### Build the panels

These examples use the metric contract above. In Grafana, use a Prometheus data source and display the first result as **Percent (0.0–1.0)**. The query returns a fraction. The regional breakdown is for diagnosis.

```promql
sum by (region) (
  rate(prediction_operations_total{
    service="predict", environment="prod", outcome="bad"
  }[5m])
)
/
sum by (region) (
  rate(prediction_operations_total{
    service="predict", environment="prod"
  }[5m])
)
```

For the next panel, instrument elapsed time in seconds as a classic histogram with identical bucket boundaries across replicas. Keep the `le` label, combine the buckets, then estimate p95. [Averaging per-Pod percentiles](https://prometheus.io/docs/practices/histograms/) loses the traffic distribution.

```promql
histogram_quantile(
  0.95,
  sum by (le, region, revision) (
    rate(prediction_duration_seconds_bucket{
      service="predict", environment="prod"
    }[5m])
  )
)
```

A five-minute interval suits this example's scrape frequency and traffic. For a dashboard spanning longer periods, consider Grafana’s `$__rate_interval`. Keep explicit windows in alert rules. Show the request count next to p95 so a single slow request cannot masquerade as a reliable trend.

### Page on the user-visible symptom

For a 30-day objective, [Google’s SRE workbook](https://sre.google/workbook/alerting-on-slos/) gives a fast-burn example using 14.4× over both an hour and five minutes. I would evaluate this at the service level, dividing the sum of bad rates by the sum of all rates. A quiet region and a busy region should not have equal weight.

<details>
<summary><strong>Prometheus recording rules and alert for Grafana</strong></summary>

Save as `prediction.rules.yml` for a Prometheus rule evaluator. Use the recorded series in Grafana. Pick one alerting owner to avoid paging twice.

```yaml
groups:
  - name: prediction-slo
    interval: 1m
    rules:
      - record: prediction:burn_rate_5m
        expr: |
          sum(rate(prediction_operations_total{
            service="predict",environment="prod",outcome="bad"
          }[5m]))
          / sum(rate(prediction_operations_total{
            service="predict",environment="prod"
          }[5m])) / 0.001
      - record: prediction:burn_rate_1h
        expr: |
          sum(rate(prediction_operations_total{
            service="predict",environment="prod",outcome="bad"
          }[1h]))
          / sum(rate(prediction_operations_total{
            service="predict",environment="prod"
          }[1h])) / 0.001
      - alert: PredictionFastBurn
        expr: |
          (prediction:burn_rate_1h > 14.4)
          and (prediction:burn_rate_5m > 14.4)
        labels:
          service: predict
          environment: prod
          severity: page
        annotations:
          summary: "Prediction reliability is burning budget too quickly"
```

Check the file with `promtool check rules prediction.rules.yml`. For a [unit test](https://prometheus.io/docs/prometheus/latest/configuration/unit_testing_rules/), feed it one hour of counters increasing by 982 good and 18 bad outcomes per minute. Both rates should reach 18×. Then keep total traffic constant but make the last five minutes healthy. The page should clear while the hour still shows elevated burn.

</details>

With no traffic, the ratio is undefined. Show **No traffic** when the counter is present and idle. Show **Telemetry missing** when a scrape or data source fails. Use an independent synthetic prediction to detect an outage with zero observed requests. Add a slower ticket threshold for sustained degradation, and calibrate low-volume services against their real request counts.

Suppose the last five minutes also show 18 bad operations per 1,000, so both windows exceed 14.4×. Over the full hour, imagine 500 of the 10,000 operations reached the candidate. It accounted for 150 of the 180 failures. The candidate failed **30%** of its operations, versus **0.32%** for stable. I would return its weight to zero, confirm that the actual request counts change, wait for in-flight requests and verify recovery. The remaining 30 failures deserve a separate investigation.

## 3. How the CFO explains the cost increase

Finance and FinOps own this view. Compare two closed months and refresh after the billing import. Display the last complete billing date, currency, coverage and allocation method next to the totals.

I would lead with spend against budget, unit cost, forecast and unallocated spend. Show separate bars for serving, training, data storage, network transfer and shared overhead. Provide a variance table with a cost owner and a link to the supporting breakdown.

The [FinOps unit economics](https://www.finops.org/framework/capabilities/unit-economics/) question here is how much it costs to deliver a successful prediction. Suppose two comparable closed months have these figures.

- **Previous month** — $4,000.00 in serving costs for 80,000 successful predictions, or $50.00 per thousand. There were 1.05 attempts per success.
- **Current month** — $6,000.00 for 100,000 successful predictions, or $60.00 per thousand. Attempts per success rose to 1.20.

Volume grew 25%, spend grew 50% and unit cost grew **20%**. Holding the old rate of $0.05 per prediction constant, 20,000 additional successes explain **$1,000.00** of the increase. The remaining **$1,000.00** comes from the higher blended cost per success. That residual could include mix, capacity, prices or retries. One brief incident cannot explain it without more evidence.

![CFO dashboard. Serving cost rose from $4,000 to $6,000. Successful volume grew 25%, leaving a 20% rise in cost per thousand.](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/previews/cfo.png)

**CFO** · [Demo JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/demo/cfo.json) · [PostgreSQL JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/live/cfo.json)

### Reproduce the cost panel

This SQL works with synthetic rows. It aggregates costs and outcomes separately before joining. Joining raw billing lines to every prediction would multiply both measures.

```sql
WITH charges(period_id, amount_usd) AS (
  VALUES (1, 3200.00), (1, 800.00),
         (2, 4800.00), (2, 1200.00)
),
outcomes(period_id, successes) AS (
  VALUES (1, 50000), (1, 30000),
         (2, 60000), (2, 40000)
),
costs AS (
  SELECT period_id, SUM(amount_usd) AS usd
  FROM charges GROUP BY period_id
),
volume AS (
  SELECT period_id, SUM(successes) AS completed
  FROM outcomes GROUP BY period_id
)
SELECT c.period_id, c.usd, v.completed,
       ROUND(1000.0 * c.usd / NULLIF(v.completed, 0), 2)
         AS usd_per_thousand
FROM costs c
LEFT JOIN volume v ON v.period_id = c.period_id
ORDER BY c.period_id;
```

Use a Table panel first. For real data, replace the sample inputs with approved warehouse views. Group both sides by the same billing period, service and environment. Start from a calendar of expected periods to surface missing inputs on either side. A zero or missing denominator should display as unavailable. Never turn missing unit cost into free service.

For AWS, Azure and Google Cloud, normalize exports to a common schema such as [FOCUS](https://focus.finops.org/focus-specification/). Decide with Finance how to treat commitment discounts, credits, support and taxes. I would compare effective serving cost across months and keep a separate reconciliation to the invoice.

Allocate shared GPU capacity using measured GPU time where possible. Show idle capacity separately and document how it enters the total. A service that keeps warm replicas for failover has a deliberate reliability cost. Before removing one, I would ask the platform team to replay the zone-loss drill.

## 4. How Product and Support measure impact

### Product and growth

Start with a funnel of eligible sessions, prediction requests, useful results and completed customer tasks. Show the conversion rate between adjacent steps and a comparison by release cohort. Track both the **number** of completed tasks and their **share** of eligible sessions.

A successful HTTP response can contain an unusable answer. Measure a downstream outcome such as a user completing the intended task. Compare equivalent cohorts and time periods, and show sample size. If the candidate received a different language or device mix, investigate that bias before attributing a conversion change to the model.

![Product and growth dashboard. The candidate converted 269 of 625 sessions. Stable converted 7,481 of 11,875. Compare the cohort mix before acting.](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/previews/product.png)

**Product and growth** · [Demo JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/demo/product.json) · [PostgreSQL JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/live/product.json)

The candidate converted 269 of 625 sessions. Stable converted 7,481 of 11,875. Compare the cohort mix before acting.

### Customer support and operations

Give Support a live status table with the affected feature, broad region, incident start, last verified recovery, workaround and next update time. Link to the incident record. A second row can show backlog, oldest unresolved case and the rate of repeat contacts.

For the example above, **180 failed operations do not imply 180 affected customers**. Calculate affected accounts separately in an authorized system. Keep personal details in the support tool. The dashboard should let an agent answer whether a retry is appropriate and when the next update will arrive.

![Customer support dashboard. The support system identifies 74 distinct accounts and 28 open cases. The next update is due at 11:15 UTC.](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/previews/support.png)

**Customer support** · [Demo JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/demo/support.json) · [PostgreSQL JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/live/support.json)

The support system identifies 74 distinct accounts and 28 open cases. The next update is due at 11:15 UTC.

## 5. What Security and ML teams should check

### Security and compliance

Group denied access by reason, service and source category. Correlate privileged role changes, failed identity exchanges, public endpoint changes, certificate expiry and audit log delivery. A spike in denials just after a change to an identity provider has a different first responder from an unexpected grant of administrative access.

Route high-confidence security events to the security team. Keep raw audit details in its restricted workspace. A dashboard can identify a gap in evidence collection. The evidence itself belongs in the controlled system of record.

![Security dashboard. Expired credentials explain 48 of 86 denials. The two privileged grants need a separate review.](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/previews/security.png)

**Security** · [Demo JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/demo/security.json) · [PostgreSQL JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/live/security.json)

Expired credentials explain 48 of 86 denials. The two privileged grants need a separate review.

### Data science and MLOps

I would pair serving performance with model quality in every release view. Show model version, queue age, warm replicas, p95, GPU memory, cost per successful prediction and the number of results with verified labels.

For a classifier, compare recall by class and language against stable. Display the age and coverage of ground truth. A model released today can look excellent if only the easiest cases have labels. Until a representative sample arrives, show **Evaluation pending**. A shift in input distribution is a reason to investigate, and measured degradation on comparable labeled data is a stronger basis for rollback.

![MLOps dashboard. The candidate’s p95 reached 1.71 seconds. Only 60 of 500 predictions have verified labels, so recall stays pending.](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/previews/mlops.png)

**MLOps** · [Demo JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/demo/mlops.json) · [PostgreSQL JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/live/mlops.json)

The candidate’s p95 reached 1.71 seconds. Only 60 of 500 predictions have verified labels, so recall stays pending.

### Engineering managers

For engineering managers I would show deployment lead time, blocked reviews, incidents requiring rollback and the age of follow-up work. A long review queue calls for a staffing or process discussion. Avoid individual output rankings.

![Engineering managers dashboard. Four of seven blocked reviews belong to Platform. Rotate a reviewer and check how long the oldest item stays open.](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/previews/engineering.png)

**Engineering managers** · [Demo JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/demo/engineering.json) · [PostgreSQL JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/live/engineering.json)

Four of seven blocked reviews belong to Platform. Rotate a reviewer and check how long the oldest item stays open.

### Sales operations

Group adoption and contractual availability by product tier. Compare the service objective with each contract's actual measurement window and exclusions. A rolling internal SLO alone cannot determine customer credits. Restrict account-level commercial details to approved users.

![Sales operations dashboard. Enterprise availability closed at 99.94% against a 99.95% target. Review the three contracts before discussing credits.](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/previews/sales.png)

**Sales operations** · [Demo JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/demo/sales.json) · [PostgreSQL JSON](https://raw.githubusercontent.com/yoaoxd/devops-helper/main/grafana/live/sales.json)

Enterprise availability closed at 99.94% against a 99.95% target. Review the three contracts before discussing credits.

## 6. Build and operate the dashboards

Here is how I would implement this in Grafana, starting with the two views that must work during an outage.

1. **Connect the sources.** Use Prometheus for live metrics, Loki for redacted logs, Tempo for sampled traces and a read-only SQL source for business and cost aggregates. Test a normal request, a timeout and a retry end to end. Assign a freshness threshold to every source.
2. **Build a service overview.** Create a dashboard, add an error-ratio time series and a latency time series using the queries above. Give panels units, a plain-language definition and a runbook link. Add a current status row and a traffic count. Use the same colors for the stable and candidate revisions throughout.
3. **Add navigation.** Define [variables](https://grafana.com/docs/grafana/latest/visualizations/dashboards/variables/) for environment, service, region and revision. Replace fixed matchers with appropriate selectors in interactive panels. Use [dashboard links](https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/manage-dashboard-links/) to preserve the incident window and filters. Leave billing dashboards on closed periods. Mark deploys, routing changes and rollbacks with [annotations](https://grafana.com/docs/grafana/latest/visualizations/dashboards/build-dashboards/annotate-visualizations/).
4. **Separate access.** Restrict sensitive fields at the database or tenant boundary. [Grafana data source permissions](https://grafana.com/docs/grafana/latest/administration/data-source-management/) matter because users with query access may be able to ask for data beyond the panels they see. Use scoped credentials, restricted views and separate organizations where needed. Test each role directly. Treat filters as navigation aids only.
5. **Route alerts.** Send rapid customer impact to on-call, forecast variance to FinOps and quality regressions to the model owner. Include service, owner, symptom, dashboard link, runbook and a recovery check. Handle [No Data and Error](https://grafana.com/docs/grafana/latest/alerting/fundamentals/alert-rule-evaluation/nodata-and-error-states/) explicitly. Monitor the monitoring system from outside its own failure domain.
6. **Maintain it like code.** Store [dashboard definitions and provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/) in Git with stable UIDs. Review changes, test queries against fixtures and promote through staging. Give each dashboard an owner and a review date. Remove panels that never change a decision.

My acceptance test would be a tabletop exercise. Give the CTO, on-call engineer, Finance and Support the same simulated incident. The engineer should locate the failing revision, the CTO should explain the decision to pause, Support should describe the verified impact, and Finance should separate increased volume from increased unit cost. If they need four different definitions of a successful prediction, the first fix belongs in the instrumentation.

[Previous — Kubernetes platform design](kubernetes-platform.md) · [Back to profile](../README.md)
