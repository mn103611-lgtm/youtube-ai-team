# YouTube AI Team

A Bengali-first creator workspace for planning and preparing YouTube Shorts and long-form videos.

**Production website:** https://youtube-ai-team-api.mn103611.workers.dev/

## Current workspace

1. Overview / Creator Control Room
2. AI Team — seven configured assistant roles
3. AI Meeting Room
4. Content Studio
5. Video Projects
6. SEO Workspace
7. Settings & Connections

## Verified production features

- Responsive creator-studio design with a graphite base, cyan accent, violet/amber highlights, and eight selectable themes.
- Creator-first dashboard with Quick Comedy, Story Time, and Fun Explainer templates.
- Template cards prefill the topic, format, and style in Content Studio.
- All seven navigation tabs have been checked in the production browser.
- Seven AI assistant profiles load from Cloudflare D1.
- Workers AI script-generation and SEO-draft routes are present and require workspace authentication.
- Generated scripts are saved as Video Projects.
- Script workbench includes Copy, Download TXT, Download SRT, and a browser-native Bangla voice preview.
- Project cards include Open script and Download TXT actions.
- SEO basics: title, description, canonical URL, JSON-LD, robots.txt, sitemap.xml, and Open Graph preview image. The live SEO audit passed 14/14 checks.
- Google sign-in and YouTube channel-selection code is present, but the live Google consent popup currently fails with `Error 401: invalid_client` / `no registered origin`. The backend channel-discovery POST route is deployed and smoke-tested; a real Google token is still needed for the end-to-end test.

## Current authentication and email status — 2026-12-28

- Production origin: `https://youtube-ai-team-api.mn103611.workers.dev`.
- Google OAuth client ID is present in the app, but Google currently rejects the popup with `invalid_client: no registered origin`.
- Add the production origin above to the OAuth 2.0 Client's **Authorized JavaScript origins** in Google Cloud Console. Do not add a redirect URI for the GIS popup/token flow unless the client configuration specifically requires it. After saving, retry the Google connect button and complete an end-to-end test with the account owner.
- The backend `POST /api/auth/channels` route was added to the POST allowlist in Worker Version 40. Smoke test: empty POST returns 400 `Google access token required` (expected, proves the route is reachable); GET returns 405 (expected). `/api/health` returns 200; `/api/auth/session` returns 401 until a real Google login is completed.
- Email/password login, password reset, verification email, and outbound email are **not implemented**. No email-sending provider, sending domain, or verified sender is configured. Do not collect passwords or invent a local-only email login. Choose a domain and mail provider before implementing this.
- The separate Cloudflare Pages project is not the documented production entry point; keep the Worker URL canonical until a Pages-to-GitHub deployment is intentionally configured and verified.

## Architecture

- **Cloudflare Workers** — production website and API routes.
- **Cloudflare D1** — assistant profiles, tasks, meetings, projects, OAuth sessions, channel settings, activity log, and Worker source backups.
- **Cloudflare Workers AI** — configured text-generation runtime.
- **GitHub** — source of truth for the deployed Worker code.

Production source is `worker.js`. Before future changes, back up the live Worker source and preserve its `ai`, `d1`, and secret bindings.

## Still pending — do not mark as complete

- Studio-quality Bangla MP3 narration provider integration.
- External scene generation and a real timeline renderer for MP4 export.
- Direct YouTube upload and scheduled publishing; the current Google sign-in uses YouTube read access, not upload scope.
- User authorization and selection of the intended MD10 channel. Until that happens, the current selected channel remains GOLPOGHURNI.
- RealtimeKit server credential for actual live multi-party video/audio meetings.
- YouTube Analytics feed.

The browser-native voice preview is not an MP3 generator. The current script workflow does not render an MP4. ChatGPT connector connections (Canva, Descript, Metricool, TubeAlfred, Windsor.ai, vidIQ) are separate from OAuth connections inside this website.

## Safety and deployment

- Do not request passwords, OTPs, access tokens, or API keys in chat.
- Keep provider credentials in server-side Worker secrets.
- Do not trigger publishing or external account changes without explicit approval.
- Do not deploy a new Worker version until the preview and browser checks pass.
- Never claim a provider integration is active until an end-to-end test succeeds.

## Public website and visitor onboarding — 2026-12-28

- Added a visitor-first public marketing page at the production root. Visitors can explore features, the seven assistant roles, sample workflow illustrations, the four-step onboarding process, and FAQs before creating an account.
- Added four clearly labelled demo illustrations (script/storyboard, thumbnail concept, scene timeline, SEO dashboard). These are illustrative examples, not real channel performance or published-video claims.
- Added public three-dot navigation and a separate authenticated-workspace three-dot menu. Workspace menu routes to Overview, AI Team, Meeting Room, Content Studio, Projects, SEO and Settings, plus public site and sign-out.
- The authenticated workspace is hidden until an existing Google OAuth session is verified. The public sign-in CTA invokes the existing Google consent/channel-selection flow; it does not create a local password or bypass Google approval.
- Expanded selectable workspace themes from 8 to 11 (including Sunset Coral, Mint Fresh and Cobalt Blue); Clean Light is the default.
- Corrected malformed Google settings card markup.
- Current limitation: Google OAuth still needs the production origin added to the existing OAuth client's Authorized JavaScript origins. Until the owner completes that one-time setup, sign-up/sign-in cannot be confirmed end-to-end.
- Public website/API was live-checked after deployment: homepage HTTP 200; /api/health HTTP 200 with D1 connected and 7 assistants; /api/assistants HTTP 200 with 7 roles; /api/integrations HTTP 200 with 8 provider-status rows. Mobile HTML/sections were checked at a mobile viewport; full interactive mobile-browser QA could not run because the Browser Use service had insufficient credits.
- Workspace features still pending: direct YouTube upload/scheduling and Analytics, MP4 rendering/voice provider, RealtimeKit server credential and email sender.
