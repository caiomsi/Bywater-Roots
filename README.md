# Bywater Roots Community Garden (concept)

A student concept website (DES 2630) for a community garden that does **not exist yet**,
proposed for Bywater Park, Cottonwood Heights, UT. Plain HTML, CSS and vanilla JS. No build step.

*Student concept project — not affiliated with Cottonwood Heights City or CHPRSA.*

## Preview

```
cd Bywater-Roots
python3 -m http.server 8731
# open http://localhost:8731
```

## Swapping in your photos

1. Drop your photo into `images/` using the filename shown in the placeholder (lowercase, hyphenated, compressed JPG).
2. Replace the placeholder `<div class="photo-ph ..." data-photo="...">...</div>` with an image, keeping the shape modifier:

```html
<img class="photo photo--wide" src="images/NAME.jpg" alt="Describe the photo" width="1600" height="900" loading="lazy">
```

Modifiers: `photo--wide` (16:9), `photo--square`, `photo--tall` (4:5), `photo--arch` (hero arch). Use the one matching the placeholder's `photo-ph--*` class.

## Photo placeholders

Every photo placeholder on the site:

Renderings are AI concept images made with Higgsfield by editing real photos of Bywater Park (originals in `images/renderings/source/`). Each one carries a visible "Concept rendering" tag (`.render-tag`).

| Page | Placeholder filename | Status |
|---|---|---|
| index.html (hero) | `images/home-hero-raised-beds.jpg` | Done: `images/renderings/rendering-raised-beds-lawn.jpg` |
| index.html (intro) | `images/home-intro-neighbors.jpg` | Done: `images/renderings/rendering-pollinator-strip.jpg` |
| about.html | `images/about-park-edge.jpg` | Done: real photo `images/renderings/source/before-lawn.jpg` (captioned as today) |
| about.html | (new) "From today to tomorrow" before/after grid | Done: all 6 renderings + their `source/before-*.jpg` photos, with lightbox |
| get-involved.html | `images/get-involved-raised-beds.jpg` | Done: `images/renderings/rendering-accessible-beds.jpg` |
| get-involved.html | `images/get-involved-build-day.jpg` | Done: `images/renderings/rendering-garden-overview.jpg` |
| donate.html | `images/donate-kids-plot.jpg` | Done: `images/renderings/rendering-kids-plot.jpg` |
| contact.html | `images/contact-map.jpg` | Done: Google Maps satellite view of Bywater Park (attribution in the caption; links to Google Maps) |
