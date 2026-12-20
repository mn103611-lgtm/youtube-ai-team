# YouTube AI Team

A Bengali-first creator operations workspace for planning YouTube content and coordinating AI assistants.

## Current architecture

- Cloudflare Worker serves the website and JSON API.
- Cloudflare D1 stores assistant profiles, tasks, projects, meetings, integrations and OAuth sessions.
- Cloudflare Workers AI is bound as `AI`.
- Cloudflare D1 is bound as `DB`.
- Google OAuth is implemented in the app, but each user must complete the Google consent flow in the website. ChatGPT connector connections do not automatically authorize this separate website.
- The currently selected YouTube channel remains the verified `GOLPOGHURNI` channel until the owner signs in and verifies a different channel.

## Deploy configuration

The Worker configuration is in `wrangler.toml`. The `APP_ACCESS_TOKEN` value must remain a Cloudflare Worker secret and must never be committed to this repository.

Before deploying, verify that the Cloudflare account contains:
- D1 database binding `DB` pointing to `youtube-ai-team-data`.
- Workers AI binding `AI`.
- Secret `APP_ACCESS_TOKEN` (if workspace-token access is enabled).
- Google OAuth client configuration for the website origin.

Deployments should be made from a reviewed branch after a successful validation workflow. Do not deploy the recovery branch directly to production without a preview check.

## Validation

GitHub Actions runs a JavaScript module syntax check and verifies that the required HTML and API routes are present.

## Current known limitations

- The website and database API are online.
- Seven assistant roles are configured.
- Content Studio can generate a script; it does not currently render a finished MP4.
- Voice synthesis, final video export and direct YouTube publishing are not yet connected to the website.
- The website's Google/YouTube authorization is a separate user consent step.
- A ChatGPT plugin being connected in ChatGPT does not mean its credentials can be used by this website.

## Recovery history

The complete live Cloudflare Worker source was preserved at `recovery/worker-live-2026-12-20.js`. The `worker.js` file on this recovery branch is the working copy with the responsive creator-workspace visual refresh staged. Production has not been changed by these GitHub commits.
