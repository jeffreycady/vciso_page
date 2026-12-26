# vciso_page

The public site of Jeff Cady Security, live at [security.jcady.org](https://security.jcady.org): services for businesses, help for older adults after a hack or scam, cyber insurance readiness, and five free tools.

It is plain HTML with no server code, published by Cloudflare (Worker `security-jcady-org`, static files only) from `main`.

| Path | What it is |
|---|---|
| `index.html` | Home page |
| `insurance.html` | Cyber insurance readiness |
| `er.html` | Help for older adults, with the call-back form |
| `tools.html` | The list of free tools |
| `rc.html`, `insurance-check.html`, `incident-timeline.html`, `office-checkup.html`, `office-drill.html` | One page per tool. Each only shows a frame; the tools themselves live in the toolkit |
| `build-site.mjs`, `wrangler.jsonc` | The build and the Cloudflare settings |
| `theme.css`, `theme.js` | Copies that no page here uses. The pages load both from `www.jcady.org` |

## How a change goes live

Work on a branch and open a pull request. Merging it to `main` publishes the site. To look at it first, run `node build-site.mjs`; it needs nothing installed and says if a link points nowhere.

A push to `main` runs `node build-site.mjs`, which copies the public files to `dist/` and writes the security headers, then `npx wrangler deploy`. A new outside script, form, frame or image source must first be allowed in `build-site.mjs`. GitHub Pages still builds from `main` as the way back: in Cloudflare's DNS settings for `jcady.org`, set the `security` record to "DNS only".

## Undo a change

Open the merged pull request on GitHub, choose Revert, and merge that. Cloudflare then publishes the earlier files. Faster, if the site is broken: the Worker's Deployments in Cloudflare, then Rollback, and revert afterwards.

## Taking new clients again

New clients are on pause since December 25, 2026. To take them again, revert the commits "Say the vCISO and consulting work is on pause", "Take out the free call offers" and "Use Jeff's shorter notice".

## Other documents

- `REVIEW-CHECKLIST.md`: what to check before a change is merged (every pull request starts with its short version).
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md): how it all fits, with drawings of the pages and where each form sends data. It is generated in the `familysecurityplaybook` repository, so edit it there.
- `THEME.md`: the shared design system.
- `SECURITY.md`: reporting a vulnerability.
