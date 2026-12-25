# paste.lucafchala.com

> A minimal, static pastebin for the `lucafchala.com` network: short texts, snippets and the published PGP key, each at its own clean URL, with no database and no backend.

**Live:** [paste.lucafchala.com](https://paste.lucafchala.com) · **Stack:** static HTML/CSS/JS on Cloudflare Pages · **Build step:** none

Part of the [lucafchala.com ecosystem](https://github.com/lucafchala/lucafchala.com#the-ecosystem). Shared design system and conventions: [hub README](https://github.com/lucafchala/lucafchala.com#design-system).

---

## What it is

Every paste is described once in `pastes.json` and lives at `paste.lucafchala.com/<slug>/`. Pastes are created and edited in the [`dash`](https://github.com/lucafchala/dash.lucafchala.com) control panel, which commits:
- the updated `pastes.json`;
- a generated page per paste;
- `sitemap.xml`.

Each paste page is a **thin shell**: its `<title>`, description, Open Graph tags and the paste content are baked into the HTML, so it's complete for crawlers, link previews and visitors without JavaScript. The shared `paste.js` then enhances it:
- clickable links, and emails as `mailto:`;
- **copy**, **download** (`.txt`, or `.asc` for keys), a **wrap** toggle and native **share**;
- a PT/EN UI;
- a refresh from `pastes.json`, in case the file was edited by hand after the shell was generated.

---

## Architecture

- **Host:** Cloudflare Pages, static files from the repo root; push to `main` → deploy.
- **Routing:** folder-based — `camera-gear/index.html` serves `/camera-gear/`. `_redirects` only patches edge cases (the accented alias `/a-máscara` → `/a-mascara`).
- **Data:** `pastes.json` is the source of truth. It's served with `Access-Control-Allow-Origin: *` (the dash and the status monitor read it) and `Cache-Control: max-age=60`.
- **Scripts:** all external, from `'self'`, with no inline scripts or handlers anywhere (plus fotos' album notice, see the end):
  - `theme.js` — theme + language bootstrap, synchronous in `<head>`, shared across the ecosystem via the `lf_theme` / `lf_lang` cookies, read again when the page returns without reloading (Back button, a tab left open). Identical copy in keys and pays; tested in keys;
  - `paste.js` — paste pages and the 404;
  - `list.js` — the index.

  `paste.js` and `list.js` carry `blocking="render"` (it only works in `<head>`): the first paint waits for them, so an English visitor never sees the Portuguese text first and nothing moves afterwards. If the file fails to load, the browser shows the page anyway.
- **Styles:** `paste.css`, shared by every page. Printed or saved as PDF, a paste comes out black on white in both themes, without the buttons, and long lines wrap. Fonts are self-hosted in `/fonts`.
- **Service worker** (`sw.js`, cache `paste-v6`): network-first for `pastes.json` and page navigations, so an edit shows up on the next visit; stale-while-revalidate for static assets; never caches redirected or failed responses.
- **No backend, no env vars, no secrets.**

## `pastes.json`

```json
{
  "pastes": [
    {
      "slug": "camera-gear",
      "subtitle": "PHOTOGRAPHY GEAR",
      "description": "Lista de equipamentos fotográficos",
      "description_en": "Photography gear list",
      "lang": "en",
      "content": "Essentials\n\nCameras:\n- Sony A6700 (kit)\n…"
    },
    {
      "slug": "pgp",
      "subtitle": "PUBLIC KEY",
      "description": "Chave PGP pública",
      "description_en": "Public PGP key",
      "lang": "en",
      "type": "pgp",
      "fingerprint": "48E7 3F6F A287 1E7B 86EF  EA64 8EC4 329A 369B 7B33",
      "content": "-----BEGIN PGP PUBLIC KEY BLOCK-----\n…"
    }
  ]
}
```

| Field | Meaning |
|---|---|
| `slug` | URL path and heading (`/<slug>/`) |
| `title` | Optional. Page title: "<title> · Luca Ferriani Chala"; without it, the slug takes its place |
| `noindex` | Optional. `true` → `robots: noindex` on the page, and it stays out of `sitemap.xml` |
| `subtitle` | Label on the `.rule` divider |
| `description` / `description_en` | Index list and `<meta name="description">` (EN falls back to PT) |
| `lang` | `pt` or `en` — the content's language (`lang` attribute on the content) |
| `type` | omitted → text with auto-linked URLs/emails; `pgp` → fingerprint, copy key, download `.asc`, link to keys.lucafchala.com; `links` → notice + link rows + members list (see below) |
| `fingerprint` | PGP fingerprint (only for `type: "pgp"`) |

**`type: "links"`**, for pages that are mostly buttons, like the school video projects. The content is plain text split into blocks by blank lines:
- a block whose **last line is a URL** becomes a link row, with the lines above it as the caption (a trailing `:` is dropped);
- a **title line followed only by `- item` lines** becomes a members list;
- the **first other block** becomes the notice box, and later ones plain text.

The raw text stays in the hidden `<pre>` for copy / download and as the no-JS fallback. The dash preview uses the same rule (`previewLinks()`).

## Pages

| Path | Kind | Notes |
|---|---|---|
| `/` | hand-owned | `index.html` + `list.js`: bilingual list with a live filter (`/` focuses it) |
| `/<slug>/` for `a-mascara`, `camera-gear`, `e-mail-me`, `pgp` | **generated by dash** (`genPasteShell`) | Carry the `<!-- dash:paste-shell v2 … -->` marker. Don't hand-edit — use "regenerar páginas" in the dash |
| `/nirvana-e-a-cultura-do-ultrarromantismo/`, `/vela_f5-2024/` | generated, `type: "links"` | Were hand-built until paste#11. Now edited in the dash like any paste; `paste.js` renders them as a notice + link rows + members list (rule below) |
| any unknown address | hand-owned | `404.html`: says the paste doesn't exist and links to the list. Without it, Cloudflare Pages answers unknown addresses with the home page and a 200 |
| `/cloudspot_deprecation/` | hand-built, not a paste | Target of the old Cloudspot links: points to fotos.lucafchala.com, support email and Instagram |

`pgp` is the page the signed statement on proof.lucafchala.com links to. It shows the **complete** key; the previous hand-built copy was truncated and failed `gpg --import`. The canonical key page is [keys.lucafchala.com](https://keys.lucafchala.com).

## Adding or editing a paste

**In the dash** (normal path): Pastes → `+ novo` or `editar` → save. The dash writes `pastes.json`, the shell page and `sitemap.xml`, skipping unchanged files.

**By hand** (only when the dash isn't available):
1. Add the entry to `pastes.json`.
2. Create `<slug>/index.html`. Copy an existing shell and change the slug, title, description, canonical URL, `data-slug`, `data-type`, `lang` and the escaped content in `<pre id="paste-body">`.
3. Add `<url><loc>https://paste.lucafchala.com/<slug>/</loc></url>` to `sitemap.xml`.

CI tells you if any of these are out of sync. Pressing "regenerar páginas" in the dash later rewrites the shell cleanly.

## CI (`.github/workflows/checks.yml`)

- JSON validity, weak-escaper grep, `_headers` present, `node --check` on every JS file.
- **No inline scripts or `on*=` handlers** in any page (the CSP is `script-src 'self'`).
- **In sync:** every paste has a page. Generated pages carry the shell marker, and their baked content equals `pastes.json`. No orphan folders. `sitemap.xml` lists every paste.
- **PGP key:** the armor in `pastes.json` and on `/pgp/` is complete. The CRC24 checksum verifies, and the v4 fingerprint computed from the key bytes equals `48E73F6FA2871E7B86EFEA648EC4329A369B7B33` and the `fingerprint` field.

## File structure

```
index.html            # paste list (hand-owned)
404.html              # unknown addresses (strings in paste.js)
list.js               # index behaviour
paste.js              # paste page behaviour (render, copy, download, share, wrap, refresh)
paste.css             # styles for every page
theme.js              # theme + language bootstrap (shared lf_* cookies)
pastes.json           # source of truth (written by dash)
<slug>/index.html     # one page per paste (generated shells or hand-built)
cloudspot_deprecation/index.html
sitemap.xml           # generated by dash
sw.js                 # service worker
_headers, _redirects, robots.txt, icon.svg, fonts/
```

## Status

**In production.**

## Album launch notice (from fotos)

Every page (the index and each paste) loads `https://fotos.lucafchala.com/destaque.js` (`async fetchpriority="high"`, before `</body>`). The script comes with the album's data inside, makes no other request, and **draws something only when fotos launches an album with "Destaque máximo no site"** on: a blue strip at the top, "TURMA 2026 · COLÉGIO SANTA CRUZ **Entre Nós** · o álbum está no ar · Ver o álbum →". As of 2026-12-21 it is on, with Entre Nós; once it is switched off in fotos' dashboard, nothing shows.

- It lives in a closed shadow root (this site's CSS doesn't touch it, and it doesn't touch the page), built without `innerHTML` and without cookies. The × hides it for 3 days on that device (`localStorage`). fotos down → nothing shows.
- **`fetchpriority="high"` stays:** with it the strip is there at the first paint; without it, on a slow phone, it arrives a moment later and pushes the page down 44 px.
- **CSP (`_headers`):** `https://fotos.lucafchala.com` is in `script-src` only.
- **The pages are generated by the dash** (`genPasteShell` / the paste page generator in dash.lucafchala.com's `index.html`): the line comes from there, so a regenerated page keeps it. Don't add it by hand here.
- To remove it: delete the script line and take `https://fotos.lucafchala.com` out of the CSP.
- The full picture across every site (which ones load this script, which ones get the server-side version) is in fotos' `docs/ALBUM.md`, "Aviso nos outros sites".
