# AURA | ITM University Raipur

**Public demo for testing and review.** This repository hosts a preview of the main Advanced University Research Alliance (AURA) website. Features and content may change before release.

**[Open the live demo](https://aura-itm-raipur.github.io/aura-demo/)** · [AURA on GitHub](https://github.com/aura-itm-raipur)

## What to test

- Check navigation and page layout on desktop and mobile.
- Try the interactive graphics and pause controls.
- Use sample details to test the collaboration form. It opens a draft in your email app. Close the draft without sending it during testing.

## How updates reach the demo

The React and TypeScript source lives in the private `Aura-Website` repository. This repository contains the compiled website in [`site/`](site/) and the [GitHub Pages workflow](.github/workflows/pages.yml).

Changes to the private repository run automated checks but do **not** update this demo automatically. A maintainer publishes a tested build to `site/` on this repository’s `main` branch. GitHub Actions then deploys it to GitHub Pages.

Make website changes in the source repository. The next build can overwrite direct edits to `site/`.
