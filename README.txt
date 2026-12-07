OBJEKTSTUDIO — WEBSITE LOGO PACK

Folder structure:
assets/
  logo.svg              Primary horizontal logo (olive mark + dark wordmark)
  logo-dark.svg         Monochrome black horizontal logo
  logo-light.svg        White horizontal logo for dark backgrounds
  logo-stacked.svg      Stacked logo
  symbol.svg            Standalone olive symbol
  symbol-dark.svg       Standalone black symbol
  symbol-light.svg      Standalone white symbol
  favicon.svg           Dark square icon with olive symbol
  app-icon-light.svg    Light square icon with olive symbol

Astro usage:
1. Copy the assets/ folder into your project's public/ folder.
2. Reference the primary logo:
   <img src="/assets/logo.svg" alt="ObjektStudio" />
3. Favicon in src/layouts/BaseLayout.astro (or your main layout):
   <link rel="icon" type="image/svg+xml" href="/assets/favicon.svg" />

For a dark header/background, use logo-light.svg.
For the normal warm off-white website header, use logo.svg.

Note:
These are SVG vector reconstructions based on the supplied identity board, not
the original editable source vectors. The wordmark is live SVG text and may use
font fallback if Manrope is not installed/loaded. Review the logo in-browser
before launch; for exact typography, convert the wordmark text to vector paths
in a vector editor.
