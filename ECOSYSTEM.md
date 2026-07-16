# Ecosystem Position: regimazone-org-mirror

> This repository is part of the [SkinTwin-AI ecosystem](https://github.com/jax-a11y/skintwin-ecosystem-design).
> Its machine-readable manifest lives at [`.skintwin/manifest.json`](./.skintwin/manifest.json); the ecosystem-wide
> source of truth is the registry at `registry/ecosystem.json` in the hub repo.

**Layer:** marketing · **Role:** brand-archive

This repository is a static SingleFile mirror of the RegimA Zone WordPress marketing site
(regimazone.org): roughly 35 self-contained HTML snapshots covering the product portfolio, blog,
testimonials, FAQs, and contact pages, plus link-coverage reports (`link-report.html` /
`link-report.json`) and a sitemap. It sits in the ecosystem's marketing layer as a brand archive,
served via GitHub Pages — it hosts no runtime services and takes no part in the API or event flows
of the wider platform.

## Provides

Nothing — a static brand archive; it exposes no APIs, datasets, or specs to other ecosystem services.

## Consumes

Nothing — the mirror is a self-contained snapshot and makes no calls to other ecosystem services.

## CI

CI is a single GitHub Pages deployment workflow, `jekyll-gh-pages.yml`, which builds the static
site and publishes it on pushes to `main`. It does not use the ecosystem's reusable workflows; see
`ci/README.md` in the [hub repo](https://github.com/jax-a11y/skintwin-ecosystem-design) for the
shared `workflow_call` templates available to repos that need them.
