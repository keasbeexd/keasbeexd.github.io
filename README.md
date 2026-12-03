# keasbeexd.github.io

[![Support on Ko-fi](https://img.shields.io/badge/Support_on-Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/keasbeexd) [![Sponsor on GitHub](https://img.shields.io/badge/Sponsor_on-GitHub-EA4AAA?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/keasbeexd)

Personal site, served by GitHub Pages: the home page, and Cloudroll's page, privacy policy and support page. Plain HTML and CSS with two small scripts, no build step and no libraries: `assets/ide.js` makes the home page's IDE work (File, Compile, Window and Help menus, windows, F-keys, Make with live GitHub data, a DOS shell, a CRT effect that is on by default) and `cloudroll/demo.js` drives the phone mockup on the Cloudroll page. Both pages read fine without them.

CSS and JS are linked with a `?v=` stamp so a page and its assets update together (GitHub Pages lets browsers cache each file for 10 minutes). After changing a `.css` or `.js` file, bump the stamp in every page that links it.

Link previews (X, Discord, Reddit) use `assets/og-home.png` and `cloudroll/og.png` (1200x630), named in each page's `og:image` tag. Remake them when a page's look or projects change.

## Licence

AGPL-3.0-or-later, Copyright (c) 2026 Marc @keasbeexd; see [LICENSE](LICENSE).
Earlier commits were published with no licence. Not covered: the fonts in
`assets/fonts` (Figtree, Fredoka, IBM Plex Mono, VT323) are under the SIL Open
Font License 1.1, and the sample photos in `cloudroll/demo` keep their own terms.
