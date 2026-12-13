# D1 Mobile Dashboard

Mobile-first, read-only Administrator interface for the Community Directory submissions stored in Cloudflare D1.

## Current implementation

- Static single-file frontend suitable for a Render Static Site.
- Uses the Community Directory Worker’s protected Administrator API.
- Administrator password is submitted to the Worker over HTTPS and is not saved by the page.
- A short-lived session token is held in page memory only; it is not stored in localStorage.
- Submissions are rendered as text, with expandable profile details.
- No edit, approve, reject, or delete controls exist.
- No cached submissions are shown after a failed refresh; live-data status is explicit.
- On startup, removes legacy `d1_dash_url`, `d1_dash_token`, and `d1_dash_cache` entries from browser local storage.

## Render static-site settings

- Build command: leave empty.
- Publish directory: `.`.
- No build step is required.

## Required matching Worker configuration

The frontend currently targets:

`https://community-directory-marketing-services.walkerp-hbp.workers.dev`

The Worker branch `phase1/read-only-admin-api` must be deployed separately before login can work. Configure the Worker with:

- Secret `ADMIN_PASSWORD`: unique strong password, minimum 16 characters.
- Secret `SESSION_SECRET`: cryptographically random secret, minimum 32 characters.
- Variable `DASHBOARD_ORIGIN`: exact HTTPS origin of this published Render site.

Do not enter a Cloudflare API token, D1 credential, or reusable bearer token in the dashboard. Do not place secrets in this repository or in frontend source. The dashboard origin must match exactly, including the Render hostname.

## Phase 1 limitations

- Read-only viewing of the latest 100 submissions only.
- No pagination beyond the latest 100 in this version.
- No editing, approval, rejection, deletion, user management, or backup controls.
- Session expires after 15 minutes; refresh the page and sign in again after expiry.

## Deployment and verification

This repository branch is prepared for review. No Render service has been created or deployed by this change. The matching Worker change is also on a separate branch and has not been deployed. Do not treat a successful static-site deployment alone as proof that secure API access works. End-to-end verification requires the separately authorized Worker deployment and configuration.
