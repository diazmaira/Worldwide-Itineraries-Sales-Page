# Project status (as of 2026-12-05)

## Implemented
- Sales page, itinerary detail pages, checkout, My Itineraries drawer, success page, FAQ, contact form, legal pages, SEO files.
- Stripe Checkout + webhook + welcome email with private 30-day link; scheduled review email; resend-access; discount codes (Stripe promotion codes, 100% off supported).
- Rural Heart delivered as audio guide (`content/rural.html` + `public/media/rural/`).
- Flat home cards, section rhythm with waves, domain switch to fuerteventura-itineraries.com in code.

## Pending (owner-reported or visible in repo)
- Go-live: Stripe live keys + live webhook secret, Resend domain verified (owner reported done 2026-11-25), end-to-end real purchase test, Stripe Radar review, webhook failure alerts.
- Legal: placeholders `[Full legal name]`, `[NIF/NIE]`, `[Business address]`, `[Contact email]` in `public/legal/*.md`; texts still say "Worldwide Itineraries"; terms mention a downloadable PDF (only a web link is delivered); privacy mentions cookie preferences with no cookie policy page; Google Fonts loaded from Google.
- Content: real photos replacing placeholders (how-it-works, behind-every-itinerary, Rural/Windmills galleries); Windmills real content (no stops/distance); `public/media/north` and `windmills` hold only READMEs.
- Sample ratings from `SHOW_SAMPLE_FOR_ALL = true` in `public/demo-reviews.js` are placeholders.
- Undecided: access duration (code uses 30 days), multi-language site.

## Known issues
- Home card colours differ from itinerary page theme colours.
- Files in `public/media` are reachable by anyone who knows the exact URL.
- Unused `public/images/waves/wave-*.webp` still in the repo.
