# guardia-site

Landing site for Guardia at guardiahq.com: `index.html` and `legal.html`, with inline CSS and JS and no build step. Vercel deploys `main` to production.

## Temporary links to replace

- $249 buttons (3 places in `index.html`): currently `mailto:hello@guardiahq.com`. Replace with the live Stripe Payment Link.
- Waitlist button (`#waitlist`): currently a `mailto:` link, and the chosen add-ons go into the email body. Replace with the Tally form URL; the chosen add-ons are then appended as `?addons=...`.
