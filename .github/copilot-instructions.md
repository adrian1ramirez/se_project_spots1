<!-- Copilot / AI agent instructions for the Spots static site -->

Purpose
-------
Provide immediate, actionable guidance so an AI agent can be productive editing this static HTML/CSS site.

Big picture
-----------
- This is a small, static, frontend-only site (no JS app, no bundler). The main entry is [index.html](index.html).
- Styles are componentized into the `blocks/` folder and a top-level page stylesheet at [pages/index.css](pages/index.css).
- Images and assets live in `images/` and `vendor/` (fonts under `vendor/fonts/`).
- Content is authored directly in HTML; layout uses a BEM-like CSS naming convention (examples: `profile__avatar`, `cards__list`, `card__title`).

Developer workflows
-------------------
- Local dev: open `index.html` in a browser — there is no build step.
- Deploy: project is intended for GitHub Pages (push to the repo and enable Pages). No CI currently present.
- Editing assets: add new images to `images/` and reference them from `index.html` or partials in `pages/`.

Conventions & patterns (concrete examples)
-----------------------------------------
- CSS: component files in `blocks/` map to UI pieces. E.g., header styles are in [blocks/header.css](blocks/header.css), card styles in [blocks/cards.css](blocks/cards.css).
- HTML structure: `main.content` contains `section.profile` and `section.cards`. Cards are an unordered list: `ul.cards__list > li.card` (see [index.html](index.html)).
- Adding a new card: 1) place image in `images/`, 2) add a new `li.card` inside `ul.cards__list` with an `img.card__image` and `div.card__content`.
- Icons are simple SVG/PNG files in `images/` and referenced directly.

Integration points & external deps
----------------------------------
- Fonts are provided locally (`vendor/fonts/` and `vendor/fonts.css`) — do not fetch external fonts by default.
- There are no backend APIs or client-side network calls; any integration would be explicit and added to the HTML/JS.

What to avoid / project-specific gotchas
----------------------------------------
- Don't assume a JS framework or build system — changes should be safe to preview by opening `index.html`.
- Keep image filenames and paths exact (windows path handling in tooling may differ); use forward slashes in HTML.
- CSS ordering matters: `pages/index.css` is the top-level stylesheet — component files in `blocks/` are imported/organized to match that cascade.

Suggested PR checklist for simple changes
---------------------------------------
- Preview locally by opening `index.html` in a browser and testing responsive behavior.
- Add/update images in `images/` and include descriptive `alt` attributes.
- Update `vendor/fonts.css` only when adding/removing fonts and commit the font files.
- Keep CSS changes scoped to the relevant `blocks/*.css` file.

If you need more context
-----------------------
- Read the page shell: [index.html](index.html).
- Look at representative component CSS: [blocks/cards.css](blocks/cards.css) and [blocks/header.css](blocks/header.css).

If anything in these instructions is unclear or you want additional examples (e.g., adding a new component or migrating to a build system), ask and I'll expand this doc.
