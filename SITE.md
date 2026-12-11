# Vixora website — site-specific operating context

## Identity and boundaries

- Publisher/site brand: **Vixora** (public trading/publisher display brand; do not imply a separately verified legal entity).
- Public site: https://vixorainc.github.io/
- Public repository: `vixorainc/vixorainc.github.io`.
- Technology: static GitHub Pages HTML/CSS and static assets, published from the configured default branch.
- Shared company/engineering policy: private [vixora](https://github.com/vixorainc/vixora), with [COMPANY.md](https://github.com/vixorainc/vixora/blob/main/projects/app-center/coding-standards/COMPANY.md), [PROJECT.md](https://github.com/vixorainc/vixora/blob/main/projects/app-center/coding-standards/PROJECT.md) and [AGENTS.md](https://github.com/vixorainc/vixora/blob/main/projects/app-center/coding-standards/AGENTS.md).
- Website changes belong in a separate, approved website workflow. Do not modify app repos, Play settings, signing or monetization from this website repository.
- Keep personal legal identities, residential addresses, private trader documents, API tokens and credentials out of commits unless particular public disclosures are explicitly approved and legally verified.

## Public page inventory

| Page | Repository path |
|---|---|
| Home | `index.html` |
| Company terms center | `terms.html` |
| Company privacy center | `privacy.html` |
| Public support/contact | `contact.html` |
| Pocket Ray | `quick-light/index.html`, `quick-light/privacy.html`, `quick-light/terms.html` |
| Huenara | `color-haven/index.html`, `color-haven/privacy.html`, `color-haven/terms.html` |
| RemoNook Smart | `remora/index.html`, `remora/privacy.html`, `remora/terms.html` |
| Tiny Sway | `tiny-sway/index.html`, `tiny-sway/privacy.html`, `tiny-sway/terms.html` |
| Tale Relay | `tale-relay/index.html`, `tale-relay/privacy.html`, `tale-relay/terms.html`, `tale-relay/delete-account.html` |
| Advertising authorization | `app-ads.txt` (change only for approved, eligible advertising network) |

## Website and Google Play trader readiness

Each app should use its **own** product Terms and Privacy links, not only the generic company centers. The Play Console trader declaration is separate from publishing Terms pages. Source files exist for all five, but **do not claim public HTTP availability, Play submission, legal-trader verification or compliance without evidence**.

Before trader declaration, check the current official Play Console requirements and:
- Align the developer's verified legal identity, account type, trader declaration and public contact fields with Play Console; never invent or publish a personal address/phone.
- Verify every Terms URL returns a public, accessible page and is entered on the correct app's Play Console trader/Terms field.
- Check product scope, user-generated content permissions, support/contact, privacy/SDK claims, consumer rights and pricing disclosures against **current app builds**.
- Confirm the user has approved any public legal/trader information before altering site pages; Google Play may separately display address/telephone depending on account type.
- Test in-app Settings legal links, including the account-deletion path where applicable.
- Keep release dates and portfolio statuses truthful and up to date; do not report a beta as fully approved.

## Maintenance

- Make only narrow changes with link checks and responsive/accessibility smoke checks.
- User-visible site changes can publish automatically via GitHub Pages. Never silently change legal claims, website contact information, public branding or advertising statements.
- For significant site features/fixes use dated, site-specific `docs/changes/` notes as appropriate; reusable change-note instructions live only in private standards.
- PRs optional; no PR template files.

## Canonical documentation (2026-12-02)

This file remains the site-specific scope and public legal checklist. The universal project record is now:
- PROJECT_CONTEXT.md
- ARCHITECTURE.md
- DECISIONS.md
- CURRENT_STATUS.md
- NEXT_TASKS.md
- docs/operations/PUBLICATION_AND_LEGAL.md
- docs/quality/SITE_QA.md

The local AGENTS.md is only an optional compatibility pointer. Shared, AI-agent-independent standards are in private vixorainc/vixora/projects/app-center/coding-standards/DOCUMENTATION_STANDARD.md and WORKING_GUIDE.md. Do not add a website build-time dependency on that private repository.

The current repository audit noted a possible malformed About-section opening tag in index.html. Validate with an HTML parser and correct only in a separately approved website code change. Product status labels, public URLs, legal claims and app-ads.txt authorization still require external verification.
