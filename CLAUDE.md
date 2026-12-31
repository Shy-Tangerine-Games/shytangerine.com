# Shy Tangerine website

Static landing page of the Shy Tangerine game studio, for `shytangerine.com`. Plain HTML, CSS and JavaScript: no build step, dependencies, backend, database, environment variables or accounts.

## Run it locally

Open `index.html` in a browser. From an agent session, load it by file URL with the Chrome DevTools or Playwright MCP; no server is needed:

```
file://<absolute path of the working folder>/index.html
```

If you need `http://`, any static file server works, for example `python3 -m http.server 8080`. An unattended worker session may not be allowed to start one; use the file URL there.

The page loads nothing from other sites (no CDN, no web fonts), so it also works without internet access.

## Lint, tests and build

There are none: no `package.json`, linter, test suite, type-checking or CI. Skip `npm`, `tsc` and `vite` commands instead of reporting them as failures, and do not add tooling unless the task asks for it.

Check changes in the browser instead:

- Look at the page at a phone width (about 390px) and a desktop width (about 1440px). The navigation collapses into the mobile menu at 760px and below.
- Use the interactions you touched: mobile menu, section links, `mailto:` links.
- The console must show no errors.

## Architecture

- `index.html`: the whole site. Styles, markup and script are inline, in that order.
- `images/hero.webp`: the hero illustration, used as a CSS background.
- `CNAME`: the custom domain for GitHub Pages. Deleting or renaming it disconnects the domain.

Inside `index.html`:

- **Styles**: plain CSS in the `<style>` block, with the colors written directly in each rule. The layout changes at 760px (mobile) and 950px (narrow desktop).
- **Sections**: `#home` (the header), the hero (no id), `#studio` (About us) and `#news` (newsletter). The ids are the targets of the logo, navigation, hero and footer links, so change them together.
- **Headings**: the script draws the `h1` and `h2` as SVG letters from the `glyphs` table. The `h2` text comes from its `aria-label`; the `h1` text is in both its `aria-label` and the `lettering()` calls, so change both. A character missing from `glyphs` breaks the script: add it there first. The `h3` is normal text.
- **Mobile menu**: `#menu` toggles the `open` class on the `nav`. The script copies the header's "Say hello" button into the menu, so edit only the one in the header.
- **Contact and newsletter**: both are `mailto:` links to `hello@shytangerine.com`. There are no forms.

## Rules

- **Accessibility**: keep the visible keyboard focus, the `aria-*` attributes and the `prefers-reduced-motion` support. The `aria-label` of an `h1` or `h2` is its only real text, because the drawn letters are hidden from screen readers.
- **Language**: the site's text is in English. Code, comments, docs and commit messages are in English.
- **Branches**: work on a task branch cut from `dev`, with its PR against `dev`. `master` is the repository's default branch, so check the base when you open a PR.
- **Commits**: `feat(SW2-123): short description`, or `fix(...)` for bug fixes, with the DevFlow task code.
- **This file**: update it in the same PR when a change makes it wrong.
