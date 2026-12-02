# Vixora website QA

## Structure and links
- Parse every HTML file; catch malformed nesting, missing tags, duplicate IDs and invalid attributes.
- Check every relative link and image/CSS reference from each page's directory.
- Check all product navigation, Privacy, Terms, Contact, Tale Relay delete-account and homepage return links.
- Confirm no route was renamed and no link points to a private repository.

## Responsive/accessibility
- Test mobile, tablet and desktop widths.
- Verify navigation and buttons work with keyboard only.
- Check semantic heading order, landmarks, descriptive link text and image alt text.
- Check visible focus, colour contrast, text scaling and touch target sizes.
- Confirm reduced-motion preferences are respected if animation is present.

## Privacy/security
- Keep the site static and dependency-light.
- Review any new script, tracker, embed, form or external request before publishing.
- Do not expose private data, credentials, API keys or personal/legal details.
- Check HTTPS links and no mixed content.

## Content verification
- Reconcile product status badges with live evidence.
- Compare product claims with current app source.
- Compare Privacy/Terms with actual SDKs, permissions and data flows.
- Verify contact email, product names, app IDs and support URLs.
- Validate app-ads.txt against approved publisher records.

## Deployment
After an approved change, verify the deployed public URL and redirects. A successful GitHub commit alone is not deployment proof. Record the commit, affected URLs and checks performed.
