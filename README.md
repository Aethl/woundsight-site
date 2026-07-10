# woundsight.ai — marketing site

Static site for WoundSight, deployed to GitHub Pages on every push to `main`.
Brand identity is defined in [docs/brand.md](docs/brand.md) and shared with
the product app (`Aethl/woundsight-app`).

No build step — plain HTML/CSS, one page. Open `index.html` locally to
preview.

## Custom domain (when ready)

At the registrar for `woundsight.ai`: apex `A` records to GitHub Pages
(185.199.108.153 / .109. / .110. / .111.), `www` CNAME to `aethl.github.io`,
then set the custom domain in repo Settings → Pages (adds the CNAME file) and
enable Enforce HTTPS once the cert issues.

© 2026 Aethl. Site content is public; all rights reserved.
