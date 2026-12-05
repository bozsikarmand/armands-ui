# armands-ui
Shared UI of the armands Hugo sites as ONE Hugo theme component, consumed as a git submodule at `themes/armands-ui` by armands-dev, armands-labs, armands-site (theme list) and armands-cv, armands-blog (`[[module.imports]]` with restricted mounts).

## Contents
- `static/assets/stylesheets/armands-ui.css`: the design layer (single file); mounted to `assets/sass/armands-ui.css` for Sass consumers (`hugo.toml`).
- `assets/armands-ui/og/` (OG base + portrait drawing); `static/assets/{scripts,flags,icons,fonts}`, `static/favicon.ico`; `assets/icons/*.svg` (Iconoir); `layouts/partials/icon.html` + `layouts/partials/armands-ui/*` (nav, footer, social, lang-switch, scripts, og); `i18n/`, `data/armandsui/social.toml`.

## Workflow
- Edit here, add a version line to the layer header, commit; then in each site repo `git submodule update --remote themes/armands-ui`, run `node visual/runner.mjs` + `node visual/audit.mjs`, commit the pointer.
- No standalone build; verify by building the consumer sites (into a temp dir).

## Gotchas
- CSP `script-src 'self'`: no inline JS in partials. Icons: Iconoir only, brand icons included (Simple Icons CC0 where Iconoir has none); no Font Awesome. Same icon name = same content for all sites.
- Changing output paths (`/assets/...`) breaks the sites' `main.css` imports and caches; keep them stable.
- Usage and config keys: README.md (Hungarian); ecosystem rules: AGENTS.md.
