# Adila Syaherah — locked-design one-page site

This version **preserves the exact last-approved visual** as an image instead of rebuilding the artwork. The hero face, headline, composition and all decorative text therefore remain unchanged. Transparent link overlays make selected sections clickable.

## Publish through GitHub → Cloudflare Pages
1. Extract this ZIP; upload `index.html` to the root of your GitHub repository.
2. Cloudflare Pages: connect your GitHub repository, preset None, no build command, output directory `/`.
3. Test the `.pages.dev` address, then update your custom domain as appropriate.

## Update unconfirmed links
Edit the `LINKS` object near the bottom of `index.html`: `deloLinkedin` and `onsoi` currently show a clear placeholder; `learning` is Coming Soon. Confirm social links before publishing.

## Important trade-off
This is a pixel-faithful **image-backed** interactive site. The page visually matches the approved mockup and works as one HTML file, but the words and illustrations inside the artwork are NOT individually editable, and small screens horizontally scroll instead of reflowing the illustration. A fully responsive, text-editable recreation would require building components independently, with some unavoidable differences from the mockup. The accessible link list below the artwork stays readable on mobile.
