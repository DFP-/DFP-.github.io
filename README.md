# dfp.club

Source for <https://dfp.club>. A static [Jekyll](https://jekyllrb.com/) site built
by GitHub Pages from `master` — push, and it rebuilds.

Posts are markdown in `_posts/`:

```
_posts/2026-11-30-some-title.md
```

```yaml
---
title: Some title
summary: One line, shown on the index.
# image: /assets/some-image.png   # optional, becomes the card thumbnail
---
```

Everything else is in `_includes/`, `_layouts/` and `assets/style.css`, all
hand-written — no theme, no build step, no JavaScript, no third-party requests.

The archive and the RSS feed are generated at build time. Adding `.nojekyll` would
disable the build; please don't.
