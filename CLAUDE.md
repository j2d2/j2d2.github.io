# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

J.D. Gibbs's personal site and CV, served at https://j2d2.github.io. It is a Jekyll site customized from the Academic Pages template, itself a fork of Minimal Mistakes.

## Commands

```bash
bundle install                              # Ruby deps (needs ruby-dev, bundler, nodejs)
npm start                                   # bundle exec jekyll serve -l -H localhost, live reload on :4000
JEKYLL_ENV=production bundle exec jekyll build   # what CI runs, plus --baseurl; output in _site/
npm install && npm run build:js             # rebuild assets/js/main.min.js
npm run watch:js                            # same, on change
```

There are no tests or linters; a clean build and a look at the page are the check. Restart the server after editing `_config.yml`, which is not hot-reloaded.

Pushing to `main` deploys to production through `.github/workflows/jekyll.yml` (Ruby 3.4). The `github-pages` environment on GitHub also has a branch allowlist, so a renamed deploy branch must be added there.

## Versions

Jekyll 4.4 with Dart Sass 1.x, without the `github-pages` gem, since Actions does the build. The theme's vendored Sass (`susy`, `breakpoint`, Font Awesome) uses `@import` and `/` division, which build with deprecation warnings and will break on Dart Sass 2 or 3. `bigdecimal` is listed in the Gemfile because `liquid` needs it on Ruby 3.4.

## Content model

- **Pages** live in `_pages/` and set their own `permalink`. The home page is `_pages/about.md`. Top navigation is `_data/navigation.yml`.
- **Collections** (`_experience`, `_portfolio`, `_talks`, `_teaching`) are declared in `_config.yml`, where `defaults` also assigns layouts per type. Talks and teaching hold a few real notes but are unpublished: `output: false`, no listing page, and hidden on the CV by `show_*` flags in `_pages/cv.md`.
- **Posts** dated in the future are not built (`future: false`).

### CV

`_pages/cv.md` loops over `site.experience` in reverse and renders each entry through `_includes/cv-experience.html` (styles in `_sass/_experience.scss`).

- Order comes from `sort_by: end_date` in `_config.yml`, newest first. Give current jobs slightly different future dates to fix their order. The filename prefix is the start year; it sets the URL, not the order, so add `redirect_from` when renaming.
- A current job needs an `end_date` in the future (e.g. `2039-01-01`), which renders as "Current". The comparison happens at build time.
- Front matter used: `title`, `company`, `location`, `start_date`, `end_date`. The skills line shown on the page is written in the body; `tags` don't produce it.

The same résumé content is maintained by hand in several places: `_experience/*.md`, `_pages/cv.md`, `_pages/about.md` (the summary), and `files/jdgibbs-resume.txt`. The `.txt` is public, so keep street address, phone and personal email out of it. A change to one usually needs the others.

### Portfolio

`_pages/portfolio.html` lists items by front matter `date`, newest first. The listing thumbnail is an `<img>` tag embedded in the `excerpt` string, not `header.teaser`. Images go in `images/portfolio/`.

## Theme

- Layouts chain `single`/`archive`/`talk` → `default` → `compress`. `compress` minifies the HTML except in development, so markup can differ slightly in production.
- Templates include `_includes/base_path` first, then prefix internal URLs with `base_path`.
- `assets/css/main.scss` imports the `_sass/` partials and holds a few site-specific rules at the end; Jekyll compiles it.
- Pages load only the committed `assets/js/main.min.js`. After editing `assets/js/_main.js` or a plugin, run `npm run build:js`, since CI doesn't. `assets/js/collapse.js` is not in the bundle.
- Link previews come from `_includes/seo.html`: set `description` and optionally `og_image` (a JPG or PNG in `images/`) in front matter. The site default is `images/social-card.jpg`.

## Gotchas

- Files without front matter, including Markdown, are copied to the public site as they are. Add non-site files to `exclude` in `_config.yml`.
