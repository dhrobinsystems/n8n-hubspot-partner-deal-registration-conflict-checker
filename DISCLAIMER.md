```markdown
# Disclaimer & Limitation of Liability

**Repository:** `n8n-hubspot-partner-deal-registration-conflict-checker`  
**Maintainer:** dhRobin Systems ([https://dhrobinsystems.com](https://dhrobinsystems.com))

---

## 1. Educational & Architectural Demonstration Purpose

Use at your own risk. The workflows, scripts, configuration templates, and documentation provided in this repository (`n8n-hubspot-partner-deal-registration-conflict-checker`) are for educational and architectural demonstration purposes. Nothing in this repository constitutes legal advice, partner-agreement compliance guidance, or production SLA guarantees.

## 2. No Warranty & No Liability

The author and dhRobin Systems provide this repository **"AS IS"** without warranties of any kind, express or implied, including merchantability, fitness for a particular purpose, or non-infringement. The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.

## 3. CRM Data, Lead Routing & Alerting Risks

CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Partner deal registration automations can also affect deal stage placement, account conflict routing, and partner attribution if `ATTRIBUTION_WINDOW_DAYS`, closed-stage lists, or CRM lookup logic are not tuned to your sales process. Always verify write/mutation behavior and test safely before running against live records.

## 4. User Responsibility

You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.