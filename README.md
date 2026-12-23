# CertGate

Static landing page for **CertGate** — self-serve subcontractor, vendor, and carrier Certificate of Insurance (COI) compliance tracking and AP payment gate.

## Structure

- `index.html` — Self-contained static landing page with interactive compliance board preview, capabilities, pricing, FAQ, and founding-access request modal.
- `config.js` — Runtime configuration for form submission endpoint.
- `.nojekyll` — Ensures GitHub Pages serves static files directly.

## Query Parameters

- **Pricing tiers**
  - `?plan=a` (default): `$49 / $99 / $199` per month
  - `?plan=b`: `$79 / $149 / $249` per month
- **Preview toolbar**
  - `?preview=1`: Displays the top preview toolbar to switch pricing tiers (`plan=a` / `plan=b`), inspect locally saved test submissions, export them as JSON, or clear local test storage.

## Connecting Formspree

To send founding-access form submissions to Formspree (or any compatible JSON POST endpoint), edit `config.js` and set `formEndpoint`:

```js
window.CERTGATE_CONFIG = {
  formEndpoint: "https://formspree.io/f/xxxxxxxx"
};
```

When `formEndpoint` is blank, submissions are stored only in browser `localStorage` for local verification.
