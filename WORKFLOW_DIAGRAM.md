# Company Enrichment Workflow — Overview

## What it does, in plain English

A user uploads a list of companies (Slack file, web form, or email attachment).
The **mother workflow** parses the list, splits it into batches of up to 100
rows, and stamps each row with a shared `runId` plus a `batchIndex`. For each
batch it spawns the **child workflow** in parallel.

The **child workflow** is the per-batch enrichment pipeline. For every row it:
checks whether the website is reachable, looks the company up in Salesforce,
runs Clay enrichment, and (when needed) hands the row to an AI agent that
verifies the company is still an active legal entity. The result of each row is
collected into a per-batch CSV.

Instead of dumping each batch CSV to Slack as soon as it finishes (which used
to arrive out of order with no labels), each child now POSTs its rows to the
**company-aggregator workflow**. The aggregator accumulates batches per `runId`
and only when all batches have arrived does it merge them into a single CSV
and deliver one file to the user (Slack thread reply or email reply). A
watchdog cron makes sure the user still gets a partial CSV with a clear
warning if a batch goes missing for more than 45 minutes — the run can never
silently hang forever.

## Mermaid flowchart

```mermaid
flowchart TD
  A[User uploads CSV<br/>Slack / Form / Email] --> B[Mother: parse + validate]
  B --> C{More than 100 rows?}
  C -->|Yes| D[Split into batches of 100<br/>stamp runId + batchIndex + totalBatches]
  C -->|No| D
  D --> E[Child workflow x N<br/>runs in parallel]
  E --> F[Check website reachable]
  F -->|Definitively broken| F1[Finalize: DOMAIN_CONFIRMED_BROKEN]
  F -->|Reachable or timeout| G[Search Salesforce]
  G --> H[Clay enrichment + AI Assessor]
  H -->|Clay error/timeout| H1[Finalize: Error<br/>preserves original row]
  H -->|Success| I[Finalize: row enriched]
  F1 --> J[Collect Row]
  H1 --> J
  I --> J
  J --> K[Convert batch to spreadsheet<br/>+ stamp meta]
  K --> L{_useAggregator true?}
  L -->|Yes| M[POST batch CSV to Aggregator]
  L -->|No - legacy| LX[Direct Slack/Email upload<br/>per batch]
  M --> N[Aggregator: Append & Count]
  N --> O{All N batches received?}
  O -->|No| P[Slack progress update<br/>+ respond 200 wait]
  O -->|Yes| Q[Merge all rows -> single CSV]
  Q --> R[Deliver to Slack thread<br/>or reply email]
  N -.cron every 10 min.-> W{Stalled? lastBatchAt > 45 min<br/>and received < expected}
  W -->|Yes| X[Deliver partial CSV<br/>with warning header]
```

## Reason codes you may see in the output CSV

| Reason Code | Meaning | Action |
| --- | --- | --- |
| `DOMAIN_CONFIRMED_BROKEN` | DNS / 404 / network unreachable / invalid URL — domain definitely doesn't resolve | Likely defunct; safe to skip |
| `DOMAIN_CHECK_TIMEOUT` | Website didn't respond fast enough — but did NOT confirm broken | Verify manually or retry |
| `CLAY_TIMEOUT` | Clay didn't respond within 30 minutes | Safe to retry — company not confirmed broken |
| `CLAY_ERROR` | Clay returned an HTTP error | Check Clay credentials / rate limit |
| `CLAY_NO_MATCH` | Clay ran but found no Salesforce match | Manual review |
| `TECHNICAL_ERROR` | Unhandled exception | Check execution log |
| `WATCHDOG_PARTIAL` | First row of a partial CSV — a batch went missing in flight | See "missing batches" line for which |

Every error row preserves all original columns from the user's upload, so the
CSV reader can always tie an error back to the source company.
