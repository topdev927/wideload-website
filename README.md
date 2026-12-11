# Wideload website

The public one-page website for the Wideload app. Stripe needs it to activate Marvin's account
(it checks what is sold, the prices, the contact details and the Terms/Privacy links). It will also
be the support/marketing URL on the App Store and Google Play listings.

The whole site is `index.html` (no build step). Open it in a browser to preview it.

## Business information (single source of truth)

Keep this table current; when something changes, update it here **and** wherever "Used in" says.

| Item | Value | Status | Used in |
|---|---|---|---|
| App name | **Wideload** (full: "Wideload Heavy Haul/Oversize permit reader route builder") | decided by Marvin, Dec 9 2026 | site, app, stores, Stripe product |
| Store title (max 30 chars) | `Wideload: Heavy Haul Routes` (suggested) | waiting for Marvin | App Store, Google Play |
| Store subtitle | `Oversize permit reader & route builder` (suggested) | waiting for Marvin | App Store, Google Play |
| Legal owner | **Marvin Parramore** (sole proprietor) | decided, Dec 9 2026; ask whether "Wideload" is a registered DBA | site footer, `LEGAL_NAME` on the server |
| State | **Oklahoma** | decided | site, `LEGAL_STATE` on the server |
| Support email | *not given yet* (a separate Gmail, e.g. `…support@gmail.com`) | **missing** | site (`SUPPORT_EMAIL` in `index.html`), `CONTACT_EMAIL` on the server, Stripe public details, stores |
| Monthly price | **$9.99** | decided | site, Stripe |
| Yearly price | **$99.99** ("2 months free") | decided | site, Stripe |
| Free trial | **1 month** for new accounts | decided, built | site, app (`TRIAL_DAYS`) |
| Sales tax | **Stripe Tax** (added at checkout) | decided; accountant check advised | site, `STRIPE_TAX=1` |
| Market | United States only | decided | site, stores |
| Terms of Service | https://map-server-251z.onrender.com/terms | online; still says "Permit Route" | site footer, pricing |
| Privacy Policy | https://map-server-251z.onrender.com/privacy | online; still says "Permit Route" | site footer |
| Stripe account | "left lane" (Marvin's) | sandbox set up; live needs activation | — |
| Website address | *not hosted yet* (temporary address until a domain is bought) | **to do** | Stripe business website, stores |
| Domain | none; Marvin should not buy one until the name is final | waiting | — |

## Before publishing

1. Replace both `SUPPORT_EMAIL` placeholders in `index.html` with the real support address.
2. Rename "Permit Route" to "Wideload" on the server's `/terms` and `/privacy` pages, and set
   `LEGAL_NAME`, `CONTACT_EMAIL` and `LEGAL_STATE` on Render, so the linked pages match this site.
3. Host the folder on any static host with HTTPS (GitHub Pages, Netlify, Cloudflare Pages),
   then enter that address in Stripe: Settings → Business → Public details → Website.
