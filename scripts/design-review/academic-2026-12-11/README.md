# Academic site refinements, December 11, 2026

Review the [homepage](desktop-light-home.png), [mobile homepage](mobile-light-home.png),
[dark homepage](desktop-dark-home.png), [projects](desktop-light-open-source.png),
[publications](mobile-light-publications.png), [writing](mobile-light-posts.png),
[CV](desktop-light-cv.png) and [scrolled comparison table](mobile-dark-benchmark.png).
The source and review notes for the editorial decisions are in
[the editorial record](../../editorial-review/academic-2026-12-11.md).

## Verification

- Built the unchanged tree at 0c789b2c9bb0e49e239b71948130e12cc99c8010 before editing.
  The temporary snapshot in `/private/tmp/academic-0c789b2/` contains the sources, SHA-256
  manifest, Castle hashes and CI-config output. The branch adds /cv/ and preserves all
  43 prior HTML routes. No old section IDs were lost.
- Built with both the CI and production configurations. The checker output matches the
  saved baseline byte for byte. All 33 JSON-LD blocks parsed in each build. Checked each
  demo script against its article. All ten posts have distinct social images, and the
  ten post metadata checks and 103 demo checks passed. CSS braces match.
- The Castle checker in shared UI mode preserved source, seven assets, article, metadata
  and 20 entries across 12 files. Ten checker regression tests passed. The four Castle
  screenshots matched the baseline at each viewport and theme.
- In headless Chrome, served the local files through intercepted browser requests. Checked
  the seven indexable non-post pages and ten posts at 1280 and 390 CSS pixels in light and
  dark mode and 320 pixels in light mode with scripts disabled. Checked navigation visibility,
  layout width, table rendering, demo visibility and browser exceptions. Verified the pinned
  dataset cells after horizontal scrolling at 390px. External media were blocked during these
  tests. Mobile captures use browser emulation. No physical device or Safari test.
- Printed the HTML CV using the public origin mapped to the local build, US Letter with
  0.6 inch vertical and 0.7 inch horizontal margins, no browser headers or footers. Inspected
  the two rendered pages and checked the PDF links for local test hosts.
- Compared all four rendered tables, code, MathML, image sources and external article
  links with the baseline. The tables differ only in formatting whitespace between tags.
- GitHub reported the Link Check workflow disabled for inactivity. A local HTTP check of
  73 external destinations returned 66 HTTP 200s, four IEEE 202s, two 403s (ACM and
  MarkTechPost) and a timeout (Analytics Drift). All eight LinkedIn checks passed.
  Crossref confirmed all six DOI records, including titles and pages for the four new
  links. Lychee now checks IEEE and ACM DOIs there. The two older press links matched
  indexed articles, but the live HTTP check could not confirm them.

## Maintenance

Use the regular generated-site checker for JSON-LD, demo root/script pairing and table
rendering. It now covers these checks in both CI workflows. Prior review directories are
historical records. The production website has no additional runtime or build dependencies.

The social previews were typeset in Chrome at 1200 by 630 using the vendored Inter and
Source Serif 4 faces and existing photographs, diagrams and plots. No figures were redrawn.
The original preview files remain at their old paths for existing shares.
