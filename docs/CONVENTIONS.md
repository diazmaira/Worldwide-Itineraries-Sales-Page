# Conventions

- ES modules everywhere (`"type": "module"`). No build tools, no framework, no TypeScript.
- API files: one handler per file `api/<name>.js`; files starting with `_` are shared helpers (not routes).
- Server never trusts browser prices or ids: validate against `PRODUCTS` (`Object.hasOwn`).
- Rate limits via `makeLimiter`/`clientIp` (`api/_mail.js`); responses that could leak existence (e.g. resend-access) are always identical.
- Comments explain why, in plain English; helper files start with a short header comment.
- Front end: vanilla JS in inline `<script>` blocks or small files in `public/`; shared cart code in `selection.js` (`WWI.*`). Wrap localStorage access in try/catch.
- Styles: tokens in `:root` of `public/theme.css`; page-specific CSS inline in that page. Reuse existing classes before adding new ones.
- Data-driven pages: add/edit fields in `itineraries-data.js`; empty fields are simply not shown.
- Git: branch from `origin/main`, one PR per change, commit message ends with the attribution lines the harness specifies.
- Copy language: English on the site; owner chats in Spanish or English.
