# n8n-hubspot-contact-secondary-email-promotion-resolver

Detects when a HubSpot contact's primary email hard-bounces while a valid secondary email exists in `hs_additional_emails`, promotes the candidate address to primary `email`, and archives the dead address safely behind `DRY_RUN` and `SANDBOX_MODE` gates.

```text
[Scheduled / Webhook Trigger]
        |
        v
[Load & Normalize Config] ---> [Validate Safety Gates & Window]
                                        |
                                        v
                        [Search HubSpot Bounced Contacts]
                                        |
                                        v
                       [Evaluate Bounce & Secondary Diff]
                                        |
                         +--------------+--------------+
                         |                             |
                   (Eligible=true)               (Eligible=false)
                         |                             |
                         v                             v
                [DRY_RUN=false Check]         [Record Skipped]
                   /             \                     |
          (Live=true)       (DryRun=true)              |
                /                 \                    |
               v                   v                   |
      [PATCH HubSpot Contact]  [Record Planned]        |
                \                 /                    |
                 +-------+-------+                     |
                         |                             |
                         +--------------+--------------+
                                        |
                                        v
                       [Aggregate Run Summary & Audit]
                                        |
                                        v
                          [Publish Audit to Slack]
```

```mermaid
flowchart LR
  A["Scheduled Bounce Poll Trigger"] --> C["Load & Normalize Runtime Config"]
  B["Manual / Webhook Dispatch Trigger"] --> C
  C --> D["Validate Safety Gates & Window"]
  D --> E["Search Bounced Contacts With Secondary Emails"]
  E --> F["Evaluate Bounce & Secondary Email Diff"]
  F --> G["Is Contact Eligible for Promotion?"]
  G -- "Yes" --> H["Is Live Mutation Enabled?"]
  G -- "No" --> K["Record Skipped Evaluation"]
  H -- "Live Write" --> I["Promote Secondary Email & Archive Dead Email"]
  H -- "Dry Run" --> J["Record Dry-Run Planned Mutation"]
  I --> L["Record Live Promotion Result"]
  J --> M["Aggregate Run Summary & Audit Report"]
  K --> M
  L --> M
  M --> N["Publish Audit Summary to Slack"]
```

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [Disclaimer & Liability Limitation](#disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Bounced primary email addresses silently break sales cadences, marketing nurtures, billing reminders, and CRM reporting when contacts already have an active secondary address stored in `hs_additional_emails`. Naive overwrite workflows risk promoting malformed addresses, re-promoting previously archived addresses, or mutating live production records during testing.

| Concern | Failure Mode Without Safeguards | Design Solution in This Workflow |
| --- | --- | --- |
| **Reliability** | Transient HubSpot API errors or timeouts abort batch runs mid-flight. | Built-in retry policies on HubSpot HTTP search and patch requests plus deterministic batch aggregation. |
| **Idempotency** | Repeated runs re-process the same contact and append duplicate archived emails. | Checks whether `primaryEmail` is already present in `archivedEmailsProperty` and whether `promotionStatusProperty` equals `PROMOTED`, deduplicating via `Set`. |
| **Safety Gates** | Accidental production mutations during initial setup or payload testing. | Defaults to `DRY_RUN=true` and `SANDBOX_MODE=true`; requires explicit opt-in for live writes and restricts sandbox runs to `zzz_TEST_` records. |
| **Observability** | Silent failures or unclear outcomes across large contact batches. | Classifies every record into explicit decisions (`PROMOTED_LIVE`, `DRY_RUN_PLANNED`, `SKIPPED_*`) and posts a run summary to Slack. |
| **Schema & Data Integrity** | Promoting disposable, `.example`/`.invalid`/`.test`, or malformed email strings corrupts primary CRM identity. | Validates email syntax, filters placeholder/disposable domains, excludes previously archived addresses, and updates `hs_additional_emails` cleanly. |
| **Failure Modes** | Partial batch failures or missing secondary emails leave records ambiguous. | Isolates ineligible records on a non-mutating branch and surfaces structured counts in the run summary. |

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

The workflow is organized into six operational stages across 14 active nodes and 3 documentation sticky notes in `workflow.json`.

| Stage | Workflow Nodes | Responsibility |
| --- | --- | --- |
| **1. Triggers** | `Scheduled Bounce Poll Trigger`, `Manual / Webhook Dispatch Trigger` | Polls every 15 minutes or accepts an on-demand JSON payload (`contactId`, `dryRun`) over HTTP POST. |
| **2. Config & Normalization** | `Load & Normalize Runtime Config`, `Validate Safety Gates & Window` | Reads environment variables and optional webhook overrides, enforces safe defaults (`DRY_RUN=true`, `SANDBOX_MODE=true`), clamps numeric bounds, and generates a unique `runId`. |
| **3. Data Fetching & Extraction** | `Search Bounced Contacts With Secondary Emails` | Queries `POST /crm/v3/objects/contacts/search` for contacts with bounce indicators (`hs_email_bounce=1` or `hs_email_hard_bounce_reason` present) and `hs_additional_emails` populated. |
| **4. Validation, Diffing & Matching** | `Evaluate Bounce & Secondary Email Diff`, `Is Contact Eligible for Promotion?`, `Is Live Mutation Enabled (DRY_RUN=false)?` | Applies sandbox filtering (`zzz_TEST_`), idempotency checks, email syntax/domain checks, and separates live mutations from dry-run and skipped items. |
| **5. Rate Limits, Retries & Mutation** | `Promote Secondary Email & Archive Dead Email` | Executes `PATCH /crm/v3/objects/contacts/{contactId}` with retry logic (`maxTries: 4`) only when `eligible=true` and `DRY_RUN=false`. |
| **6. State, Auditing & Reporting** | `Record Live Promotion Result`, `Record Dry-Run Planned Mutation`, `Record Skipped Evaluation`, `Aggregate Run Summary & Audit Report`, `Publish Audit Summary to Slack` | Normalizes outcomes, computes batch counters, and sends a run summary to the configured Slack audit channel. |

## Prerequisites & Required Scopes / Credentials

Before importing or activating `workflow.json`, prepare the following environment and CRM prerequisites:

- **n8n Runtime:** Self-hosted or cloud n8n instance supporting `n8n-nodes-base.scheduleTrigger`, `n8n-nodes-base.webhook`, `n8n-nodes-base.set`, `n8n-nodes-base.code`, `n8n-nodes-base.if`, `n8n-nodes-base.httpRequest`, and `n8n-nodes-base.slack` (workflow `settings.executionOrder` set to `v1`).
- **HubSpot Private App Token (`YOUR_HUBSPOT_CREDENTIAL`):** Configure a HubSpot App Token credential in n8n with contact read and write scopes:
  - `crm.objects.contacts.read`
  - `crm.objects.contacts.write`
- **HubSpot Custom Contact Properties:** Create these two custom properties on the Contact object before enabling live mutations (or map them via environment variables):
  - `hs_archived_emails` (Single-line text or Multi-line text): stores semicolon-delimited historical/bounced email addresses.
  - `secondary_email_promotion_status` (Single-line text): tracks promotion state such as `PROMOTED`.
- **Slack Credential (`YOUR_SLACK_CREDENTIAL`):** Configure a Slack Bot/API credential with permission to post messages (`chat:write`) to `YOUR_SLACK_CHANNEL_NAME`.

### Pre-Run Checklist

- [ ] Confirm `DRY_RUN` is set to `true` and `SANDBOX_MODE` is set to `true` for initial testing.
- [ ] Confirm custom properties `hs_archived_emails` and `secondary_email_promotion_status` exist in HubSpot.
- [ ] Create at least one synthetic test contact prefixed with `zzz_TEST_` that has a bounced primary email and a valid secondary email in `hs_additional_emails`.
- [ ] Replace `YOUR_HUBSPOT_CREDENTIAL_ID`, `YOUR_SLACK_CREDENTIAL_ID`, and `YOUR_SLACK_CHANNEL_NAME` placeholders after import.

## Quick Start & Staged Go-Live Steps

Follow these four stages to validate safely before enabling production writes.

### Step 1: Import and Configure Credentials

1. Copy `.env.example` to `.env` and populate your runtime values.
2. Import `workflow.json` into n8n.
3. Attach `YOUR_HUBSPOT_CREDENTIAL` to `Search Bounced Contacts With Secondary Emails` and `Promote Secondary Email & Archive Dead Email`, and attach `YOUR_SLACK_CREDENTIAL` to `Publish Audit Summary to Slack`.

### Step 2: Run in Sandbox + Dry-Run Mode (`SANDBOX_MODE=true`, `DRY_RUN=true`)

Trigger the workflow manually or post a test payload to the webhook URL:

```bash
curl -X POST "https://your-n8n-instance.example/webhook/hubspot-secondary-email-promotion-resolver" \
  -H "Content-Type: application/json" \
  -d '{
    "contactId": "9000000001",
    "dryRun": true
  }'
```

Inspect `Aggregate Run Summary & Audit Report` to verify that `DRY_RUN_PLANNED` appears for your `zzz_TEST_` contact and that no HubSpot contact properties were modified.

### Step 3: Run Controlled Live Test on a Single Synthetic Contact (`SANDBOX_MODE=true`, `DRY_RUN=false`)

Set `DRY_RUN=false` while keeping `SANDBOX_MODE=true` so only `zzz_TEST_` records can be mutated:

```bash
curl -X POST "https://your-n8n-instance.example/webhook/hubspot-secondary-email-promotion-resolver" \
  -H "Content-Type: application/json" \
  -d '{
    "contactId": "9000000001",
    "dryRun": false
  }'
```

Verify in HubSpot that `email` was updated to the chosen secondary address, the old address was added to `hs_archived_emails`, and `secondary_email_promotion_status` was set to `PROMOTED`.

### Step 4: Enable Production Mode (`SANDBOX_MODE=false`, `DRY_RUN=false`)

Once test results and Slack audit messages match expectations, switch `SANDBOX_MODE=false` with `DRY_RUN=false` and activate the schedule trigger for automated 15-minute polling.

## Configuration / Environment Variables & Parameters

| Variable / Parameter | Type | Default | Operational Behavior |
| --- | --- | --- | --- |
| `DRY_RUN` | boolean | `true` | When `true`, computes planned mutations (`DRY_RUN_PLANNED`) without calling `PATCH /crm/v3/objects/contacts/{id}`. |
| `SANDBOX_MODE` | boolean | `true` | When `true`, skips any contact that does not have `zzz_TEST_` in `firstname`, `lastname`, or `email`. |
| `MAX_BATCH_SIZE` | number | `25` | Clamped to `1..100`; controls the `limit` sent to HubSpot Contact Search per execution. |
| `LOOKBACK_HOURS` | number | `24` | Clamped to `1..720`; computes `sinceIso` for run window metadata. |
| `RETRY_MAX_ATTEMPTS` | number | `4` | Clamped to `1..8`; maximum retry count for transient HTTP failures. |
| `RETRY_BASE_DELAY_MS` | number | `750` | Clamped to `100..10000`; base backoff delay in milliseconds. |
| `ARCHIVED_EMAILS_PROPERTY` | string | `hs_archived_emails` | HubSpot contact property name storing archived primary email addresses. |
| `PROMOTION_STATUS_PROPERTY` | string | `secondary_email_promotion_status` | HubSpot contact property name recording promotion status (`PROMOTED`). |
| `SLACK_AUDIT_CHANNEL` | string | `YOUR_SLACK_CHANNEL_NAME` | Target Slack channel name or ID receiving the run summary message. |
| `contactId` (webhook/body) | string | `""` | Optional filter to evaluate only a single HubSpot contact ID during targeted runs. |
| `dryRun` (webhook/body) | boolean | `null` | Optional per-request boolean override (`true` or `false`) when invoking the webhook trigger. |

## Data / Payload / Field / Assertion Reference

### HubSpot Contact Search Request Body

`Search Bounced Contacts With Secondary Emails` queries `https://api.hubapi.com/crm/v3/objects/contacts/search`:

```json
{
  "filterGroups": [
    {
      "filters": [
        { "propertyName": "hs_email_bounce", "operator": "EQ", "value": "1" },
        { "propertyName": "hs_additional_emails", "operator": "HAS_PROPERTY" }
      ]
    },
    {
      "filters": [
        { "propertyName": "hs_email_hard_bounce_reason", "operator": "HAS_PROPERTY" },
        { "propertyName": "hs_additional_emails", "operator": "HAS_PROPERTY" }
      ]
    }
  ],
  "limit": 25
}
```

### HubSpot Contact Mutation Payload (`PATCH /crm/v3/objects/contacts/{contactId}`)

When `eligible=true` and `DRY_RUN=false`, the workflow sends:

```json
{
  "properties": {
    "email": "alex.morgan@company.example",
    "hs_additional_emails": "backup.contact@company.example",
    "hs_archived_emails": "zzz_test_old@bounced-domain.invalid",
    "secondary_email_promotion_status": "PROMOTED"
  }
}
```

### Candidate Validation & Decision Rules

| Decision Code | Trigger Condition | Mutation Executed? |
| --- | --- | --- |
| `PROMOTED_LIVE` | Contact passes sandbox, idempotency, bounce, and secondary email checks with `DRY_RUN=false`. | Yes (`PATCH` contact) |
| `DRY_RUN_PLANNED` | Contact passes all eligibility checks while `DRY_RUN=true`. | No (audit only) |
| `SKIPPED_SANDBOX_FILTER` | `SANDBOX_MODE=true` and record lacks `zzz_TEST_` marker. | No |
| `SKIPPED_ALREADY_PROMOTED` | Current primary email is already in `archivedEmails` and status is `PROMOTED`. | No |
| `SKIPPED_NO_HARD_BOUNCE` | No bounce indicator (`hs_email_bounce >= 1`, `hs_email_hard_bounce_reason`, or `hs_email_quarantined`) or empty `email`. | No |
| `SKIPPED_NO_VALID_SECONDARY` | No candidate in `hs_additional_emails` passes regex validation, non-disposable domain check, and archive deduplication. | No |
| `NO_MATCHING_CONTACTS` | HubSpot search returned zero results for the active query filters. | No |

## Error Handling, Rate Limits & Edge Cases

- **HTTP & Rate-Limit Retries:** Both HubSpot HTTP nodes configure `retry.enabled: true` (`maxTries: 4`, `waitBetweenTries: 1000` or `1200` ms) to absorb transient `429` rate limits and `5xx` responses.
- **Empty & Malformed Secondary Email Strings:** `parseSecondaryEmails` splits values on `;`, `,`, `|`, or newlines, trims whitespace, lowercases addresses, and ignores empty tokens or `.example` / `.invalid` / `.test` / disposable domains.
- **Idempotency & Duplicate Prevention:** Existing archived addresses are parsed and merged via `Array.from(new Set([...archivedEmails, primaryEmail]))` so repeated runs do not duplicate historical addresses.
- **Concurrency & Re-Runs:** If a contact is evaluated concurrently or across multiple poll cycles, once `email` is updated and `primaryEmail` is added to `hs_archived_emails` with `secondary_email_promotion_status=PROMOTED`, subsequent runs skip re-promoting the same dead address.
- **Rollback & Cleanup:** Because the previous primary email is written to `hs_archived_emails` and the selected secondary email is removed from `hs_additional_emails`, an operator can roll back a contact by restoring `email` from `hs_archived_emails`, returning the promoted address to `hs_additional_emails`, and clearing `secondary_email_promotion_status`.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| Contacts are evaluated as `SKIPPED_SANDBOX_FILTER` | `SANDBOX_MODE` is still `true` and contact names/emails do not include `zzz_TEST_`. | Use `zzz_TEST_` test records during testing, or set `SANDBOX_MODE=false` for production records. |
| No live changes appear in HubSpot | `DRY_RUN` is `true` (default) or `dryRun: true` was passed in the webhook payload. | Set `DRY_RUN=false` in environment config and pass `"dryRun": false` if overriding via webhook. |
| HubSpot returns `401` or `403` on Search or PATCH | Missing token scopes or unassigned credential on the HTTP Request node. | Verify `crm.objects.contacts.read` and `crm.objects.contacts.write` scopes on `YOUR_HUBSPOT_CREDENTIAL`. |
| HubSpot rejects `PATCH` due to unknown property | `hs_archived_emails` or `secondary_email_promotion_status` does not exist in HubSpot. | Create both custom contact properties in HubSpot or update `ARCHIVED_EMAILS_PROPERTY` and `PROMOTION_STATUS_PROPERTY`. |
| Slack audit node fails to post | Invalid channel name or bot lacks `chat:write` / channel access. | Confirm `SLACK_AUDIT_CHANNEL` matches a valid channel and invite the Slack app to the channel. |

## Repository Layout

```text
n8n-hubspot-contact-secondary-email-promotion-resolver/
├── .env.example
├── .gitignore
├── CHANGELOG.md
├── DISCLAIMER.md
├── LICENSE
├── README.md
├── workflow.json
└── examples/
    └── sample-output.md
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-contact-secondary-email-promotion-resolver`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
