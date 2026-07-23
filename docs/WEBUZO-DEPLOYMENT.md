# Webuzo Deployment

Status: origin-only staging and trusted origin TLS verified; public DNS,
Cloudflare activation, production acceptance, and push remain separately
approval-gated.

## Verified origin-staging state

Read-only discovery on 2026-07-22 established:

| Surface | Verified state |
| --- | --- |
| Public hostname | `quireforge.jamesjennison.net` is approved but has no Cloudflare DNS record |
| Webuzo | Version 4.7.4; approved subdomain exists under `jamesjen` |
| Site server | Apache 2.4.68 on ports 80/443 |
| Webuzo panel | Its separate Nginx listener does not proxy project sites |
| Webuzo user | `jamesjen` |
| Document root | `/home/jamesjen/quireforge.jamesjennison.net`; Webuzo-confirmed and isolated |
| Origin artifact | 26-file Astro static build deployed from the approved source commit |
| Origin certificate | Prior valid certificate, chain, and matching key recovered from encrypted backup and installed through Webuzo after separate approval; trusted hostname validation passes and coverage remains valid through 2026-10-17 |
| Cloudflare | Active zone, Full (Strict), universal wildcard edge coverage, no QuireForge record |
| Cloudflare minimum TLS | TLS 1.0 zone setting; any zone-wide hardening requires separate cross-site approval |
| Backups | Scheduled Restic units active; pre-change, pre-deploy, post-deploy, pre-TLS-repair, and post-TLS-repair snapshots verified, including successful certificate/artifact restores and full repository checks |

There is still no public QuireForge deployment. Cloudflare has no record for the
hostname. Certificate validity and renewal behavior must be revalidated before
Full (Strict) production activation.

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

## Completed Milestone 16B staging procedure

After separate approval, Milestone 16B:

1. captured Webuzo, Apache, SSL, backup, ownership, and destination state;
2. reconciled only the approved stale local QuireForge DNS records through the
   supported Webuzo API;
3. created only `quireforge.jamesjennison.net` under `jamesjen` and corrected
   Webuzo's home-relative path interpretation through its supported domain-edit
   action;
4. confirmed the exact empty Webuzo-reported destination before artifact
   promotion;
5. created pre-deployment and post-deployment Restic snapshots;
6. rebuilt and validated the exact approved source commit outside public
   storage;
7. staged and promoted only the controlled static artifact with explicit safe
   ownership and permissions;
8. validated Apache syntax without editing a generated VirtualHost;
9. tested the hostname against the origin using a local resolver override with
   no public DNS; and
10. verified routes, custom 404, canonical metadata, headers, redirects, deep
    links, query strings, artifact integrity, permissions, restore, and
    unaffected public sites.

[Milestone 16B](MILESTONE_16B_ORIGIN_STAGING.md) records the deployment,
self-signed certificate side effect, separately approved Webuzo repair, and
trusted origin validation.

The Webuzo-generated dormant `www` or mail aliases receive no Cloudflare DNS
records. The artifact permits only the approved QuireForge host and leaves
ACME validation paths under Webuzo control.

## Milestone 16C production procedure

After separate staging acceptance and production approval:

1. Revalidate the installed certificate's hostname coverage, remaining
   validity, ownership, and renewal behavior, plus backup, artifact manifest,
   destination, rollback, and unaffected master/status/player sites. Any new
   issuance, replacement, renewal, or revocation remains separately
   approval-gated.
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
