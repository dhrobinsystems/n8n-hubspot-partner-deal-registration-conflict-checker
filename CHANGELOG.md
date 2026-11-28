# Changelog

All notable changes to `n8n-hubspot-partner-deal-registration-conflict-checker` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [v1.0.0] - 2026-11-29

### Added
- **Partner Deal Registration Conflict Checker Workflow (`workflow.json`):** Added `POST /webhook/partner-deal-reg` ingress with constant-time secret verification (`crypto.timingSafeEqual`) and prospect domain/company normalization.
- **90-Day Attribution & Active Opportunity Diffing:** Implemented active-opportunity checks and lookback attribution window evaluation (`ATTRIBUTION_WINDOW_DAYS`, default `90`) to classify `AUTO_APPROVED_NET_NEW` vs. `CHANNEL_CONFLICT_ESCALATED`.
- **Sandbox Dry-Run, HubSpot Deal Upsert & Slack Alerting:** Added `SANDBOX_MODE=true` dry-run support with `sandbox_crm_context`, live HubSpot deal batch upsert, and optional Slack alerts (`ENABLE_SLACK_ALERTS`).
- **Repository Documentation & Examples:** Added `README.md`, `DISCLAIMER.md`, `LICENSE`, `.env.example`, `.gitignore`, and `examples/sample-output.md`.