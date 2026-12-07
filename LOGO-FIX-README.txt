LOGO DISPLAY FIX — OBJEKTSTUDIO ASTRO

This patch places the website logo SVG files in public/assets and updates the
homepage references to those exact public URLs.

Included:
- src/pages/index.astro (logo and favicon paths corrected)
- public/assets/logo.svg
- public/assets/logo-dark.svg
- public/assets/logo-light.svg
- public/assets/logo-stacked.svg
- public/assets/symbol.svg and variants
- public/assets/favicon.svg
- public/assets/app-icon-light.svg

Apply:
1. Extract this ZIP into the root of your Astro project, merging folders.
2. Allow it to replace src/pages/index.astro when prompted.
3. Run npm run build.
4. Open http://localhost:4321 and hard-refresh (Ctrl+Shift+R).

The asset URLs now match the actual public/assets folder location.
