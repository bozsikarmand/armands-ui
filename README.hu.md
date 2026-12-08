[English](README.md) · **Magyar**

# armands-ui

Az armands Hugo-oldalak (armands.dev, labs.armands.dev, armands.site,
armands.cv, armands.blog) közös UI-rétege, **egyetlen Hugo téma-komponensként**.
Minden oldal git submodule-ként húzza be a `themes/armands-ui` alá, így a közös
fájlok egyetlen helyen élnek, és az oldal-repókban nincs belőlük másolat.

- **Állapot:** aktív, 2026 novemberében indult. A dizájnréteg saját
  verziótörténetét az `armands-ui.css` fejléce vezeti (jelenleg v1.10).
- **Követelmény:** Hugo **0.153.0 vagy újabb** (`min_version` a `theme.toml`-ban,
  `module.hugoVersion` a `hugo.toml`-ban). Maga a komponens a standard
  kiadással is működik; a felhasználó oldalak a `.hugo-version` fájlban Hugo
  **extended** változatot rögzítenek (jelenleg 0.171.1) a képfeldolgozás, a
  blogon és a CV-n pedig a Dart Sass miatt.
- **Referenciaoldal:** az [armands-dev](https://gitlab.com/bozsikarmand/armands-dev)
  (élő: <https://armands.dev>) a legteljesebb felhasználó: témalista, közös
  nav/lábléc/social partialok, OG-kép és a vizuális tesztek. `exampleSite`
  nincs; egy módosítás kipróbálásához az armands-dev-et kell a saját munkapéldány
  ellen buildelni (lásd [Módosítás kipróbálása helyben](#módosítás-kipróbálása-helyben)).

## Tartalom

| Útvonal | Mi ez | Kimeneti URL |
|---|---|---|
| `static/assets/stylesheets/armands-ui.css` | a dizájnréteg (tokenek, sötét és világos paletta, primitívek), **egyetlen fájl** | `/assets/stylesheets/armands-ui.css` |
| (mount) → `assets/sass/armands-ui.css` | ugyanez a fájl Sass-modulként (CV, blog) | nincs (a Sass-kimenetbe fordul) |
| `static/assets/scripts/` | `theme-init.js`, `theme.js`, `lang-switch.js`, `year.js`, `to-top.js`, `lang-redirect.js` | `/assets/scripts/…` |
| `static/assets/flags/` | `gb.svg`, `hu.svg` (nyelvváltó) | `/assets/flags/…` |
| `static/assets/icons/`, `static/favicon.ico` | faviconok, `site.webmanifest`, validátor-badge-ek | `/assets/icons/…` |
| `static/assets/fonts/` | Montserrat és Lora webfontok (a TTF-ek `assets/armands-ui/fonts/`-ként is mountolva, az OG-képhez) | `/assets/fonts/…` |
| `assets/icons/*.svg` | Iconoir 7.12 ikonok (az összes oldal uniója), márkaikonokkal; `reddit` és `keybase`: Simple Icons | inline, `partial "icon.html"` |
| `assets/armands-ui/og/` | az OG-kép háttere és a portré-rajz (Csavajda Dóra rajza) | csak a generált kép: `/assets/og/<hash>.jpg` |
| `layouts/partials/icon.html` | inline ikon-partial (`.au-icon`) | nincs |
| `layouts/partials/armands-ui/` | közös `nav.html`, `footer.html`, `social.html`, `lang-switch.html`, `scripts.html`, `og.html` | nincs |
| `i18n/{en,hu}.toml` | a közös komponensek alapszövegei (`ui.selectLanguage`, `ui.menuOpen` …) | nincs |
| `data/armandsui/social.toml` | a social-blokk profiljai | nincs |

A `hugo.toml` sorolja fel az összes mountot, köztük a réteg Sass-mountját. Ha
egy modul saját mountokat definiál, a Hugo alapértelmezett mountjai elvesznek,
ezért ott mind fel van sorolva.

Az oldalak tartalombiztonsági szabálya (CSP) `script-src 'self'`, ezért a
partialokban nincs inline JavaScript: minden script külső fájl.

## Bekötés egy oldalba

```sh
git submodule add https://gitlab.com/bozsikarmand/armands-ui.git themes/armands-ui
git submodule update --init      # ha az oldalt --recursive nélkül klónoztad
```

### dev / labs / site (sima CSS)

```toml
# config/_default/config.toml – az oldal-téma ELŐL, így felülírhat bármit
theme = ["hugo-theme-armands-dev", "armands-ui"]
```

A `main.css` `@import url('armands-ui.css?v=…')`-tal tölti a réteget a
`/assets/stylesheets/` alól. A `/assets/` alatti kimeneti útvonalaknak
stabilnak kell maradniuk: ha változnak, eltörnek ezek az importok és a
gyorsítótárak.

### CV és blog (Sass)

Ezeknek az oldalaknak csak a réteg, az ikonok az `icon.html`-lel és a zászlók
kellenek, ezért `theme` helyett `module.imports`-szal, szűkített mountokkal
kötik be a komponenst. A sorrend az elsőbbség: a saját téma az első.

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

A blog-téma (`armands-blog-theme`) exampleSite-ja ugyanígy importálja a
komponenst; a futtatáshoz a két repónak egymás mellett kell lennie:
`cd exampleSite && hugo server --themesDir ../..`.

## Közös nav és lábléc (dev / labs / site)

```go-html-template
{{ partial "armands-ui/nav.html" . }}
{{ partial "armands-ui/social.html" . }}
{{ partial "armands-ui/footer.html" . }}
```

Az oldal configja vezérli őket:

```toml
# config/_default/menus.toml
[[main]]                       # a felső sáv menüpontjai
  name = "ui.nav_projects"     # i18n kulcs (ha nincs ilyen, a név szó szerint)
  url = "/projects/"           # "/…" → nyelvi előtaggal (relLangURL); "https://…" változatlan
  weight = 20
  params.icon = "folder"       # Iconoir ikon (assets/icons/<név>.svg), opcionális
[[footer]]                     # a lábléc linkjei, ugyanígy
  name = "ui.privacy"
  url = "/privacy-policy/"
  params.icon = "privacy-policy"

# config/_default/config.toml
[params.armandsUI]
  brand = "…"                  # bal oldali márkanév (alap: site.Title)
  markActive = false           # true → aktuális menüpont: .is-active + aria-current="page"
[params.armandsUI.footer]
  wrap = true                  # belső <div class="wrap"> (dev, labs)
  owner = "Armand Viktor Bozsik"   # a © utáni név (alap: site.Title)
  license = "https://…/LICENSE"    # opcionális: " · Tartalom: minden jog fenntartva · Kód: MIT"
  scripts = "scripts.html"     # a lábléc utáni script-partial (alap: "armands-ui/scripts.html")
  [params.armandsUI.footer.credit] # opcionális " | <text> <a href=url>name</a>" (site: rajzoló)
    text = "ui.copyright"
    name = "ui.artist_name"
    url = "https://…"
[params.armandsUI.social]
  heading = "h2"               # a social-csoportcímek szintje (alap: "h3")
```

A menüpontok szövegei (`ui.nav_*`) az oldalak saját i18n-fájljaiban vannak; a
közös komponensek szövegei itt, az `i18n/` alatt, és az oldal felülírhatja
őket. A tulajdonos neve nyelvenként is megadható a
`[hu.params.armandsUI.footer] owner` kulccsal, mert a nyelvi paraméterek mélyen
összefésülődnek a globálisakkal.

A CV fejléce (szekció-navigáció és kereső) és lábléce (kapcsolat), illetve a
blog zzo-alapú navbarja és lábléce szerkezetileg más, ezért nem ezeket a
partialokat használják, csak a réteget, az ikonokat és a zászlókat.

## Megosztási kép (og.html)

```go-html-template
{{/* a <head>-ben, az og:title/description/url mellett */}}
{{ partial "armands-ui/og.html" (dict "page" . "line" (i18n "ui.tagline")) }}
```

A partial Hugo-képfeldolgozással 1200×630-as JPG-t készít: bal oldalt a név
(Montserrat 600), alatta egy sor (Lora) és a domain, jobbra a portré-rajz.
Kimenete: `og:image` (abszolút URL, `/assets/og/<hash>.jpg`),
`og:image:type/width/height/alt`, `twitter:card` (`summary_large_image`) és
`twitter:image`; ezeket az oldal ne írja ki még egyszer. Kulcsok: `page`
(kötelező), `name` (alap: `params.armandsUI.og.name`, majd `site.Title`),
`line` (alap: a nyitóoldalon `params.armandsUI.og.line`, máshol az oldal
címe). A `module.imports`-os oldalaknál (CV, blog) a fontokhoz még egy mount
kell:

```toml
    [[module.imports.mounts]]
      source = "static/assets/fonts/google-webfonts/truetype"
      target = "assets/armands-ui/fonts"
```

## Frissítési folyamat

1. Módosítás **itt**, a réteg fejlécében verzió-bejegyzéssel
   (`vX.Y (dátum) – …`), commit és push (`main`).
2. Minden oldal-repóban:
   ```sh
   git submodule update --remote themes/armands-ui
   node visual/runner.mjs && node visual/audit.mjs   # ahol van
   git commit -am "armands-ui frissítés: …"          # a submodule-mutató
   ```
3. Cloudflare-build: az oldal-repók `scripts/with-latest-hugo.sh` szkriptje
   lehúzza a submodule-t, ha a build-környezet nem tette meg.

Új ikon: az Iconoir SVG az `assets/icons/` alá kerül. Azonos név azonos
tartalmat jelent minden oldalon. Oldalspecifikus felülírás: a projekt saját
`assets/icons/<név>.svg` vagy `layouts/partials/…` fájlja (a projekt és az
oldal-téma megelőzi az armands-ui-t).

## Módosítás kipróbálása helyben

Ebben a repóban nincs önálló build és tesztkészlet. Egy módosítást egy
felhasználó oldal buildelésével kell ellenőrizni:

```sh
git clone --recursive https://gitlab.com/bozsikarmand/armands-dev.git
cd armands-dev
# a submodule-t állítsd a saját armands-ui munkapéldányodra, majd:
npm install && npm run build      # rögzített Hugo-verzió, kimenet: public/
npm test                          # vizuális regresszió + reszponzív audit
```

## Licenc

A saját munka MIT licencű, lásd [LICENSE](LICENSE). A mellékelt külső fájlok
megtartják a saját licencüket, a teljes szövegek a [`licenses/`](licenses/)
alatt vannak:

- Iconoir 7.12 ikonok, a márkaikonokkal együtt: MIT;
- Simple Icons (`reddit.svg`, `keybase.svg`): CC0 1.0; a márkanevek és logók a
  tulajdonosaik védjegyei;
- Montserrat és Lora fontok: SIL OFL 1.1.

A portré-rajz (`assets/armands-ui/og/portrait.jpg`, Csavajda Dóra munkája) nem
nyílt licencű, csak az armands-oldalak használhatják. Font Awesome 2026-12-05
óta nincs. Részletek: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Szerző

Bozsik Armand Viktor – <https://armands.site>
