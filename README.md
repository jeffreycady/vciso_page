# vciso_page

Static site for security.jcady.org, published by Cloudflare (Worker `security-jcady-org`, static files only) from `main`.

A push to `main` runs `node build-site.mjs`, which copies the public files to `dist/` and writes the security headers, then `npx wrangler deploy`. A new outside script, form, frame or image source must first be allowed in `build-site.mjs`. GitHub Pages still builds from `main` as the way back: in Cloudflare's DNS settings for `jcady.org`, set the `security` record to "DNS only".

New clients are on pause since December 25, 2026. To take them again, revert the commits "Say the vCISO and consulting work is on pause", "Take out the free call offers" and "Use Jeff's shorter notice".

- `REVIEW-CHECKLIST.md`: what to check before a change is merged (every pull request starts with its short version).
- `docs/ARCHITECTURE.md`: diagrams of the pages and where each form sends data.
- `THEME.md`: the shared design system.
- `SECURITY.md`: reporting a vulnerability.
