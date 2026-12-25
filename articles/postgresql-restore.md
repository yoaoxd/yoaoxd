[Juan De Sousa](../README.md) / PostgreSQL

# Why my PostgreSQL recovery test expects one missing row

In my recovery lab, a database with 100 restored rows can pass. A database with 101 rows can fail. The difference comes down to when the last write happened.

I want to know whether a backup can rebuild a usable database **after the original database is gone**. A row count alone leaves a lot of room for a convincing mistake. A test could connect to the original server, restore a newer dump, or return the right number of rows with the wrong contents.

## Give three writes different jobs

The [service-loss drill](https://github.com/yoaoxd/disaster-recovery-lab/blob/main/disaster_recovery_lab.py) starts with synthetic orders in an isolated PostgreSQL container. I give each set of rows a specific job.

![The lab writes IDs 1–100 before the dump, ID 101 after the dump and ID 102 after the restore.](../assets/restore.svg)

- **Rows 1–100** define the baseline. Every ID and payload must survive.
- **Row 101** marks the first transaction after the backup. It must be absent from the restore.
- **Row 102** tests whether the recovered database accepts a write and returns its payload.

PostgreSQL takes a [consistent snapshot for a logical dump](https://www.postgresql.org/docs/17/backup-dump.html). Row 101 sits outside that snapshot by design. If it appears after recovery, the first thing I would check is which database and archive the test actually used.

The lab reads the baseline in a stable order, with no concurrent writers during the dump.

```sql
SELECT id, payload FROM events ORDER BY id;
```

After removing its source container, the drill creates a fresh database, checks the archive against its saved digest and runs [`pg_restore` in one transaction](https://www.postgresql.org/docs/17/app-pgrestore.html). It compares the entire ordered result with the baseline before trying the last write.

```sql
INSERT INTO events VALUES (102, 'probe') RETURNING payload;
```

The timing of that check matters. Count the rows *after* the probe and you will see 101 rows again, even though ID 101 is absent. This is why I keep the baseline comparison and the write test separate.

## Run the experiment

Use Python 3.10+ and a running Docker engine. The lab creates its own disposable containers and synthetic data.

```sh
git clone https://github.com/yoaoxd/disaster-recovery-lab.git
cd disaster-recovery-lab
python3 -m unittest -v test_lab test_cli
python3 lab.py service-loss --rto-target 180 --rpo-target 90
```

The unit tests run without Docker. The last command needs it. Open `report.json` in the directory printed at the end of the drill.

For a successful run, expect `restored_rows = 100`, `lost_rows = 1` and `write_probe = true`. The lab also checks two clocks.

- **Recovery time** starts with failure injection and ends after the write probe. Here the target is 180 seconds.
- **Recovery point age** runs from just before the dump to failure injection. Here the target is 90 seconds. The single lost row tells us how much this fixture lost, independent of its age.

A correct restore can still miss either target. Conversely, a passing `corrupt-backup` drill means the tool rejected a damaged archive. That scenario stops before restoration.

## The check I would add before cutover

The probe runs as the database administrator. An application with a missing grant could still fail on its first request. Before routing traffic, I would repeat a representative read and write through the application using its normal database role, then measure how long the whole service took to recover.

[Explore the lab and runbook](https://github.com/yoaoxd/disaster-recovery-lab#operator-runbook) · [Next article — Terraform drift](terraform-drift.md)
