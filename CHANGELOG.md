# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-12-01

### Added
- Initial release of `n8n-hubspot-contact-secondary-email-promotion-resolver` workflow (`workflow.json`).
- Scheduled 15-minute polling trigger and manual/webhook dispatch trigger with optional `contactId` and `dryRun` overrides.
- Safe-by-default runtime controls enforcing `DRY_RUN=true` and `SANDBOX_MODE=true` unless explicitly overridden.
- HubSpot CRM v3 Contact Search for bounced contacts with `hs_additional_emails` populated.
- Candidate secondary email validation, disposable/placeholder domain filtering, idempotency guards, and archived email deduplication.
- Controlled `PATCH /crm/v3/objects/contacts/{contactId}` mutation path, run summary aggregation, and Slack audit reporting.
- Full documentation in `README.md`, `DISCLAIMER.md`, `LICENSE`, `.env.example`, `.gitignore`, and `examples/sample-output.md`.