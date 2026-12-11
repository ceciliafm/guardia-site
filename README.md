# guardia-site

Landing site for Guardia at guardiahq.com: `index.html` and `legal.html`, with inline CSS and JS and no build step. Vercel deploys `main` to production.

## Temporary links to replace

- $249 buttons (3 places in `index.html`): currently `mailto:hello@guardiahq.com`. Replace with the live Stripe Payment Link.
- Waitlist button (`#waitlist`): currently a `mailto:` link, and the chosen add-ons go into the email body. Replace with the Tally form URL; the chosen add-ons are then appended as `?addons=...`.

## Content source (Notion)

Site copy is managed in Notion: [Guardia site content](https://app.notion.com/p/4335e114af1881eda8d9ff1080bc29a3) (page ID `4335e114af1881eda8d9ff1080bc29a3`).

- "Sync the site from Notion": fetch that page, diff it against `index.html`, show the changes, then apply them. Keep `llms.txt` in line with any copy change. Update the page's "Last synced" date afterwards.
- "Check the content comments": read the page's Notion comments and reply in each thread, or suggest a rewrite.
- Check the Inbox checklist at the bottom of the page on each sync.
