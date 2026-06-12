# VEZPER

VEZPER is a founding-member landing page and funnel package for a monthly sealed ritual for couples: one physical mission, one quiet evening, and one private archive of what the couple chooses to preserve.

## Repository Map

```text
.
├── site/
│   ├── index.html              # Normal website version
│   └── assets/                 # Images used by site/index.html
├── clickfunnels/
│   ├── inline-custom-html.html  # Pasteable HTML with images embedded as base64 data URIs
│   └── customhtml-pml.xml      # ClickFunnels Custom HTML/PML package used by API publishing
├── docs/
│   ├── landing-page-strategy-and-copy.md
│   ├── example-mission-and-book.md
│   ├── growth-marketer-ux-arc.md
│   ├── original-task.md
│   ├── walkthrough.md
│   └── local-agents.md
└── operations/
    ├── README.md
    └── clickfunnels-correct-account-update.json
```

## What to Use

### For GitHub / a normal web host

Use `site/index.html` and keep the `site/assets/` folder beside it. The HTML references images like this:

```html
<img src="assets/vezper-kit-clean.jpg">
```

That means the browser looks for an `assets` folder next to `index.html` on the same web server. It does not pull from Nathan's local computer once uploaded.

### For ClickFunnels

ClickFunnels will not automatically know about local files like `assets/vezper-kit-clean.jpg`. Use one of these approaches:

1. Fastest: paste/use `clickfunnels/inline-custom-html.html`. Its images are embedded directly in the HTML as `data:image/...;base64,...`.
2. Production-clean: upload the images in `site/assets/` to ClickFunnels or another CDN, then replace every `assets/...` path in `site/index.html` with the public image URL.
3. API/PML route: use `clickfunnels/customhtml-pml.xml`, which is the package used for the current ClickFunnels API publish.

## Current Correct ClickFunnels Funnel

- Workspace/subdomain: `nathanmichelsteamwo215b3`
- Funnel: `Vesper Founding Members`
- Public path: `https://nathanmichelsteamwo215b3.myclickfunnels.com/reserve`

## Security / Exclusions

This repo intentionally excludes local credentials, token text files, backups, and large historical archive folders. The goal is to keep the public repo clean, navigable, and safe.

## Native ClickFunnels Split Test

A native ClickFunnels split-test funnel has been created in the correct workspace.

- Funnel name: `VEZPER Split Test`
- Funnel public id: `YrMeeK`
- Root split-test URL: `https://nathanmichelsteamwo215b3.myclickfunnels.com/vezper-split-test`
- Variant A: `VEZPER A — Dark Premium`
- Variant B: `VEZPER B — Slow Luxury`
- Traffic weighting: `50 / 50`

Variant source files live in `clickfunnels/split-test/`.

