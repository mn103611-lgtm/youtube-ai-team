# YouTube AI Team

A Bengali-first creator workspace for planning and managing YouTube content.

**Live website:** https://youtube-ai-team-api.mn103611.workers.dev/

## Current architecture

- **Cloudflare Workers** — website delivery and API routes.
- **Cloudflare D1** — assistant profiles, tasks, meetings, projects, OAuth sessions, channel settings and activity records.
- **Cloudflare Workers AI** — configured AI runtime for supported assistant and content-generation requests.
- **GitHub Actions** — Worker syntax and required-feature validation.

The production Worker source is maintained in `worker.js`. Before source changes, create a D1 source backup and preserve existing bindings.

## Workspace sections

1. Overview / Creator Control Room
2. AI Team
3. AI Meeting Room
4. Content Studio
5. Video Projects
6. SEO Workspace
7. Settings & Connections

## Verified capabilities

- Responsive creator dashboard with the Graphite / Cyan brand theme and Violet / Orange accents.
- Creator quick-start passes a topic from Overview into Content Studio.
- Seven assistant role profiles are configured.
- Existing navigation sections and quick-start handoff have been checked in the browser.
- Content Studio has a Workers AI script-generation route.
- Project, planning, meeting, task and SEO-draft API routes are present.
- SEO basics are live: page title, meta description, canonical URL, one H1, Organization / WebSite / SoftwareApplication JSON-LD, `robots.txt`, `sitemap.xml`, and an Open Graph SVG image.
- The public page passed the AI SEO Crew page check (14/14 checks) on 20 December 2026.

## Not yet complete

- Final MP4 rendering and export pipeline.
- Integrated natural-sounding narrator voice generation.
- Direct YouTube upload / scheduled publishing.
- Verified Google / YouTube OAuth connection for the intended primary channel.
- Confirming and selecting the user's intended replacement channel (the current database selection remains GOLPOGHURNI).

Do not describe these as completed until the relevant provider integration is connected and an end-to-end test succeeds.

## Deployment safety

- Keep the production D1 database and Worker bindings intact.
- Back up the deployed Worker source before any production code update.
- Test new versions before deploying them to 100% traffic.
- Never commit credentials, OAuth access tokens, workspace secrets or API keys.
