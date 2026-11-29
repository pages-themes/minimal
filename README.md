# kevinramlal.github.io

Personal site, built with Jekyll and served by GitHub Pages from `master`. Live at <https://kevinramlal.github.io>.

## Layout

| Path | What it is |
|---|---|
| `_config.yml` | Site settings, sidebar links (`nav`) and per-section defaults (archive banner, roadmap/Q-Book headers) |
| `_layouts/default.html` | The one page layout. The sidebar logo, tagline and links come from `page.header_logo`, `page.header_tagline` and `page.nav`, falling back to the site values |
| `_layouts/post.html` | Blog posts (anything in `_posts/`) |
| `_includes/mathjax.html` | MathJax 3, loaded only on pages with `mathjax: true` |
| `_sass/`, `assets/` | Styles (based on the GitHub "minimal" theme, vendored), fonts, images |
| `archive/` | The 2020 Market Making Roadmap articles and Q-Book. Old URLs redirect here |

## Writing a post

Add `_posts/YYYY-MM-DD-slug.md`:

```yaml
---
title: Post title
description: One-line summary (used for SEO and link previews)
mathjax: true   # only if the post has maths
---
```

Maths: write `$$...$$` for both inline and display maths (display maths sits on its own lines with a blank line before it). A single `$` is always a literal dollar sign.

## Local preview

No Ruby needed, just Docker:

```sh
docker run --rm -it -p 4000:4000 -v "$PWD":/site -w /site ruby:3.3 \
  sh -c "bundle install && bundle exec jekyll serve --host 0.0.0.0"
```

Then open <http://localhost:4000>.
