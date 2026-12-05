# Architecture

## Stack
- Static site in `public/` (HTML, `theme.css`, vanilla JS, no build step) + Vercel serverless functions in `api/` (Node >= 20, ESM). `vercel.json`: `outputDirectory: public`; `api/view.js` bundles `content/**`.
- Only dependency: `stripe`. Email via Resend REST (`api/_mail.js`, `api/_email.js`). No database.
- Hosting: Vercel, deploys from `main` of GitHub `diazmaira/Worldwide-Itineraries-Sales-Page`. Domain: fuerteventura-itineraries.com.

## Products
- Prices: `api/_products.js` (cents, server is the authority). Display data (names, photos, tags, theme, budget, gallery): `public/itineraries-data.js` (`window.WWI_ITEMS`). Ids: `north`, `rural`, `windmills`.

## Purchase flow
1. `checkout.html` (+ `selection.js`: cart in localStorage `wwi.selection.v1`) → `POST /api/create-checkout-session` with ids, consent, optional discount code → Stripe Checkout.
2. Stripe → `POST /api/webhook` (`checkout.session.completed`, `checkout.session.async_payment_succeeded`; paid check in `_discount.js isPaid`) → welcome email with link `/api/view?token=…`; review email scheduled (`REVIEW_DELAY_DAYS`, default 7).
3. `success.html` polls `/api/session-status`.
4. `/api/view`: validates the HMAC token (`_token.js`, 30 days, `TOKEN_SECRET`, no DB), serves `content/<id>.html` with `withMediaPaths` (bare file names in `src` → `/media/<id>/…`).
5. `resend-access.html` → `/api/resend-access` (rebuilds links from Stripe sessions; rate-limited). `/api/contact` → `CONTACT_TO`.

## Discount codes
- Stripe promotion codes (not in the repo). `/api/check-code` shows the discount; `create-checkout-session` re-validates and passes `discounts` to Stripe. Live and test modes have separate codes.

## Consent / legal
- `api/_consent.js`: two checkboxes, stored in Stripe metadata. `TERMS_VERSION`/`PRIVACY_VERSION` must equal "Last updated" in `public/legal/*.md` (a test checks it). Legal texts: `public/legal/*.md`, rendered by `legal-page.js`.

## Content and media
- Itinerary HTML: `content/<id>.html` (template `_template.html`). Photos/audio: `public/media/<id>/` (see its README). Rural uses `public/media/rural/*.mp3|jpg`.

## Env vars (see `.env.example`)
`STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `SITE_URL`, `TOKEN_SECRET`, `RESEND_API_KEY`, `EMAIL_FROM`, `REPLY_TO`, `REVIEW_URL`, `REVIEW_DELAY_DAYS`, `CONTACT_TO`. Secrets live only in Vercel.

## Tests
- `tests/*.test.mjs` (`node --test`), Stripe faked in `tests/helpers/`. Run only when asked.
