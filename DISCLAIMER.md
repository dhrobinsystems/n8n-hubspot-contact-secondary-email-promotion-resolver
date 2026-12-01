# Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-contact-secondary-email-promotion-resolver`) are for educational and architectural demonstration purposes.

## No Liability

The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows. This includes, without limitation, lost or corrupted CRM records, unintended primary email overwrites, broken external system integrations, lost business opportunities, or service interruptions.

## CRM Data, Lead Routing & Alerting Risks

CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.

Specific operational risks for secondary email promotion include:

- Promoting an unverified, shared, or outdated secondary email address to primary `email` on a contact record.
- Triggering downstream CRM workflows, marketing sequences, or billing syncs when a contact's primary email changes.
- Overwriting custom properties if property names or field types do not match your HubSpot schema.
- Running live mutations (`DRY_RUN=false`) without first validating in `SANDBOX_MODE=true` and `DRY_RUN=true`.

## User Responsibility

You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

## Provided As-Is

The workflow and supporting documentation are provided "as is", without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement.