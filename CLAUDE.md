# CLAUDE.md — paste.lucafchala.com

Static pastebin, no build step, Cloudflare Pages (push to `main` deploys). Read `README.md` for the full picture.

## Ownership — who writes which file

| File | Owner | Rule |
|---|---|---|
| `pastes.json` | **dash** (`genPastesJson`) | Source of truth. Hand edits are fine but keep the shape; dash reformats on its next save |
| `<slug>/index.html` with the `dash:paste-shell` marker | **dash** (`genPasteShell`) | Don't hand-edit. Change the generator in the dash repo, then "regenerar páginas" |
| `sitemap.xml` | **dash** (`genPasteSitemap`) | Regenerated on every paste save |
| `cloudspot_deprecation/` | hand-built | Not a paste; the dash never touches pages without the marker. Listed in `NOT_PASTES` in CI. (`nirvana-…/` and `vela_f5-2024/` became generated `type: "links"` shells in paste#11) |
| `index.html`, `404.html`, `list.js`, `paste.js`, `paste.css`, `theme.js`, `sw.js`, `_headers`, `_redirects`, `robots.txt` | this repo | Edit here |

Rendering behaviour belongs in `paste.js` / `paste.css`, not in the shells. Types:
- `text`;
- `pgp`;
- `links` — `renderLinks()`: blank-line blocks; last line a URL → link row; "title + `- item`s" → members; first other block → notice. Keep the dash's `previewLinks()` in sync.

Shells keep every piece of content inside a landmark (`<nav class="controls">`, rule inside `<header>`). That way a change applies to every paste without regenerating pages.

## Rules

- **CSP is `script-src 'self'` plus `https://fotos.lucafchala.com`** (the album notice, `destaque.js`; nothing else). No inline `<script>` (except JSON-LD data), no `on*=` attributes. Wire events with `addEventListener`. CI enforces this.
- **Every `<script>` tag has `data-cfasync="false"`** so Cloudflare Rocket Loader doesn't defer `theme.js`.
- **Theme/lang:** `theme.js` exposes `window.lfPrefs` (`wire(T)`, `t(key)`, `setLang`, `toggleTheme`, `onLang`). Page scripts register their strings with `lfPrefs.wire({pt:{…}, en:{…}})`. Elements use `data-i18n`, `data-i18n-html`, `data-i18n-attr="attr:key"`, and `data-lang-btn="pt|en"` / `#btn-theme` for the controls. Preferences live in the `lf_theme` / `lf_lang` cookies on `.lucafchala.com`, so every sibling site shares them.
- **Full name in every title, and the way back home.** Titles end with `Luca Ferriani Chala`; `<footer class="foot">` links to lucafchala.com with the full name (`rel="author"`) and to the privacy notice. In the shells both come from the dash (`genPasteShell`, `GEN_AUTHOR`); in `index.html` they are here. The strings `by` / `privacy` are in `list.js` and `paste.js`.
- **Linkify on raw text, not escaped HTML** (`linkify()` in `paste.js`), so `&` in query strings and trailing punctuation are handled. A `)` that closes a `(` inside the URL stays in the link (`…/Nirvana_(banda)`). The dash preview has its own copy of this function; change both.
- **The PGP paste must stay complete.** CI verifies the CRC24 and recomputes the fingerprint. The same key lives in keys.lucafchala.com (`pgp.asc`) and proof.lucafchala.com (`pgp.asc`); update all three together.
- **The search field is 16 px on touch screens** (`@media (pointer: coarse)` in `paste.css`): with smaller text, Safari on the iPhone zooms the page in when it is tapped.
- **Service worker:** bump `CACHE` in `sw.js` when the precache list changes. Never cache redirected/opaque/non-2xx responses.
- **Status monitor:** status.lucafchala.com checks that `/` contains `Paste`, and that `pastes.json` is valid with a non-empty `pastes` array.

## Checks

Run the steps of `.github/workflows/checks.yml` locally before pushing (they're plain bash/python/node).
