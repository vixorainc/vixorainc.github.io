# Vixora website — current status (2026-12-02)

## Repository
- Main branch, static HTML/CSS and assets.
- Five product landing pages and their product-specific Privacy/Terms pages exist.
- Root company Privacy/Terms and Contact pages exist.
- Tale Relay public account-deletion page exists.
- app-ads.txt exists and contains a large reseller list plus Yango Ads/Yandex direct entries.
- No build workflow or automated site test was found in the inspected repository inventory.

## Observed content risks
- Homepage portfolio labels currently state Pocket Ray Published, Huenara Closed test complete, and RemoNook/Tiny Sway/Tale Relay In development. These are public claims and have not been reconciled against live Play Console state in this audit.
- Homepage HTML contains a possible malformed section opening near the About section (the id attribute appears not to be closed before the child div). Validate with an HTML parser before making a code fix.
- Product landing pages and legal pages exist in Git, but public HTTP availability and GitHub Pages deployment state were not independently verified.
- app-ads.txt publisher/network entries were inspected as present; current publisher account authorization and network eligibility were not verified.
- Legal claims were not edited as part of this documentation migration.

## Evidence boundaries
This status describes repository source inspected on 2026-12-02. It does not certify public deployment, legal compliance, trader declaration, Google Play fields, app-ads.txt authorization or live product status.
