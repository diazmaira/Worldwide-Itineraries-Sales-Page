# Design system (tokens in `public/theme.css :root`)

- Palette: cream `#F7F1E7` (page), forest `#173F3A` (text), sage, terracotta, sand `#E9D8C2`, sand-soft `#F1E7D6`, ocean, muted. Fonts: Bricolage Grotesque (display) + DM Sans (body), Google Fonts.
- Radii: `--radius` 22, `--radius-sm` 14, `--radius-lg` 26 (itinerary cards). Shadows: `--shadow`, `--shadow-sm`, `--shadow-card`.
- Layout: `.wrap` (max `--wrap-max` 1200, side `--gutter` 20), section padding `--section-y`, headings `--h2-size`, shared `.eyebrow`.
- Breakpoints: phone <= 560, tablet <= 860/899, desktop >= 861/900. Test mobile 320–430 first; no horizontal scroll.

## Section rhythm
- Backgrounds alternate: hero photo → sand → cream → sand-soft → cream (FAQ) → sand → footer. Every section ends with a wave painted in the next section's colour (`--next`, `--wave`, mask on `::after`, height `--wave-h`). No other decorative waves (not inside cards).

## Home itinerary cards (`.it-card`)
- Structure (same for all 3): photo collage `.pc` (1 large + 3 small, straight bottom edge) → `.it-info` on cream (title, `.it-tags` labels) → flat footer `.it-bottom` in the card colour `--acc` with white reviews/stops/distance (`.it-meta`) and outlined circular arrow.
- Title colour `#19463E`. Labels, icons and separators use `--acc`. Footer text white.
- `--acc` per card (inline in `index.html`): North `#26807E`, Rural `#A9623F`, Windmills `#6B7A43`.
- Labels: ~14.5px on phones (14px <= 379px), 16px icons, wrap into rows (no separators); desktop 13px, wrapped too. `fit()`/`fitMeta()` in `index.html` size title and footer text.

## Itinerary page (`itinerary.html`)
- Theme per itinerary from `itineraries-data.js` `theme.color` (North `#269F9D`, Rural `#C2613F`, Windmills gold `#C9962B`) for numbers, icons, route tags. Different from the home `--acc` values (known inconsistency).
- Sections: header, key attributes, gallery, Overview, What you'll see, Estimated Budget (popup), What's included, Before you go, Recommended for, "Make it a bigger adventure" (wave on top).

## Cart / checkout
- Shared row component `WWI.itemEl`; drawer in `selection.js`; checkout shows total, optional discount code field, two consent checkboxes, Pay button.
