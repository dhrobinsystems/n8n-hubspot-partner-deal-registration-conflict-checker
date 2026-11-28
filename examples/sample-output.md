# Sample Execution & Sanitized Output Reference

This document shows a sanitized sandbox execution of `n8n-hubspot-partner-deal-registration-conflict-checker` using synthetic test identifiers (`zzz_TEST_` prefix and `.invalid` domain).

---

## 1. Sample Inbound Partner Registration Payload (`POST /webhook/partner-deal-reg`)

```json
{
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
}