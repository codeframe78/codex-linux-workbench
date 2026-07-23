# Milestone 16A: Private-Safe Website Reconciliation

- Status: Complete locally
- Date: 2026-07-22
- Base commit: `f99c0781c0ee48cec744be8beb7665a8e81dc4c5`
- Branch: `feat/milestone-16a-private-safe-website`
- Production changes: None

## Outcome

The existing QuireForge Astro website and original visual identity were reused
rather than replaced. All established routes now support a public project site
while the source repository, detailed milestones, issues, contribution system,
and development activity remain private and unlinked.

The unimplemented Cloudflare Pages origin plan is superseded by a static Webuzo
origin architecture. Cloudflare remains authoritative DNS and the proxied
TLS/cache edge. No provider setting, Webuzo domain, document root, certificate,
DNS record, public hostname, production file, repository setting, or GitHub
remote changed during this milestone.

## Read-only hosting evidence

- Webuzo 4.7.4 manages the production server.
- Apache 2.4.68 serves public sites directly on ports 80 and 443.
- The separate Webuzo Nginx listener does not proxy project sites.
- `jamesjen` is the intended site user.
- Webuzo reports that `quireforge.jamesjennison.net` does not exist.
- No QuireForge document root, VirtualHost, public DNS record, or deployed
  content exists.
- Webuzo retains matching Let's Encrypt certificate material valid through
  2026-10-17, but it is unattached to a domain and is not yet accepted as
  renewable production coverage.
- Cloudflare Full (Strict) and universal wildcard edge coverage are active.
- Cloudflare's zone-wide minimum remains TLS 1.0; changing it could affect
  every proxied hostname and is outside this milestone.
- Scheduled Restic backup and maintenance units are active.

## Website changes

- Removed the obsolete public repository URL and every source, issue, release,
  contribution, and repository-documentation link.
- Reframed detailed internal milestones as a high-level public roadmap.
- Retained all Home, product, availability, documentation, security,
  development, FAQ, troubleshooting, and About routes.
- Converted `/contributing/` into an honest private-development boundary rather
  than deleting an established URL.
- Added master-site, project-directory, status, and contact navigation.
- Preserved the original typography, palette, brand, layout, light/dark themes,
  reduced-motion behavior, and responsive design.
- Replaced the Cloudflare Pages `_headers` file with a domain-scoped Apache
  `.htaccess` suitable for the future Webuzo document root.
- Added artifact checks for private-source markers, disallowed deployment
  files, exact public hosts, canonical metadata, and Apache directives.
- Corrected the desktop brand link's accessible name so its visible label and
  programmatic name agree.

## Architecture and rollback

[ADR 0024](DECISIONS/0024-webuzo-static-website-hosting.md) is now the
authoritative hosting decision. [Webuzo Deployment](WEBUZO-DEPLOYMENT.md)
records the exact approval-gated staging, production, backup, validation, and
rollback sequence.

Milestone 16A rollback is a Git revert of the milestone commit. Because there
is no live QuireForge domain or deployment, application rollback does not touch
Webuzo, Cloudflare, DNS, SSL, or another website.

## Validation evidence

- Dependency installation completed from the frozen lockfile using pnpm
  11.15.0.
- Repository validator passed, including required-file, link, identity,
  encoding, and secret-pattern checks.
- Complete `pnpm validate` passed:
  - Astro and TypeScript checks: no errors, warnings, or hints;
  - ESLint and Prettier checks passed;
  - website unit tests: 5 passed;
  - desktop frontend unit tests: 118 passed across 20 files;
  - website and desktop production builds passed;
  - Cargo check passed;
  - Clippy passed with warnings denied; and
  - native Rust tests: 143 passed, 3 explicitly manual tests ignored.
- Artifact validation passed for 15 generated HTML pages.
- Playwright passed 6 browser checks across desktop and mobile configurations.
- Every one of the 14 public routes passed axe in both configurations with no
  automatically detectable violations.
- Visual review passed at 390-pixel mobile and 1440-pixel desktop widths for
  Home and the private-development page.
- Lighthouse mobile: Performance 100, Accessibility 100, Best Practices 100,
  SEO 100.
- Lighthouse desktop: Performance 100, Accessibility 100, Best Practices 100,
  SEO 100.
- Approved external destinations on the master site and status site returned
  HTTP 200.
- Public DNS for `quireforge.jamesjennison.net` remains absent as required.

## Artifact

The final static artifact contains 26 files totaling 257,501 bytes. Its sorted
per-file SHA-256 manifest checksum is
`fbf8a0dcbe9b58bfcdb1401434c34009f879ea1e10a97eafbdba7b57809261db`.

It contains no `.env`, Git metadata,
credentials, private keys, PEM files, source maps, dependency tree, private
documentation, or internal deployment log. Only these external hosts appear in
generated public content:

- `quireforge.jamesjennison.net`;
- `jamesjennison.net`; and
- `status.jamesjennison.net`.

The artifact is reproducible from the reviewed source commit and is not
committed or deployed by this milestone.

## Remaining approval gates

Milestone 16B must receive separate approval before creating the Webuzo
subdomain or document root, relying on or changing the origin certificate,
taking a staging backup, or deploying to origin-only staging. Milestone 16C
must receive separate approval before creating Cloudflare DNS, enabling the
public hostname, adding HSTS, or deploying to production. Push and pull-request
creation also remain unapproved.
