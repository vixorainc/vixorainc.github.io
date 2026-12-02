# Website publication and legal content

## Publishing
The site is static GitHub Pages content from main. A normal approved main push may publish user-visible changes. The repository's GitHub Pages source, custom domain, HTTPS enforcement and branch protection must be verified in GitHub Settings; Markdown documentation cannot configure or prove them.

## Legal page model
Maintain company-level Privacy/Terms pages and separate product-level Privacy/Terms pages. Each app should link to its own product pages. The Tale Relay account deletion page is a separate public route and must stay aligned with the in-app/backend account-deletion flow.

Before changing a legal page:
1. Inspect the current app source and canonical technical documentation.
2. Verify SDKs, permissions, data flows, user-generated content, moderation, microphone/voice, advertising, notifications, account deletion and retention claims.
3. Distinguish actual implementation from planned features and future releases.
4. Obtain explicit owner approval; obtain legal review where required.
5. Check the app's Play Console privacy/Data Safety/trader fields separately.

## Trader readiness
Public Terms/Privacy pages do not complete Play Console trader verification. Verify current official Play Console requirements, account type, legal identity and required public contact fields. Never invent a legal name, registration, address, phone number or trader status. Publish personal/legal details only after explicit approval and verification.

## app-ads.txt
The root app-ads.txt lists seller/network authorization records. Treat it as a publisher control file. Never add/remove/modify entries based on guesswork, ad SDK presence or old account notes. Confirm exact seller relationship and publisher authorization before changing it. File presence does not prove public URL availability or authorization acceptance.
