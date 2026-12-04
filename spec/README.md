# yusuke.cloud

Yusuke Ohashi's personal site: a short introduction, writing, and selected work. Built with
Hugo and the PaperMod theme, in English, Japanese, German and Chinese.

## Principles

- One look across the site: PaperMod's type and colours, and its light/dark toggle. Pages use
  PaperMod's markup rather than CSS of their own.
- Quiet pages: content first, no decoration that doesn't carry information.

## Features

| Feature | State |
|---|---|
| Homepage (intro, links, recent writing) | built |
| [Portfolio](portfolio.md) | built |
| Posts | built (PaperMod) |

## Development

- Content (Markdown, front matter) is the `content/` submodule, `junkpiano/yusuke.cloud-content`.
- Build: `hugo --gc --minify` (Hugo 0.152.2 extended). No tests; a build that renders is the check.
- Changes: pull requests to `master`. Netlify builds deploy previews.
- Deploy: `.github/workflows/build.yml` (daily at 08:45 UTC, or run by hand) builds, commits
  `public/` as "[ci] compile", and pushes to Dokku.
