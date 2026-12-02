# Vixora website — architecture

## Publishing model
Static GitHub Pages repository on main. No application backend, user database, authentication or payment processing is present in this repository. GitHub Pages configuration and HTTPS enforcement are controlled in repository settings and have not been independently verified during this audit.

## Page structure
- Root: index.html, privacy.html, terms.html, contact.html.
- Pocket Ray: quick-light/index.html, privacy.html, terms.html.
- Huenara: color-haven/index.html, privacy.html, terms.html.
- RemoNook Smart: remora/index.html, privacy.html, terms.html.
- Tiny Sway: tiny-sway/index.html, privacy.html, terms.html.
- Tale Relay: tale-relay/index.html, privacy.html, terms.html, delete-account.html.
- Publisher authorization: root app-ads.txt.

## Styling/assets
- Most root and product pages use the root style.css.
- Huenara also has a product-local color-haven/style.css.
- Shared Vixora logo/mark assets are referenced from the assets directory.
- Product subpages use relative links to the root homepage/contact and local privacy/terms pages.
- app-ads.txt is a plain-text publisher authorization file, not website copy.

## Change flow
1. Confirm the requested public scope and owner approval.
2. Inspect the target page, shared CSS and every inbound/outbound link.
3. Verify the relevant app feature/SDK and legal claim against current private source.
4. Make the smallest change; do not silently edit Terms, Privacy, trader details, brand claims or publisher records.
5. Validate HTML structure, links, responsive layout, accessibility and public URL after deployment.
6. Record significant site changes and refresh this status/next tasks.

## External dependencies
GitHub Pages hosts the static files. External links include Google Play, support email and product legal/contact pages. No runtime dependency/build pipeline is recorded in the current repository inventory.
