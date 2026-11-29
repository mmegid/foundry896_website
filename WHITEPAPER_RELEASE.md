# Mira white-paper publication

Published November 28, 2026 (Eastern); November 29 UTC.

Homepage section: https://foundry896.com/#ai-insurance
PDF: https://foundry896.com/resources/foundry896-ai-powered-insurance-mira.pdf

The five-page Foundry 896 paper is marketed to insurance companies as software thought leadership and a partnership introduction. PDF SHA-256: `4cc28d2726c5c511a01df2c9487f59a674b5c0d85ff9bfb4aa830f645dae922a`.

Source change: `32ed2e4`, PR https://github.com/mmegid/foundry896_website/pull/1. The production current symlink already pointed at `releases/analytics-20261025-234515`, whereas source control points at `releases/20260921-1342`. Deployment applied only the new homepage section and PDF to the existing live release. The production analytics script and all pre-existing content were preserved, not replaced with the older source snapshot. The original remote index was byte-compared before the atomic replacement.

Validation: local desktop 1440px and mobile 390px browser checks passed for link visibility/target, no horizontal overflow, PDF HTTP 200, application/pdf MIME, and PDF signature. Public HTTP 200 and SHA-256 equality confirmed. Nginx configuration passed. This static HTML/PDF update has no application build step, database migration, or backend change.

Rollback: restore `/opt/foundry896-whitepaper-backup-20261129/index.html` to the active release's `index.html`; remove the newly added PDF only if withdrawing the document is intended. Previous index and active release path are retained in that backup directory. Rollback prepared but not exercised.

Owner: Foundry 896 marketing owner for content; site release owner monitors HTTP 404/500 responses and the resource link. No DNS, email, or unrelated application configuration changed.
