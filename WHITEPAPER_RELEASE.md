# Mira white-paper publication

Published November 28, 2026 (Eastern); November 29 UTC.

Homepage section: https://foundry896.com/#ai-insurance
PDF: https://foundry896.com/resources/foundry896-ai-powered-insurance-mira.pdf

The five-page Foundry 896 paper is marketed to insurance companies as software thought leadership and a partnership introduction. PDF SHA-256: `4cc28d2726c5c511a01df2c9487f59a674b5c0d85ff9bfb4aa830f645dae922a`.

Source change: `32ed2e4`, PR https://github.com/mmegid/foundry896_website/pull/1. The production current symlink already pointed at `releases/analytics-20261025-234515`, whereas source control points at `releases/20260921-1342`. Deployment applied only the new homepage section and PDF to the existing live release. The production analytics script and all pre-existing content were preserved, not replaced with the older source snapshot. The original remote index was byte-compared before the atomic replacement.

Validation: local desktop 1440px and mobile 390px browser checks passed for link visibility/target, no horizontal overflow, PDF HTTP 200, application/pdf MIME, and PDF signature. Public HTTP 200 and SHA-256 equality confirmed. Nginx configuration passed. This static HTML/PDF update has no application build step, database migration, or backend change.

Rollback: restore `/opt/foundry896-whitepaper-backup-20261129/index.html` to the active release's `index.html`; remove the newly added PDF only if withdrawing the document is intended. Previous index and active release path are retained in that backup directory. Rollback prepared but not exercised.

Owner: Foundry 896 marketing owner for content; site release owner monitors HTTP 404/500 responses and the resource link. No DNS, email, or unrelated application configuration changed.

## Co-branding update (QC-MARKETING-004)

Source `9585e48` updates the paper with both the Foundry 896 badge and Shieldix
emblem, using navy/gold/ivory. All five rendered PDF pages were inspected. The
closing panel is informational, without a partnership invitation. Revised PDF
SHA-256: `04556fa12628c799ef5e0b333b2d0eb4c10f98f39eab8f97d18302d30f711a68`.
The homepage white-paper section now displays the co-branded 1200x630 thumbnail.
Mobile 390px and desktop 1440px image loading/overflow checks passed. Public PDF
bytes match the revised artifact; Nginx configuration passed. Previous homepage
and PDF are retained at `/opt/foundry896-cobrand-backup-20261129` on the VPS.
Existing production analytics and unrelated content remain unchanged.

PDF-only follow-up (QC-MARKETING-005): removed the background rectangle behind
the Foundry logo; cover uses a light transparent mark and interior pages use a
dark transparent mark. Five pages rendered/checked; all text remains identical.
PDF SHA-256: af20cc373eafe5f8fb4d6109bf5b53eeeb1038b62759abf89cdab73ed12c2487.
Public download matches. Previous copy:
`/opt/foundry896-pdf-logo-backup-20261129`. Source d132372; no HTML or runtime change.

Thumbnail follow-up (QC-MARKETING-006, November 29): removed the ivory rectangle
behind the Foundry badge, using the transparent light mark on navy. Homepage
now references social-v3.png; v2 is also corrected for existing direct links.
The corrected pixel regression changes the logo surround from ivory (246,239,223)
to navy (7,28,46). Dimensions remain 1200x630. Public asset bytes match the source;
mobile browser image loading and overflow checks pass. Prior index/v2 image:
`/opt/foundry896-thumbnail-backup-20261129`. Source b5897fe. PDF unchanged.
