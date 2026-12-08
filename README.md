**English** · [Magyar](README.hu.md)

# armands-ui

Shared UI layer of the armands Hugo sites (armands.dev, labs.armands.dev,
armands.site, armands.cv, armands.blog), packaged as one **Hugo theme
component**. Every site pulls it in as a git submodule at `themes/armands-ui`,
so the shared files exist in exactly one place and the site repos hold no
copies of them.

- **Status:** active, started in November 2026. The design layer carries its
  own version history in the header of `armands-ui.css` (currently v1.10).
- **Requires:** Hugo **0.153.0 or newer** (`min_version` in `theme.toml`,
  `module.hugoVersion` in `hugo.toml`). The component itself works with the
  standard edition; the consuming sites pin Hugo **extended** in their
  `.hugo-version` file (currently 0.171.1) because of image processing and,
  on the blog and CV, Dart Sass.
- **Reference site:** [armands-dev](https://gitlab.com/bozsikarmand/armands-dev)
  (live: <https://armands.dev>) is the most complete consumer: theme list,
  shared nav/footer/social partials, OG image and the visual tests. There is no
  `exampleSite`; to try a change, build armands-dev against your working copy
  (see [Trying a change locally](#trying-a-change-locally)).

## What is inside

| Path | Contents | Output URL |
|---|---|---|
| `static/assets/stylesheets/armands-ui.css` | the design layer (tokens, dark and light palette, primitives), **one file** | `/assets/stylesheets/armands-ui.css` |
| (mount) → `assets/sass/armands-ui.css` | the same file as a Sass module (CV, blog) | none (compiled into the Sass output) |
| `static/assets/scripts/` | `theme-init.js`, `theme.js`, `lang-switch.js`, `year.js`, `to-top.js`, `lang-redirect.js` | `/assets/scripts/…` |
| `static/assets/flags/` | `gb.svg`, `hu.svg` (language switch) | `/assets/flags/…` |
| `static/assets/icons/`, `static/favicon.ico` | favicons, `site.webmanifest`, validator badges | `/assets/icons/…` |
| `static/assets/fonts/` | Montserrat and Lora web fonts (the TTF files are also mounted as `assets/armands-ui/fonts/` for the OG image) | `/assets/fonts/…` |
| `assets/icons/*.svg` | Iconoir 7.12 icons (the union of all sites), brand icons included; `reddit` and `keybase` from Simple Icons | inline, `partial "icon.html"` |
| `assets/armands-ui/og/` | background and portrait drawing of the OG image (drawing by Dóra Csavajda) | only the generated image: `/assets/og/<hash>.jpg` |
| `layouts/partials/icon.html` | inline icon partial (`.au-icon`) | none |
| `layouts/partials/armands-ui/` | shared `nav.html`, `footer.html`, `social.html`, `lang-switch.html`, `scripts.html`, `og.html` | none |
| `i18n/{en,hu}.toml` | default strings of the shared components (`ui.selectLanguage`, `ui.menuOpen` …) | none |
| `data/armandsui/social.toml` | profiles shown in the social block | none |

`hugo.toml` lists every mount, including the Sass mount of the layer. A module
that declares its own mounts loses Hugo's default mounts, so all of them are
listed there.

The sites use a Content Security Policy with `script-src 'self'`, so the
partials contain no inline JavaScript: every script is an external file.

## Use in a site

```sh
git submodule add https://gitlab.com/bozsikarmand/armands-ui.git themes/armands-ui
git submodule update --init      # after cloning a site without --recursive
```

### dev / labs / site (plain CSS)

```toml
# config/_default/config.toml – the site theme FIRST, so it can override anything
theme = ["hugo-theme-armands-dev", "armands-ui"]
```

`main.css` loads the layer from `/assets/stylesheets/` with
`@import url('armands-ui.css?v=…')`. The output paths under `/assets/` must stay
stable: changing them breaks these imports and the caches.

### CV and blog (Sass)

These sites need only the layer, the icons with `icon.html` and the flags, so
they import the component with `module.imports` and restricted mounts instead
of `theme`. The order sets precedence: the site's own theme comes first.

```toml
[module]
  [[module.imports]]
    path = "hugo-theme-cv"            # or "armands-blog"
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

From Sass: `@include meta.load-css("armands-ui");` (CV) or `@use 'armands-ui';`
(blog). Dart Sass loads the `.css` file as plain CSS; the output has the same
content as the earlier `_armands-ui.scss` copy (`transparent` stays instead of
`rgba(0,0,0,0)`).

The exampleSite of the blog theme (`armands-blog-theme`) imports the component
the same way; to run it, the two repositories must sit next to each other:
`cd exampleSite && hugo server --themesDir ../..`.

## Shared nav and footer (dev / labs / site)

```go-html-template
{{ partial "armands-ui/nav.html" . }}
{{ partial "armands-ui/social.html" . }}
{{ partial "armands-ui/footer.html" . }}
```

They are driven by the site configuration:

```toml
# config/_default/menus.toml
[[main]]                       # items of the top bar
  name = "ui.nav_projects"     # i18n key (used literally if no such key exists)
  url = "/projects/"           # "/…" → with language prefix (relLangURL); "https://…" unchanged
  weight = 20
  params.icon = "folder"       # Iconoir icon (assets/icons/<name>.svg), optional
[[footer]]                     # footer links, same format
  name = "ui.privacy"
  url = "/privacy-policy/"
  params.icon = "privacy-policy"

# config/_default/config.toml
[params.armandsUI]
  brand = "…"                  # brand name on the left (default: site.Title)
  markActive = false           # true → current item gets .is-active + aria-current="page"
[params.armandsUI.footer]
  wrap = true                  # inner <div class="wrap"> (dev, labs)
  owner = "Armand Viktor Bozsik"   # name after © (default: site.Title)
  license = "https://…/LICENSE"    # optional: adds " · Content: all rights reserved · Code: MIT"
  scripts = "scripts.html"     # script partial after the footer (default: "armands-ui/scripts.html")
  [params.armandsUI.footer.credit] # optional " | <text> <a href=url>name</a>" (site: illustrator)
    text = "ui.copyright"
    name = "ui.artist_name"
    url = "https://…"
[params.armandsUI.social]
  heading = "h2"               # heading level of the social groups (default: "h3")
```

The menu labels (`ui.nav_*`) live in each site's own i18n files; the strings of
the shared components live in `i18n/` here, and a site can override them. The
owner name can be set per language with `[hu.params.armandsUI.footer] owner`,
because language params are deep-merged with the global ones.

The CV header (section navigation and search) and footer (contact), and the
blog's zzo-based navbar and footer, are structurally different, so they do not
use these partials: they use only the layer, the icons and the flags.

## Share image (og.html)

```go-html-template
{{/* in <head>, next to og:title/description/url */}}
{{ partial "armands-ui/og.html" (dict "page" . "line" (i18n "ui.tagline")) }}
```

The partial renders a 1200×630 JPG with Hugo image processing: the name on the
left (Montserrat 600), one line below it (Lora) and the domain, the portrait
drawing on the right. It outputs `og:image` (absolute URL,
`/assets/og/<hash>.jpg`), `og:image:type/width/height/alt`, `twitter:card`
(`summary_large_image`) and `twitter:image`; the site must not print these a
second time. Keys: `page` (required), `name` (default:
`params.armandsUI.og.name`, then `site.Title`), `line` (default: on the home
page `params.armandsUI.og.line`, elsewhere the page title). Sites that use
`module.imports` (CV, blog) need one more mount for the fonts:

```toml
    [[module.imports.mounts]]
      source = "static/assets/fonts/google-webfonts/truetype"
      target = "assets/armands-ui/fonts"
```

## Update workflow

1. Make the change **here**, add a version line to the layer header
   (`vX.Y (date) – …`), commit and push (`main`).
2. In every site repository:
   ```sh
   git submodule update --remote themes/armands-ui
   node visual/runner.mjs && node visual/audit.mjs   # where present
   git commit -am "armands-ui update: …"             # the submodule pointer
   ```
3. Cloudflare build: `scripts/with-latest-hugo.sh` in the site repositories
   fetches the submodule if the build environment has not done so.

New icon: put the Iconoir SVG under `assets/icons/`. The same name means the
same content on every site. Site-specific override: the project's own
`assets/icons/<name>.svg` or `layouts/partials/…` file (the project and the
site theme take precedence over armands-ui).

## Trying a change locally

There is no standalone build or test suite in this repository. A change is
verified by building a consumer site:

```sh
git clone --recursive https://gitlab.com/bozsikarmand/armands-dev.git
cd armands-dev
# point the submodule at your working copy of armands-ui, then:
npm install && npm run build      # pinned Hugo, output in public/
npm test                          # visual regression + responsive audit
```

## Licence

MIT for the original work, see [LICENSE](LICENSE). Bundled third-party files
keep their own licences, with full texts in [`licenses/`](licenses/):

- Iconoir 7.12 icons, including the brand icons: MIT;
- Simple Icons (`reddit.svg`, `keybase.svg`): CC0 1.0; brand names and logos
  are trademarks of their owners;
- Montserrat and Lora fonts: SIL OFL 1.1.

The portrait drawing (`assets/armands-ui/og/portrait.jpg`, by Dóra Csavajda) is
not openly licensed and is for the armands sites only. Font Awesome has not
been used since 2026-12-05. Details: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Author

Armand Viktor Bozsik – <https://armands.site>
