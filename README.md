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
- Google sign-in now discovers the channels owned by the signed-in Google account and lets the user explicitly select the working channel. The selected channel is verified against YouTube before D1 is updated.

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
