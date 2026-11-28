# n8n-hubspot-partner-deal-registration-conflict-checker

**Workflow engine in n8n that validates incoming partner portal deal registrations against existing HubSpot accounts, active opportunities, and configurable attribution windows (default 90 days), auto-approving net-new logos or routing channel conflicts.**

```text
+-----------------------+       +----------------------------------------+       +-----------------------+
|  Partner Portal Deal  | ----> |  n8n Deal Reg Conflict Checker         | ----> |  HubSpot Deals CRM    |
|  Registration Webhook |       |  1. Auth & Payload Normalization       |       |  - Auto-approved or   |
|  (Partner Code,       |       |  2. HubSpot Account / Opp / 90d Check  |       |    conflict-routed    |
|   Domain, Amount)     |       |  3. Conflict vs. Net-New Decision      |       |    deal upsert        |
+-----------------------+       +-------------------+--------------------+       +-----------------------+
                                                    |
                                                    v
                                      +-----------------------------+
                                      |  Slack Channel Ops Alert    |
                                      |  (Conflicts & Write Errors) |
                                      +-----------------------------+
```

---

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
- [⚠️ Disclaimer & Liability Limitation](#️-disclaimer--liability-limitation)
- [License](#license)

---

## Why This Design

Channel sales programs lose trust fast when partner deal registrations are approved blindly on accounts where direct sales or another partner already has an active opportunity or recent engagement—or when valid net-new logos sit stuck in manual review queues for days.

| Channel Operations Problem | Ad-Hoc Approval Failure Mode | Architectural Solution in This Workflow |
| :--- | :--- | :--- |
| **Duplicate & Active Opp Collisions** | Partners register accounts that already have open deals in HubSpot, causing commission disputes or rep friction. | Evaluates active non-closed opportunities (`active_opportunities`) and flags `ACTIVE_OPPORTUNITY_EXISTS` before auto-approving. |
| **Attribution Window Blind Spots** | Recent sales or partner touches within the lookback window are overlooked when deals are closed or early-stage. | Evaluates lookback timestamps against `ATTRIBUTION_WINDOW_DAYS` (default `90`) and flags `WITHIN_ATTRIBUTION_WINDOW` with exact age in days. |
| **Slow Net-New Logo Turnaround** | Every registration requires manual spreadsheet checks even when no account or recent touch exists. | Automatically classifies clean submissions as `AUTO_APPROVED_NET_NEW` and assigns the configured `HS_STAGE_PARTNER_PENDING` stage. |
| **Idempotent Deal Upserts** | Retried partner portal submissions create duplicate HubSpot deals for the same registration. | Derives a deterministic `partner_registration_key` (`partner_reg_<partner_code>_<domain_or_company>`) for `/crm/v3/objects/deals/batch/upsert`. |
| **Accidental Live CRM Writes** | Testing partner portal webhooks mutates live HubSpot deals or spams Slack channel ops. | Ships with `SANDBOX_MODE=true` and `ENABLE_SLACK_ALERTS=false` by default, supporting inline `sandbox_crm_context` fixtures for dry-run testing. |

---

## Architecture & Node Breakdown

![Workflow Overview](assets/workflow-overview.png)

### Visual Flow Diagram (Mermaid)

```mermaid
flowchart TD
    A["Inbound Partner Registration Webhook (POST)"] --> B["Normalize Registration & Config"]
    B --> C{"Gate: Valid Registration?"}
    C -- "No (400 / 401)" --> D["Build Rejected Registration Response"]
    D --> E["Respond Rejected Registration"]
    C -- "Yes" --> F{"Gate: Sandbox Lookup Mode?"}
    F -- "True (SANDBOX_MODE)" --> G["Load Sandbox CRM Context"]
    F -- "False (Live)" --> H["Search HubSpot Company by Domain"]
    H --> I["Normalize HubSpot Lookup Context"]
    G --> J["Evaluate 90-Day Attribution & Conflicts"]
    I --> J
    J --> K{"Gate: SANDBOX_MODE Write?"}
    K -- "True (Default)" --> L["Simulate HubSpot Deal Write (Sandbox)"]
    K -- "False (Live)" --> M["Upsert Partner Deal in HubSpot"]
    L --> N["Finalize Registration & Alert State"]
    M --> N
    N --> O{"Gate: Emit Slack Alert?"}
    O -- "Yes" --> P["Notify Channel Ops (Slack)"]
    O -- "No" --> Q["Respond Registration Decision"]
    P --> Q
```

### Stage-by-Stage Node Breakdown

1. **Triggers, Config & Normalization**
   - **`Inbound Partner Registration Webhook`**: Listens for `POST /webhook/partner-deal-reg` with `responseMode: responseNode`.
   - **`Normalize Registration & Config`**: Parses boolean/numeric environment variables (`SANDBOX_MODE`, `ENABLE_SLACK_ALERTS`, `ATTRIBUTION_WINDOW_DAYS`, `HS_CLOSED_DEAL_STAGES`), verifies `X-Partner-Reg-Secret` via `crypto.timingSafeEqual`, extracts and normalizes `prospect_domain` (stripping protocols, `www.`, paths, or email prefixes), and captures optional `sandbox_crm_context`.
   - **`Gate: Valid Registration?`**: Rejects unauthorized calls (`401`) or payloads missing `partner_code` / `prospect_company` / `prospect_domain` (`400`) via **`Build Rejected Registration Response`** and **`Respond Rejected Registration`**.

2. **Data Fetching, Extraction, Diffing & Conflict Matching**
   - **`Gate: Sandbox Lookup Mode?`**: Routes `SANDBOX_MODE=true` executions to **`Load Sandbox CRM Context`** and live executions to **`Search HubSpot Company by Domain`** (`POST https://api.hubapi.com/crm/v3/objects/companies/search`) + **`Normalize HubSpot Lookup Context`**.
   - **`Evaluate 90-Day Attribution & Conflicts`**: Filters out closed stages (`HS_CLOSED_DEAL_STAGES`), checks active opportunities, calculates age in days between `submitted_at_utc` and prior touch/deal timestamps against `ATTRIBUTION_WINDOW_DAYS` (default `90`), and sets `decision_status` to `CHANNEL_CONFLICT_ESCALATED` or `AUTO_APPROVED_NET_NEW`.

3. **Rate Limits, Retries, Target Writes & Reporting**
   - **`Gate: SANDBOX_MODE Write?`**: Simulates deal creation/upsert in **`Simulate HubSpot Deal Write (Sandbox)`** when `true`, or calls **`Upsert Partner Deal in HubSpot`** (`POST /crm/v3/objects/deals/batch/upsert`, `timeout: 15000`, `continueOnFail: true`) when `false`.
   - **`Finalize Registration & Alert State` & `Notify Channel Ops (Slack)`**: Evaluates whether Slack alerts should fire (`ENABLE_SLACK_ALERTS=true` on conflicts or write failures) and returns the structured decision response via **`Respond Registration Decision`**.

---

## Prerequisites & Required Scopes / Credentials

### Runtime & n8n Requirements
- **n8n Version:** `v1.40.0` or later (self-hosted or n8n Cloud with `crypto` enabled in Code nodes).
- **Pre-Run Checklist:**
  - Confirm `SANDBOX_MODE=true` for initial testing.
  - Set `PARTNER_REG_SHARED_SECRET` if your partner portal sends `X-Partner-Reg-Secret`.
  - Create custom HubSpot deal properties before enabling live writes.

### HubSpot & Slack Credentials
- **HubSpot Credential:** Private App or OAuth token (`YOUR_HUBSPOT_CREDENTIAL` / `YOUR_HUBSPOT_CREDENTIAL_ID`) with `crm.objects.companies.read`, `crm.objects.deals.read`, `crm.objects.deals.write`, and `crm.schemas.deals.read`.
- **Recommended Custom HubSpot Deal Properties:** `partner_code`, `partner_tier`, `partner_registration_key`, `partner_reg_decision`, `partner_reg_approval_status`, `partner_reg_conflict_count`, `partner_reg_submitted_at`.
- **Slack Credential (Optional):** Slack Bot token (`YOUR_SLACK_CREDENTIAL` / `YOUR_SLACK_CREDENTIAL_ID`) with `chat:write` for `YOUR_SLACK_CHANNEL_NAME`.

---

## Quick Start & Staged Go-Live Steps

### Step 1: Configure Environment Variables
Copy `.env.example` to `.env` in your n8n runtime environment and review `ATTRIBUTION_WINDOW_DAYS` (default `90`) and stage IDs while keeping `SANDBOX_MODE=true`.

### Step 2: Import Workflow & Bind Credentials
1. In n8n, open **Workflows -> Import from File** and import `workflow.json`.
2. Attach `YOUR_HUBSPOT_CREDENTIAL` and (if enabled) `YOUR_SLACK_CREDENTIAL`.
3. Keep `SANDBOX_MODE=true` and activate the workflow.

### Step 3: Run Sandbox Conflict & Net-New Tests
Send a synthetic registration payload with `zzz_TEST_` markers and `.invalid` domain:

```bash
curl -X POST "https://your-n8n-instance.example/webhook/partner-deal-reg" \
  -H "Content-Type: application/json" \
  -H "X-Partner-Reg-Secret: YOUR_PARTNER_REG_SHARED_SECRET" \
  -d '{
    "partner_code": "zzz_TEST_PARTNER_01",
    "partner_tier": "GOLD",
    "prospect_company": "zzz_TEST_Northstar Cloud Ltd",
    "prospect_domain": "zzz_test_northstar.example.invalid",
    "estimated_deal_amount": 36000,
    "submitted_at": "2026-11-28T12:00:00.000Z",
    "sandbox_crm_context": {
      "existing_company_found": true,
      "active_opportunities": [
        { "stage": "presentationscheduled" }
      ],
      "recent_touches_or_deals": [
        { "source": "direct_ae_opportunity", "stage": "presentationscheduled", "timestamp_utc": "2026-10-15T10:00:00.000Z" }
      ]
    }
  }'
```

Verify `"decision_status": "CHANNEL_CONFLICT_ESCALATED"`, `"conflicts_detected": 2`, and `"live_crm_mutation_executed": false`.

### Step 4: Controlled Live Cutover
1. Verify custom HubSpot deal properties and stage IDs (`HS_STAGE_PARTNER_PENDING`, `HS_STAGE_CONFLICT_REVIEW`).
2. Set `SANDBOX_MODE=false` in `.env` and reload n8n.
3. Run a synthetic smoke test against a test domain, inspect the created/updated HubSpot deal, and remove the synthetic test deal afterward.

---

## Configuration / Environment Variables & Parameters

| Variable | Type | Default | Required | Behavior |
| :--- | :--- | :--- | :--- | :--- |
| `SANDBOX_MODE` | Boolean | `true` | Yes | Uses `sandbox_crm_context` and simulates HubSpot deal writes when `true`. |
| `ATTRIBUTION_WINDOW_DAYS` | Number | `90` | Yes | Lookback window in days used to flag `WITHIN_ATTRIBUTION_WINDOW` conflicts. |
| `HS_CLOSED_DEAL_STAGES` | CSV String | `closedwon,closedlost` | No | Comma-separated deal stage IDs treated as closed when filtering active opportunities. |
| `HS_STAGE_PARTNER_PENDING` | String | `qualifiedtobuy` | No | HubSpot deal stage assigned when a registration is `AUTO_APPROVED_NET_NEW`. |
| `HS_STAGE_CONFLICT_REVIEW` | String | `decisionmakerboughtin` | No | HubSpot deal stage assigned when a registration triggers `CHANNEL_CONFLICT_ESCALATED`. |
| `PARTNER_REG_SHARED_SECRET` | String | — | Recommended | Expected `X-Partner-Reg-Secret` header value; verified via `crypto.timingSafeEqual`. |
| `ENABLE_SLACK_ALERTS` | Boolean | `false` | No | Sends channel ops notifications to `YOUR_SLACK_CHANNEL_NAME` on conflicts or write errors. |

---

## Data / Payload / Field / Assertion Reference

### Conflict Decision Rules

| Condition | Conflict Type | Decision Status | HubSpot Stage |
| :--- | :--- | :--- | :--- |
| No active non-closed opportunities and no touch/deal within `ATTRIBUTION_WINDOW_DAYS` | None | `AUTO_APPROVED_NET_NEW` | `HS_STAGE_PARTNER_PENDING` |
| One or more non-closed opportunities exist | `ACTIVE_OPPORTUNITY_EXISTS` | `CHANNEL_CONFLICT_ESCALATED` | `HS_STAGE_CONFLICT_REVIEW` |
| Prior touch or deal timestamp falls within `0..ATTRIBUTION_WINDOW_DAYS` prior to `submitted_at_utc` | `WITHIN_ATTRIBUTION_WINDOW` | `CHANNEL_CONFLICT_ESCALATED` | `HS_STAGE_CONFLICT_REVIEW` |

---

## Error Handling, Rate Limits & Edge Cases

- **Missing Identifiers (`400`):** Requests lacking `partner_code` or both `prospect_company` and `prospect_domain` return HTTP `400` (`MISSING_PARTNER_IDENTIFIER` or `MISSING_PROSPECT_COMPANY_OR_DOMAIN`).
- **HubSpot API Errors & Rate Limits:** Both `Search HubSpot Company by Domain` and `Upsert Partner Deal in HubSpot` have timeout guards (`12000ms` / `15000ms`) and `continueOnFail: true`, recording `LIVE_WRITE_FAILED` without crashing the workflow response.
- **Domain Normalization:** Input domains are lowercased and stripped of `http(s)://`, `www.`, paths, or `user@` prefixes so `https://www.Example.INVALID/pricing` normalizes cleanly to `example.invalid`.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| Webhook returns HTTP `401` (`UNAUTHORIZED_PARTNER_REG_SECRET`) | Missing or mismatched `X-Partner-Reg-Secret` header. | Send the exact `PARTNER_REG_SHARED_SECRET` value in `X-Partner-Reg-Secret`. |
| Webhook returns HTTP `400` (`MISSING_PROSPECT_COMPANY_OR_DOMAIN`) | Payload omitted both `prospect_company` and `prospect_domain`. | Include at least one of `prospect_company`, `prospect_domain`, or `prospect_email` in the request body. |
| Net-new company is flagged as a conflict | `sandbox_crm_context` included a touch within 90 days or an active stage outside `HS_CLOSED_DEAL_STAGES`. | Check `conflict_evaluation.conflicts` and adjust `ATTRIBUTION_WINDOW_DAYS` or `HS_CLOSED_DEAL_STAGES` as needed. |
| No live deals appear in HubSpot | `SANDBOX_MODE` is still `true`. | Complete dry-run tests first, then set `SANDBOX_MODE=false` and restart n8n. |

---

## Repository Layout

```text
n8n-hubspot-partner-deal-registration-conflict-checker/
├── workflow.json                 # Importable n8n partner deal registration conflict checker workflow
├── README.md                     # Complete architectural documentation, conflict rules & setup guide
├── DISCLAIMER.md                 # Standalone liability limitation & CRM automation risk disclaimer
├── LICENSE                       # MIT License (© 2026 dhRobin Systems)
├── CHANGELOG.md                  # Semantic changelog starting at v1.0.0
├── .env.example                  # Sanitized environment configuration template
├── .gitignore                    # Ignores local secrets, .env files, test artifacts & OS files
└── examples/
    └── sample-output.md          # Sanitized sample partner registration payload & conflict decision output
```

---

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

---

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-partner-deal-registration-conflict-checker`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

---

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
