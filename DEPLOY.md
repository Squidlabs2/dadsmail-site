# Dadsmail Deploy Notes

Use this to put `dadsmail.com` on GitHub Pages.

## 1. Push this repo to GitHub

Create a GitHub repo for this site and push `main`.

## 2. Turn on GitHub Pages

In the repo settings:

- go to **Pages**
- set the publishing source to the `main` branch
- set the custom domain to `dadsmail.com`
- save the change

## 3. Update Cloudflare DNS

Replace the current Traefik DNS target for `dadsmail.com`.

Use these records:

- `A` record for `@`
  - `185.199.108.153`
  - `185.199.109.153`
  - `185.199.110.153`
  - `185.199.111.153`
- optional `AAAA` record for `@`
  - `2606:50c0:8000::153`
  - `2606:50c0:8001::153`
  - `2606:50c0:8002::153`
  - `2606:50c0:8003::153`
- `CNAME` record for `www`
  - point it to `<your-github-username>.github.io`

Do not use a wildcard record.

## 4. Turn off the old Traefik route

Remove or disable the old `dadsmail.com` and `www.dadsmail.com` labels from the live Traefik stack once DNS is switched.

## 5. Verify

Check these URLs in a browser:

- `https://dadsmail.com`
- `https://www.dadsmail.com`

GitHub Pages should serve the site, and Cloudflare should no longer send the hostname to Traefik.

