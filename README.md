# sendwerk-site

Static landing page for Sendwerk, published with GitHub Pages.

The layout follows the calm, full bleed hero with a single white upload card
that SwissTransfer uses: one clear action, a small set of reassuring points,
then long form sections. The mountains are an SVG drawn for this page, not a
photo, so there is no licence question and no image request.

Two files, `index.html` (German, default) and `en/index.html` (English), plus a
bilingual `404.html`. The language switch in the header and the footer links
between them, and both carry `hreflang` alternates. No build step, no external
assets, no web fonts, no tracking, no cookies. Edit the text, push, done.

The numbers on the page come from the test instance and were measured, not
estimated: 100 parallel downloads of a 20 MB file peaked at 18 MB resident
memory, the release binary is 10 MB, idle memory is 6 MB.
