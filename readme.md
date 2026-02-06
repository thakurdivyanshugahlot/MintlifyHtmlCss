# Mintlify Landing — Local Copy

A small static landing page and stylesheet based on the Mintlify marketing homepage. This repo contains a single example page and its styling for experimentation and learning.

**Files**
- `page.html`: The landing page HTML. Open this file in a browser to view the page.
- `index.css`: Main stylesheet that styles the header, hero, CTAs, and footer.

**How to view**
- Open `page.html` directly in a browser, or serve the folder with a simple HTTP server for best results (recommended when testing external assets):

```powershell
python -m http.server 8000
# then open http://localhost:8000/page.html
```

**Highlights / Notes**
- The header (`.site-header`) is fixed and uses `backdrop-filter` to create a translucent blurred effect.
- The hero uses an absolute background element `.bg-image-hero` and a responsive `.hero-image` SVG.
- CTAs and pills are styled with rounded "pill" elements and the `.btn` classes (`.btn.ghost`, `.btn.primary`).
- The email form uses `.email-form` with an input and button styled to look like an inline pill.
- Many images are referenced via absolute/external URLs; if working offline, replace those `src` values with local files.

**Customization tips**
- Change the brand/logo: edit the image inside the `.logo` element in `page.html`.
- Adjust hero background: update the `background-image` in `.bg-image-hero` inside `index.css`.
- Colors: update `.btn.primary`, `.pill-badge`, and body colors in `index.css`.
- Improve accessibility: add descriptive `alt` attributes to images and associate a `<label>` with the email input.

**Known browser quirks**
- `backdrop-filter` may require vendor prefixes in some browsers (there is `-webkit-backdrop-filter` usage in the CSS). Test in Chromium-based browsers for best visuals.

**License / Use**
This project is only for learning purpose.

If you'd like, I can:
- add local placeholder assets and update image paths,
- improve accessibility (labels, ARIA attributes), or
- extract components into smaller HTML fragments. Tell me which next.
