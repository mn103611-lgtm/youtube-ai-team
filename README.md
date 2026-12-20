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
- SEO basics: title, description, canonical URL, JSON-LD, robots.txt, sitemap.xml, and Open Graph preview image.

## Architecture

- **Cloudflare Workers** — production website and API routes.
- **Cloudflare D1** — assistant profiles, tasks, meetings, projects, OAuth sessions, channel settings, activity log, and Worker source backups.
- **Cloudflare Workers AI** — configured text-generation runtime.
- **GitHub** — source of truth for the deployed Worker code.

Production source is `worker.js`. Before future changes, back up the live Worker source and preserve its `ai`, `d1`, and secret bindings.

## Still pending — do not mark as complete

- Studio-quality Bangla MP3 narration provider integration.
- External scene generation and a real timeline renderer for MP4 export.
- Direct YouTube upload and scheduled publishing.
- Google OAuth upload scope / server-side publishing authorization.
- Confirming and selecting the intended replacement YouTube channel. The current database selection remains GOLPOGHURNI.
- RealtimeKit server credential for actual live multi-party video/audio meetings.
- YouTube Analytics feed.

The browser-native voice preview is not an MP3 generator. The current script workflow does not render an MP4. ChatGPT connector connections (Canva, Descript, Metricool, TubeAlfred, Windsor.ai, vidIQ) are separate from OAuth connections inside this website.

## Safety and deployment

- Do not request passwords, OTPs, access tokens, or API keys in chat.
- Keep provider credentials in server-side Worker secrets.
- Do not trigger publishing or external account changes without explicit approval.
- Do not deploy a new Worker version until the preview and browser checks pass.
- Never claim a provider integration is active until an end-to-end test succeeds.
