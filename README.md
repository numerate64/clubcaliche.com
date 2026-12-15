# Club Caliche

A personal blog for Carlos Moreira, built with [Astro](https://astro.build) and adapted from [Cassidy Williams' open-source blog template](https://github.com/cassidoo/blahg) (MIT). The editorial styling and site identity here are original.

## Write a post

Add a Markdown file to `posts/` with this frontmatter:

```yaml
---
title: "A post title"
slug: a-post-title
description: A short summary for lists and search.
added: 2026-12-15
tags:
  - notes
---
```

Run `npm install` once, then `npm run dev` to preview at `http://localhost:4321`. `npm run build` creates the static site in `dist/`.

This site is a static GitHub Pages site at [numerate64.github.io/clubcaliche.com](https://numerate64.github.io/clubcaliche.com/). Posts are committed as Markdown; there is no hosted editor or visitor-submission service. The included GitHub Actions workflow builds and deploys on pushes to `main`.

For the later custom-domain migration, set Astro's `site` to `https://clubcaliche.com`, change `base` to `/`, then configure the GitHub Pages custom domain and DNS after the old site is ready to move.

## Attribution

Adapted from [cassidoo/blahg](https://github.com/cassidoo/blahg), © Cassidy Williams, licensed under the [MIT License](LICENSE). Astro renders the Markdown posts; TinaCMS has been removed so this project builds without external credentials.
