# Homemade Arcade

A page for a family's homemade web apps, behind a PIN. GitHub Pages serves it at https://yshi41.github.io/arcade/.

`index.html` is only the PIN screen, with no build step. The page with the apps is kept by a small Cloudflare Worker, `arcade-lock`, which checks the PIN and hands the page over. Its code is not in this repository. `og.png` is the picture shown when the link is shared.

## Versions

The number is in the footer. A fix or a small improvement adds 0.1 and a major feature moves to the next whole number. Each change adds a line here.

- 1.2 (Dec 29, 2026): the page opens with a PIN.
- 1.1 (Dec 29, 2026): Video Shelf has its link.
- 1.0 (Dec 29, 2026): first release.
