# Dadsmail GitHub Pages Site

This is the static GitHub Pages version of `dadsmail.com`.

## Christmas edition

The page uses an evergreen-and-cream Christmas postal design, 16 rotating holiday
Dadsmail letters, and optional CSS snowfall. Snow is disabled for visitors who
prefer reduced motion. The first letter remains readable without JavaScript.
There are no external fonts, scripts, images, analytics, or package dependencies.

To preview locally: `python -m http.server 8769 --bind 127.0.0.1` from this folder,
then open `http://127.0.0.1:8769`.

## Files

- `index.html`: the site
- `CNAME`: custom domain for GitHub Pages
- `DEPLOY.md`: the DNS and Pages setup steps

## Publish

Enable GitHub Pages for this repo and point the custom domain at `dadsmail.com`.

See [DEPLOY.md](DEPLOY.md) for the Cloudflare DNS records and the publish checklist.
