# Portfolio

## Purpose

One page that shows what Yusuke builds, for someone deciding whether to get in touch.

## Behaviour

- `/portfolio/` in each language. Text comes from the page's front matter
  (`content/<lang>/portfolio/index.md`): title, description, projects, skills, recent posts,
  footer.
- Rendered with PaperMod's own post markup (`post-single`, `post-header`, `post-content`), so it
  looks like any post on the site: title and description, then headings, paragraphs and lists.
- Each project is an `h3` with its one-line description, summary, tech list and links.

## Acceptance

- PORTFOLIO-1: The page has no CSS of its own and loads no web fonts; PaperMod styles it like a
  post, in light and dark.
- PORTFOLIO-2: Every front matter field the page showed before still appears, except `kicker` and the profile (PORTFOLIO-3).
- PORTFOLIO-3: The page does not repeat the home page's profile: no tagline, profile links or
  highlights; it opens with its title and description, then the projects.

## Not doing

- A stylesheet for this page: it would make it look unlike the rest of the site.
- `kicker` (the name above the title): the site header already shows it.
- The profile (`heroTitle`, `tagline`, `links`, `highlights`): the home page already shows who
  Yusuke is and links to GitHub, LinkedIn and email.
