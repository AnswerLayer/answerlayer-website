---
title: API Pipelines
description: Refresh API-backed datasets through governed pipeline runs, retries, schedules, and metadata synchronization.
order: 18
section: Endpoints
---

API Pipelines pull data from an external API and publish governed datasets into the data lake queried by AnswerLayer. A pipeline has immutable package revisions, one promoted active revision, durable run history, optional dataset scope, and an optional schedule.

Use the CLI for operator workflows or call the REST API from your backend when an upstream system should trigger a refresh automatically. The AnswerLayer web application focuses on pipeline health, freshness, schedules, run history, and failures; start production runs through the CLI or API.

## Before you start

You need:

- the root URL of the AnswerLayer installation;
- an API key with `api_pipeline:read` to inspect pipelines and runs and
  `api_pipeline:execute` to start or control refreshes;
- the ID of an enabled pipeline with an active revision.

CLI workflows that use `--wait` need both scopes because the CLI starts the run and then reads its status. Grant `api_pipeline:write` only to administrators who manage pipeline definitions and revisions. See [Authentication](/docs/authentication#scopes) for the complete scope matrix.

Configure the CLI for the installation, then find the pipeline ID:

```bash
answerlayer init \
  --base-url https://answerlayer.your-company.com \
  --api-key al_live_...

answerlayer pipelines list --json
```

## Refresh every dataset

Start the promoted revision and wait for publication to finish:

```bash
answerlayer pipelines runs start <pipeline-id> \
  --idempotency-key <source-event-id> \
  --wait \
  --json
```

Use a stable upstream event, release, or version identifier as the idempotency key. If the request times out or its response is lost, retry with the same key. AnswerLayer returns the original matching run instead of starting a duplicate. Use a new key only for a genuinely new refresh event.

Without `--wait`, the command returns as soon as the run is accepted. `--wait` polls that exact run until publication succeeds, fails, or is cancelled.

## Refresh selected datasets

Limit the run to one or more dataset identifiers exposed by the promoted package:

```bash
answerlayer pipelines runs start <pipeline-id> \
  --dataset agep \
  --dataset agepxbplp \
  --idempotency-key census-2021-release-4 \
  --wait \
  --json
```

Dataset scope is fail-closed. A requested identifier that is not in the active package's resolved catalogue causes the run to fail rather than silently refreshing a different dataset.

## Trigger a refresh through the API

An upstream service can start the same workflow directly:

```bash
curl -X POST \
  "$ANSWERLAYER_BASE_URL/api/v1/api-pipelines/$PIPELINE_ID/runs" \
  -H "X-API-Key: $ANSWERLAYER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "idempotency_key": "remplan-community-release-42",
    "datasets": ["agep", "agepxbplp"]
  }'
```

Omit `datasets` to refresh every dataset selected by the active package. The endpoint returns `202 Accepted` with the durable run record. Capture its `id`, then poll that exact run:

```bash
curl \
  "$ANSWERLAYER_BASE_URL/api/v1/api-pipelines/$PIPELINE_ID/runs/$RUN_ID" \
  -H "X-API-Key: $ANSWERLAYER_API_KEY"
```

Run states are `queued`, `running`, `cancelling`, `succeeded`, `failed`, and `cancelled`. The response also reports the active stage, resolved dataset scope, completed and failed work, row and byte totals, output locations, and redacted failure evidence.

To inspect recent runs and the currently active run:

```bash
curl \
  "$ANSWERLAYER_BASE_URL/api/v1/api-pipelines/$PIPELINE_ID/runs?limit=50" \
  -H "X-API-Key: $ANSWERLAYER_API_KEY"
```

Only one run can be active for a pipeline. A second start request returns `409 Conflict` with the active run ID. Inspect or cancel that run instead of starting another with a different idempotency key.

## Publication and metadata readiness

A successful publish makes the output durable. AnswerLayer then synchronizes metadata for affected Athena tables so newly created or changed tables become discoverable to inquiry.

Publication status and metadata-sync status are separate. The run response exposes `metadata_sync_status` as `pending`, `running`, `succeeded`, or `failed`, together with any actionable error. CLI `--wait` waits for publication, not for metadata synchronization.

For a data-only refresh whose table schema is unchanged, publication success is normally the relevant completion signal. When a run creates or changes tables or columns, wait for `metadata_sync_status: succeeded` before treating the new schema as discoverable through inquiry.

If publication succeeded but metadata synchronization failed, retry only the metadata work:

```bash
curl -X POST \
  "$ANSWERLAYER_BASE_URL/api/v1/api-pipelines/$PIPELINE_ID/runs/$RUN_ID/metadata-sync/retry" \
  -H "X-API-Key: $ANSWERLAYER_API_KEY"
```

This does not republish the datasets.

## Retry, inspect, or cancel a run

Inspect an exact run:

```bash
answerlayer pipelines runs get <pipeline-id> <run-id> --json
```

Retry a terminal publish run with a new idempotency key:

```bash
answerlayer pipelines runs retry <pipeline-id> <run-id> \
  --idempotency-key <source-event-id>-retry-1 \
  --wait \
  --json
```

A publish retry preserves the original revision and requested dataset scope. It resumes from the previous durable checkpoint, so datasets already published by that run are skipped.

Cancel an active run:

```bash
answerlayer pipelines runs cancel <pipeline-id> <run-id> --json
```

If a polling request returns a transient server error while work is still active, retain the run ID and retry the `get` request. Do not start another run; the original task may still complete, and the idempotency key protects a repeated start request from duplication.

## Schedule recurring refreshes

Create a schedule in the customer installation:

```bash
answerlayer pipelines schedule set <pipeline-id> \
  --expression 'cron(0 2 * * ? *)' \
  --json
```

New schedules are unarmed by default. Review the expression, then enable it explicitly:

```bash
answerlayer pipelines schedule get <pipeline-id> --json
answerlayer pipelines schedule resume <pipeline-id> --json
```

Pause, update, or delete the schedule with:

```bash
answerlayer pipelines schedule pause <pipeline-id> --json
answerlayer pipelines schedule update <pipeline-id> \
  --expression 'rate(12 hours)' --json
answerlayer pipelines schedule delete <pipeline-id>
```

Scheduled extraction runs independently of the AnswerLayer web process. Disabling or archiving a pipeline prevents its schedule from launching new work.

## Common errors

| Status | Meaning |
|---|---|
| `403` | The API key is missing the required `api_pipeline` scope. |
| `404` | The pipeline or run does not exist in the authenticated organization. |
| `409` | The pipeline is disabled or archived, has no active revision, or already has an active run. |
| `422` | Dataset identifiers, the idempotency key, or another request field is invalid. |
| `502` | AnswerLayer could not launch or reconcile the isolated extraction task. Retain the run ID and inspect it before retrying. |

Never put source credentials, API tokens, passwords, certificates, or CA material in a pipeline package or revision configuration. Pipeline packages refer to credentials managed by the customer installation's secret interfaces.
