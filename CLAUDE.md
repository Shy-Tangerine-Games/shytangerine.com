# Shy Tangerine website

Static landing page of the Shy Tangerine game studio, for `shytangerine.com`. Plain HTML, CSS and JavaScript: no build step, dependencies, backend, database, environment variables or accounts.

## Run it locally

Open `index.html` in a browser. From an agent session, load it by file URL with the Chrome DevTools or Playwright MCP; no server is needed:

```
file://<absolute path of the working folder>/index.html
```

If you need `http://`, any static file server works, for example `python3 -m http.server 8080`. An unattended worker session may not be allowed to start one; use the file URL there.

The page loads Tailwind and its fonts from CDNs, so without internet access most of the styling is missing.

## Lint, tests and build

There are none: no `package.json`, linter, test suite, type-checking or CI. Skip `npm`, `tsc` and `vite` commands instead of reporting them as failures, and do not add tooling unless the task asks for it.

Check changes in the browser instead:

- Look at the page at a phone width (about 390px) and a desktop width (about 1440px). The navigation collapses into the mobile menu below 1024px.
- Use the interactions you touched: mobile menu, section links, memory exercise, forms.
- The console must show no errors. Tailwind's warning about using its CDN in production is expected.

## Architecture

- `index.html`: the whole site. Styles, markup and script are inline, in that order.
- `CNAME`: the custom domain for GitHub Pages. Deleting or renaming it disconnects the domain.

Inside `index.html`:

- **Styles**: Tailwind utility classes, with the theme (colors and fonts) in the inline `tailwind.config`. Repeated patterns (`.section`, `.wrap`, `.split`, `.btn`, `.field`...) are plain CSS classes in the `<style>` block.
- **Sections**: hero, `#about`, `#games`, `#philosophy`, `#contact`. Their ids are the targets of the navigation, mobile menu and footer links, so change them together.
- **Memory exercise** (hero): the visitor repeats a sequence of segments that grows by one each round. Its state lives in the script and is not saved.
- **Forms**: the newsletter and contact forms are placeholders. They show a thank-you alert and send nothing anywhere.
- **Placeholder links**: links with `href="#"` (social networks, press kit, legal pages) have no destination yet.

## Rules

- **Colors**: `tangerine` and `charcoal` are the brand colors. White text on `tangerine` does not have enough contrast: use `ink` on tangerine, and `rind` for orange text on white.
- **Accessibility**: keep the visible keyboard focus, the `aria-*` attributes and the `prefers-reduced-motion` support. Content hidden for an animation must still show without JavaScript (see the `.js` class).
- **Language**: the site's text is in English; the game title *Memorias Perdidas* stays in Spanish, marked with `lang="es"`. Code, comments, docs and commit messages are in English.
- **Branches**: work on a task branch cut from `dev`, with its PR against `dev`. `master` is the repository's default branch, so check the base when you open a PR.
- **Commits**: `feat(SW2-123): short description`, or `fix(...)` for bug fixes, with the DevFlow task code.
- **This file**: update it in the same PR when a change makes it wrong.
