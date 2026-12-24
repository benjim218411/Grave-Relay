# GRAVE RELAY — Website starter

This is the first responsive homepage build for GRAVE RELAY, using Astro.

## What is included
- Responsive homepage with the underground broadcast-network direction.
- Brand-led hero, radio mast emblem, featured transmission placeholder, four content frequencies, archive, publications, relics and contact/signup interest section.
- No paid services, database or backend required to preview the site.

## Run it locally
1. Install Node.js (LTS) from https://nodejs.org/
2. Extract this folder.
3. Open a terminal in the folder and run:

   ```bash
   npm install
   npm run dev
   ```

4. Open the local address shown in the terminal (usually http://localhost:4321).

To create the production build:

```bash
npm run build
```

The finished static website is written to `dist/`.

## Before publishing
- Replace `https://example.com` in `astro.config.mjs` with the real domain.
- Replace `contact@graverelay.com` with the confirmed email address.
- Replace the featured-transmission placeholder with the first documentary.
- Add real social links, privacy information and a working newsletter provider before collecting email addresses.
- The current email interest link opens the visitor's email app; it is not yet a mailing-list system.
- The visual file artwork and transmission graphics are CSS placeholders, not real case evidence.

## Planned next steps
1. Confirm and apply the final logo artwork.
2. Build reusable documentary and archive article templates.
3. Connect GitHub and deploy to Cloudflare Pages.
4. Add Pages CMS after the initial site is deployed and the content structure is settled.
