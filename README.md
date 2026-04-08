# PEPT.

Peptides, dialed in.

This repo holds the early brand site for PEPT. It's a single static HTML file — no build step, no framework, no dependencies. Open `index.html` in a browser and you're looking at the real thing.

## Working on it

Anything you can do in HTML and CSS, you can do here. Edit `index.html` directly, save, refresh the browser. That's the whole loop.

```
pept-site/
├── index.html         # the homepage
├── pept-wordmark.svg  # logo, hand to a designer for refinement
├── vercel.json        # deploy config
└── README.md          # this file
```

## Deploying

This repo is connected to Vercel. Every push to `main` auto-deploys to production. Every branch and PR gets its own preview URL automatically — share the preview link in Slack/iMessage for review before merging.

### Local preview

No server needed — just open `index.html`. Or if you want a proper localhost:

```bash
npx serve .
```

## Decisions we've already made

- **Four-SKU launch stack**: Recovery, Sleep, Gut, Skin (GHK-Cu). Fully DSHEA-compliant. No research-use injectables.
- **Visual direction**: "Lab Notebook, but Loud" — ink on paper, saturated hero color per SKU, JetBrains Mono for lab-grade texture.
- **Name**: PEPT. (trademark clearance still pending)
- **No Amazon** for the first batch.

Full brand doc lives in the parent folder.
