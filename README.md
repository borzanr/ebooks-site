# ebooks-site

Single link-in-bio page listing Borzanti's interactive books for Android
(*Frankenstein: Interactive Book*, coming soon; *Edgar Allan Poe: Horror Tales*; *Dracula*), served by GitHub Pages at
**<https://ebooks.borzanti.com>**.

## Links to use

- TikTok bio: `https://ebooks.borzanti.com/?src=tiktok`
- Other sources: `?src=instagram`, `?src=youtube`, and so on. The value becomes
  `utm_source` on the Google Play link, with `utm_medium=bio`. Without `?src=`, the page
  uses `utm_source=ebooks&utm_medium=web`.
- `?lang=pt` or `?lang=en` force the language; otherwise the page follows the phone's language.

## Maintenance

The newest release goes on top with the NEW badge; a book that is not out yet gets the COMING SOON badge and links to its own site instead of Google Play (no `data-app`). To add a book, copy one
`<a class="book">` block in `index.html`.

## Publishing

Static HTML, no build step. GitHub Pages serves the `main` branch root; the custom
domain comes from `CNAME`.

## Related

- [frankenstein-site](https://github.com/borzanr/frankenstein-site)
- [Poe](https://github.com/borzanr/Poe) · [poe-site](https://github.com/borzanr/poe-site)
- [Dracula](https://github.com/borzanr/Dracula) · [dracula-site](https://github.com/borzanr/dracula-site)

---

© 2026 Rafael Borzan. All rights reserved.
