# armands-ui

Shared UI layer of the armands Hugo sites (armands.dev, labs.armands.dev,
armands.site, armands.cv, armands.blog), packaged as one **Hugo theme
component**. Every site pulls it in as a git submodule at `themes/armands-ui`,
so the shared files exist in exactly one place.

- **Requires:** Hugo **0.153.0 or newer** (`min_version` in `theme.toml`,
  `module.hugoVersion` in `hugo.toml`). The component itself works with the
  standard edition; the consuming sites pin Hugo **extended** in their
  `.hugo-version` file (currently 0.171.1) because of image processing and,
  on the blog and CV, Dart Sass.
- **Reference site:** [armands-dev](https://gitlab.com/bozsikarmand/armands-dev)
  (live: <https://armands.dev>) is the most complete consumer: theme list,
  shared nav/footer/social partials, OG image and the visual tests. There is no
  `exampleSite`; to try a change, build armands-dev against your working copy
  (see below).
- **Licence:** MIT for the original work, see [LICENSE](LICENSE). Bundled
  icons (Iconoir: MIT, Simple Icons: CC0 1.0) and fonts (Montserrat, Lora:
  SIL OFL 1.1) keep their own licences, and the portrait drawing is not
  openly licensed: see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## What is inside

| Path | Contents |
|---|---|
| `static/assets/stylesheets/armands-ui.css` | the design layer (tokens, dark and light palette, primitives), one file; also mounted as `assets/sass/armands-ui.css` for Sass consumers |
| `static/assets/scripts/` | theme toggle, language switch, year, back-to-top, language redirect (no inline JS: the sites use `script-src 'self'`) |
| `static/assets/{flags,icons,fonts}/`, `static/favicon.ico` | flags, favicons, web fonts |
| `assets/icons/*.svg` + `layouts/partials/icon.html` | inline SVG icons (`{{ partial "icon.html" "home" }}`) |
| `layouts/partials/armands-ui/` | shared `nav`, `footer`, `social`, `lang-switch`, `scripts` and `og` (1200×630 share image) partials |
| `i18n/`, `data/armandsui/` | default strings (EN/HU) and social profiles |

## Use in a site

```sh
git submodule add https://gitlab.com/bozsikarmand/armands-ui.git themes/armands-ui
git submodule update --init --recursive   # after cloning a site without --recursive
```

```toml
# config/_default/config.toml – the site theme first, so it can override anything
theme = ["hugo-theme-armands-dev", "armands-ui"]
```

Sass-based sites (CV, blog) use `[[module.imports]]` with restricted mounts
instead; the Hungarian section below lists the mounts and every config key
(`[params.armandsUI]`, `menus.toml`).

## Trying a change locally

```sh
git clone --recursive https://gitlab.com/bozsikarmand/armands-dev.git
cd armands-dev
# point the submodule at your working copy of armands-ui, then:
npm install && npm run build      # pinned Hugo, output in public/
npm test                          # visual regression + responsive audit
```

---

## Magyar leírás

Az armands-oldalak (armands.dev, labs.armands.dev, armands.site, armands.cv,
armands.blog) közös UI-rétege **egyetlen repóban**, Hugo téma-komponensként.
Minden oldal git submodule-ként húzza be a `themes/armands-ui` alá; a közös
fájloknak nincs több másolata az oldal-repókban.

### Tartalom

| Útvonal | Mi ez | Kimeneti URL |
|---|---|---|
| `static/assets/stylesheets/armands-ui.css` | a dizájnréteg (tokenek, paletta, primitívek), **egyetlen fájl** | `/assets/stylesheets/armands-ui.css` |
| (mount) → `assets/sass/armands-ui.css` | ugyanez a fájl Sass-modulként (CV, blog) | – (a Sass-kimenetbe fordul) |
| `static/assets/scripts/` | `theme-init.js`, `theme.js`, `lang-switch.js`, `year.js`, `to-top.js`, `lang-redirect.js` | `/assets/scripts/…` |
| `static/assets/flags/` | `gb.svg`, `hu.svg` (nyelvváltó) | `/assets/flags/…` |
| `static/assets/icons/`, `static/favicon.ico` | faviconok, `site.webmanifest`, badge-ek | `/assets/icons/…` |
| `static/assets/fonts/` | Montserrat/Lora webfontok (a TTF-ek `assets/armands-ui/fonts/`-ként is mountolva, az OG-képhez) | `/assets/fonts/…` |
| `assets/icons/*.svg` | Iconoir 7.12 ikonok (az összes oldal uniója), márkaikonok is; `reddit`, `keybase`: Simple Icons | inline, `partial "icon.html"` |
| `assets/armands-ui/og/` | az OG-kép háttere és a portré-rajz (Csavajda Dóra rajza) | csak a generált kép: `/assets/og/<hash>.jpg` |
| `layouts/partials/icon.html` | Iconoir inline-partial (`.au-icon`) | – |
| `layouts/partials/armands-ui/` | közös `nav.html`, `footer.html`, `social.html`, `lang-switch.html`, `scripts.html`, `og.html` | – |
| `i18n/{en,hu}.toml` | a közös komponensek alapszövegei (`ui.selectLanguage`, `ui.menuOpen` …) | – |
| `data/armandsui/social.toml` | a social-blokk profiljai | – |

A `hugo.toml` sorolja fel a mountokat (köztük a réteg Sass-mountját).

### Bekötés egy oldalba

```sh
git submodule add https://gitlab.com/bozsikarmand/armands-ui.git themes/armands-ui
git submodule update --init      # klónozás után
```

#### dev / labs / site (sima CSS)

```toml
# config/_default/config.toml – az oldal-téma ELŐL, így felülírhat bármit
theme = ["hugo-theme-armands-dev", "armands-ui"]
```

A `main.css` továbbra is `@import url('armands-ui.css?v=…')`-tal tölti a
réteget a `/assets/stylesheets/` alól; a CSP (`script-src 'self'`) változatlan,
minden script külső fájl.

#### CV és blog (Sass)

Nekik csak a réteg, az ikonok/`icon.html` és a zászlók kellenek, ezért
`theme` helyett `module.imports`-szal, szűkített mountokkal kötik be (a
sorrend az elsőbbség: a saját téma az első):

```toml
[module]
  [[module.imports]]
    path = "hugo-theme-cv"            # ill. "armands-blog"
  [[module.imports]]
    path = "armands-ui"
    [[module.imports.mounts]]
      source = "assets"
      target = "assets"
    [[module.imports.mounts]]
      source = "layouts"
      target = "layouts"
    [[module.imports.mounts]]
      source = "static/assets/stylesheets/armands-ui.css"
      target = "assets/sass/armands-ui.css"
    [[module.imports.mounts]]
      source = "static/assets/flags"
      target = "static/assets/flags"
```

Sass-ból: `@include meta.load-css("armands-ui");` (CV) vagy `@use 'armands-ui';`
(blog). A Dart Sass a `.css`-t sima CSS-ként tölti be; a kimenet tartalmilag
azonos a korábbi `_armands-ui.scss`-másolatéval (`transparent` marad
`rgba(0,0,0,0)` helyett).

A blog-téma (`armands-blog-theme`) exampleSite-ja ugyanígy importálja; a
futtatáshoz a két repónak egymás mellett kell lennie:
`cd exampleSite && hugo server --themesDir ../..`.

### Közös nav és lábléc (dev / labs / site)

```go-html-template
{{ partial "armands-ui/nav.html" . }}
{{ partial "armands-ui/social.html" . }}
{{ partial "armands-ui/footer.html" . }}
```

Az oldal configjából vezérelt:

```toml
# config/_default/menus.toml
[[main]]                       # felső sáv menüpontjai
  name = "ui.nav_projects"     # i18n kulcs (ha nincs ilyen, a név szó szerint)
  url = "/projects/"           # "/…" → nyelvi előtaggal (relLangURL); "https://…" változatlan
  weight = 20
  params.icon = "folder"       # Iconoir ikon (assets/icons/<név>.svg), opcionális
[[footer]]                     # lábléc linkjei, ugyanígy
  name = "ui.privacy"
  url = "/privacy-policy/"
  params.icon = "privacy-policy"

# config/_default/config.toml
[params.armandsUI]
  brand = "…"                  # bal oldali márkanév (alap: site.Title)
  markActive = false           # true → aktuális menüpont: .is-active + aria-current="page"
[params.armandsUI.footer]
  wrap = true                  # belső <div class="wrap"> (dev, labs)
  owner = "Armand Viktor Bozsik"   # © utáni név (alap: site.Title)
  scripts = "scripts.html"     # a lábléc utáni script-partial (alap: "armands-ui/scripts.html")
  [params.armandsUI.footer.credit] # opcionális " | <text> <a href=url>name</a>" (site: rajzoló)
    text = "ui.copyright"
    name = "ui.artist_name"
    url = "https://…"
[params.armandsUI.social]
  heading = "h2"               # a social-csoportcímek szintje (alap: "h3")
```

A menüpontok szövegei (`ui.nav_*`) az oldal saját i18n-jében vannak; a közös
komponens-szövegek az armands-ui `i18n/`-jében (az oldal felülírhatja).

A CV fejléce (szekció-navigáció + kereső) és lábléce (kapcsolat), illetve a
blog zzo-alapú navbarja/lábléce szerkezetileg más, ezért nem ezeket a
partialokat használják – csak a réteget, az ikonokat és a zászlókat.

### Megosztási kép (og.html)

```go-html-template
{{/* a <head>-ben, az og:title/description/url mellett */}}
{{ partial "armands-ui/og.html" (dict "page" . "line" (i18n "ui.tagline")) }}
```

1200×630-as JPG Hugo image processinggel: bal oldalt a név (Montserrat 600),
alatta egy sor (Lora) és a domain, jobbra a portré-rajz. Kimenet: `og:image`
(abszolút URL, `/assets/og/<hash>.jpg`), `og:image:type/width/height/alt`,
`twitter:card` (`summary_large_image`), `twitter:image` – ezeket az oldal ne
írja ki még egyszer. Kulcsok: `page` (kötelező), `name` (alap:
`params.armandsUI.og.name`, majd `site.Title`), `line` (alap: nyitóoldalon
`params.armandsUI.og.line`, máshol az oldal címe). module.imports-os
oldalaknál (CV, blog) a fontokhoz még egy mount kell:

```toml
    [[module.imports.mounts]]
      source = "static/assets/fonts/google-webfonts/truetype"
      target = "assets/armands-ui/fonts"
```

### Frissítési folyamat

1. Módosítás **itt** (armands-ui), a réteg-fejlécben verzió-bejegyzéssel
   (`vX.Y (dátum) – …`), commit + push (`main`).
2. Minden oldal-repóban:
   ```sh
   git submodule update --remote themes/armands-ui
   node visual/runner.mjs && node visual/audit.mjs   # ahol van
   git commit -am "armands-ui frissítés: …"          # a submodule-mutató
   ```
3. Cloudflare-build: a `scripts/with-latest-hugo.sh` lehúzza a submodule-t, ha
   a build-környezet nem tette meg.

Új ikon: az Iconoir SVG az `assets/icons/` alá (azonos név = azonos tartalom
minden oldalon). Oldal-specifikus felülírás: a projekt saját
`assets/icons/<név>.svg`-je vagy `layouts/partials/…` fájlja (a projekt és az
oldal-téma megelőzi az armands-ui-t).

### Licencek

Iconoir 7.12 (MIT, a márkaikonok is), Simple Icons (CC0 1.0: `reddit.svg`,
`keybase.svg`; a márkanevek és logók a tulajdonosaik védjegyei), Montserrat és
Lora (SIL OFL 1.1). A portré-rajz (`assets/armands-ui/og/portrait.jpg`)
Csavajda Dóra munkája, az armands-oldalak saját használatára. Font Awesome
2026-12-05 óta nincs. Saját kód: MIT (`LICENSE`); részletek: `THIRD_PARTY_NOTICES.md`.
