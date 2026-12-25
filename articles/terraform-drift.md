[Juan De Sousa](../README.md) / Terraform

# What changed outside Terraform, and what will it do next?

Suppose an engineer edits a bucket tag in the cloud console during an incident. Hours later, a pipeline reports an `update` on that bucket. Did the pipeline detect the edit, or is it about to undo it?

Both events can appear under the same resource address with the same action name. The section of the plan tells you which question you are answering.

## Read the plan in two directions

In a normal plan with refresh enabled, [Terraform’s JSON plan format](https://developer.hashicorp.com/terraform/internals/json-format) lets you follow each step separately.

- `resource_drift` compares previously recorded state with what the provider observed during refresh.
- `resource_changes` shows the actions Terraform proposes from the state used for planning.

![The observed tag change goes from platform to manual-edit. A proposed rollback goes from manual-edit back to platform.](../assets/terraform-drift.svg)

If an engineer changes the owner tag from `platform` to `manual-edit` and the configuration still calls for `platform`, the two comparisons can point in opposite directions. Grouping both entries under “bucket updated” erases the distinction that matters for a review.

## Run both reports on one input

I built [Infrastructure Drift Monitor](https://github.com/yoaoxd/infrastructure-drift-monitor) to keep those comparisons separate. The included [synthetic example](https://github.com/yoaoxd/infrastructure-drift-monitor/blob/main/examples/drift.json) runs locally with Python 3.9+ and needs no cloud credentials.

```sh
git clone https://github.com/yoaoxd/infrastructure-drift-monitor.git
cd infrastructure-drift-monitor
python3 drift.py examples/drift.json
```

```text
recorded_drift: 1 resource(s)
"aws_s3_bucket.example": update
```

The command exits with **2** for findings. Now ask for proposed actions using the same file.

```sh
python3 drift.py examples/drift.json --planned
```

```text
planned_changes: 0 resource(s)
```

Here is the detail I would flag in a code review. **The example omits `resource_changes` entirely.** The [parser](https://github.com/yoaoxd/infrastructure-drift-monitor/blob/main/drift.py) treats a missing section as an empty list. Exit code 0 means the selected report has no findings. This fixture gives us no evidence of what a real apply would do.

## Turn that distinction into a test

This small experiment models a plan proposing an update to the same bucket. Run it from the repository root. It modifies only an in-memory copy of the fixture.

```sh
python3 - <<'PY'
import json
from pathlib import Path
from drift import summarize

plan = json.loads(Path("examples/drift.json").read_text())
observed = summarize(plan)
assert observed["count"] == 1
assert "resource_changes" not in plan
assert summarize(plan, planned=True)["count"] == 0

bucket = plan["resource_drift"][0]
change = bucket["change"]
plan["resource_changes"] = [{
    "address": bucket["address"],
    "mode": "managed",
    "change": {
        "actions": ["update"],
        "before": change["after"],
        "after": change["before"]
    }
}]
proposed = summarize(plan, planned=True)
assert proposed["resources"] == observed["resources"]
assert proposed["kind"] != observed["kind"]
PY
```

The two summaries now have identical resource entries, even though the underlying values move in opposite directions. The tool deliberately leaves those values out of the report.

## How I would handle the alert

First check the workspace, plan age and whether the run refreshed the relevant resources. Then ask the person who made the change why it was necessary. If it should persist, encode it in Git and review a fresh plan. If it was temporary, verify that reverting it is safe before approving the proposed change.

In CI, route exit code 2 to review and treat 1 as a failed report. Keep the original plan in a restricted location. [Terraform’s JSON output can expose sensitive values](https://developer.hashicorp.com/terraform/cli/commands/show), and even a resource address can reveal internal names.

[Previous article — PostgreSQL](postgresql-restore.md) · [Next article — GitOps](gitops-flux.md)
