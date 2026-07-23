# Webuzo Deployment

Status: architecture approved; domain creation, document-root creation, DNS,
SSL changes, staging, production deployment, and push remain separately
approval-gated.

## Verified current state

Read-only discovery on 2026-07-22 established:

| Surface | Verified state |
| --- | --- |
| Public hostname | `quireforge.jamesjennison.net` is approved but has no DNS record |
| Webuzo | Version 4.7.4; domain does not exist |
| Site server | Apache 2.4.68 on ports 80/443 |
| Webuzo panel | Its separate Nginx listener does not proxy project sites |
| Webuzo user | `jamesjen` |
| Proposed document root | `/home/jamesjen/quireforge.jamesjennison.net`; not created and must be confirmed by Webuzo |
| Origin certificate | Existing matching Let's Encrypt material, valid through 2026-10-17, but unattached to a domain and not yet accepted as renewable production coverage |
| Cloudflare | Active zone, Full (Strict), universal wildcard edge coverage, no QuireForge record |
| Cloudflare minimum TLS | TLS 1.0 zone setting; any zone-wide hardening requires separate cross-site approval |
| Backups | Scheduled Restic backup and maintenance units active |

No existing QuireForge content, document root, VirtualHost, DNS record, Pages
project, or application deployment can be overwritten by the first staging
operation.

## Build contract

- Source: reviewed private repository commit.
- Working location: outside every public document root.
- Node.js: compatible Node 22 release; discovery used 22.22.1.
- Package manager: pnpm 11.15.0 from the committed package-manager contract.
- Install: `pnpm install --frozen-lockfile`.
- Validation: repository validator, website check, lint, format, unit, build,
  artifact validation, Playwright, privacy scan, and artifact inspection.
- Build: `pnpm --filter @quireforge/website build`.
- Artifact: `apps/website/dist/` only.
- Manifest: commit, file count, byte count, and SHA-256 for every artifact file.

The artifact must not contain source trees, `.git`, `.env`, credentials, keys,
private documentation, dependency directories, logs, or source maps.

## Milestone 16B staging procedure

After separate approval:

1. Capture Webuzo, Apache, SSL, backup, ownership, and destination state.
2. Create only `quireforge.jamesjennison.net` through Webuzo under `jamesjen`
   with the proposed isolated document root.
3. Confirm the exact Webuzo-reported path before copying any artifact.
4. Confirm the path is empty or contains only the expected Webuzo placeholder.
5. Take a Restic snapshot covering Webuzo state, Apache configuration, SSL
   state, and any placeholder destination.
6. Build and validate the exact approved source commit outside public storage.
7. Stage the controlled artifact with `jamesjen:nobody` root ownership, regular
   files owned by `jamesjen`, directories non-world-writable, and no recursive
   broad permission operation.
8. Validate Apache syntax without editing a generated VirtualHost.
9. Test the exact hostname against the origin using a local resolver override;
   do not create public DNS yet.
10. Verify all routes, custom 404, canonical metadata, headers, HTTPS, deep
    links, query strings, assets, permissions, logs, and unaffected sites.
11. Preserve the pre-stage state and record an exact rollback command set.

The Webuzo-generated dormant `www` or mail aliases receive no Cloudflare DNS
records. The artifact permits only the approved QuireForge host and leaves
ACME validation paths under Webuzo control.

## Milestone 16C production procedure

After separate staging acceptance and production approval:

1. Revalidate the origin, certificate ownership and renewal, backup, artifact
   manifest, destination, rollback, and unaffected master/status/player sites.
2. Create one proxied Cloudflare DNS record for
   `quireforge.jamesjennison.net`, targeting the existing Webuzo origin without
   exposing a new service port.
3. Verify Full (Strict) TLS, canonical behavior, headers, every route, custom
   404, Cloudflare cache behavior, and the absence of edge script injection.
4. Run mobile and desktop Lighthouse, accessibility, responsive, and link
   checks against production.
5. Add HSTS to the site artifact only after HTTPS succeeds at both origin and
   edge, then repeat validation.
6. Take and verify a post-launch Restic snapshot.

No `www.quireforge.jamesjennison.net` record, analytics, GitHub integration,
scheduled build, persistent runtime, reverse proxy, database, or unrelated DNS
change is part of this plan.

## Rollback

Before first public DNS, rollback removes only the staged QuireForge artifact
and restores the recorded Webuzo placeholder/domain state under explicit
approval. After launch, application rollback atomically restores the retained
previous QuireForge document root, validates the exact hostname and unrelated
sites, and preserves the failed release for diagnosis. If the origin itself is
unusable, a separately approved Cloudflare rollback removes only the
QuireForge record; it does not alter the apex, mail, status, or other projects.

Target recovery time is under 15 minutes after a rollback decision, excluding
external DNS cache expiry when a DNS rollback is required.
