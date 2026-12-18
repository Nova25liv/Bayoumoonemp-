# Bayou Moon Magical Emporium — website

Static home page for bayoumoonemp.com, approved by Sherri 2026-12-18.
Content source of truth: `~/workspace/bayou-moon/homepage-content.md`.
All public images carry the "Bayou Moon 🌙" watermark/signature.
`index.html` is self-contained (images embedded as data URIs, because the
GitHub connector push route is text-only); optimized image copies live in
`assets/`. To edit: change the builder inputs, rebuild `index.html`, push
`index.html` + `CNAME` + this README to the GitHub Pages repo.

## Hosting (free)
- GitHub Pages, repo `Nova25liv/Nova25liv.github.io` (public), branch `main`, root.
- Custom domain: `bayoumoonemp.com` via the `CNAME` file in the repo root.
- GitHub Pages is free and includes HTTPS once the domain's DNS points at it.

## DNS records needed at Spaceship (domain bayoumoonemp.com)
Set these in Spaceship DNS for bayoumoonemp.com (username Bayoumoonemp):
- A     @    185.199.108.153
- A     @    185.199.109.153
- A     @    185.199.110.153
- A     @    185.199.111.153
- CNAME www  Nova25liv.github.io
Remove/replace any conflicting existing A/CNAME records for @ and www.
After DNS propagates, in GitHub repo Settings > Pages: confirm custom
domain bayoumoonemp.com and enable "Enforce HTTPS" once the certificate
is issued. No cost at any step; stop if any charge appears.

## Buy links on the page
Mug, hoodie, tote, blanket, three canvases, Grimoire, SuperNova Growth
Toolkit (Payhip), posters via store home, Book One via Amazon. Merch:
free US shipping. No Christmas-delivery promises.
