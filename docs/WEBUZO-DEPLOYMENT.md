# Webuzo Deployment

Status: production active through Webuzo and one proxied Cloudflare record;
canonical-only Automatic SSL enrollment is active, while push remains
separately approval-gated.

## Verified origin-staging state

Read-only discovery on 2026-07-22 established:

| Surface | Verified state |
| --- | --- |
| Public hostname | `https://quireforge.jamesjennison.net`; one proxied Cloudflare A record |
| Webuzo | Version 4.7.4; approved subdomain exists under `jamesjen` |
| Site server | Apache 2.4.68 on ports 80/443 |
| Webuzo panel | Its separate Nginx listener does not proxy project sites |
| Webuzo user | `jamesjen` |
| Document root | `/home/jamesjen/quireforge.jamesjennison.net`; Webuzo-confirmed and isolated |
| Origin artifact | 26-file HSTS-enabled Astro static build deployed from the approved source |
| Origin certificate | Webuzo-managed Let's Encrypt certificate for only the canonical hostname; trusted validation passes and coverage remains valid through 2026-10-21 |
| Cloudflare | Active zone, one proxied QuireForge record, Full (Strict), Always Use HTTPS, universal wildcard edge coverage |
| Cloudflare minimum TLS | TLS 1.0 zone setting; any zone-wide hardening requires separate cross-site approval |
| Backups | Scheduled Restic units active; staging, TLS-repair, pre-launch, and production checkpoints verified through certificate/artifact restores and full repository checks |

The public site is active. The canonical hostname has a matching Webuzo ACME
directory, a registered 2026-09-20 next-renewal time, and the existing daily
Webuzo renewal job. Milestone 16D verified pre/post-enrollment backups without
adding DNS aliases or changing Cloudflare.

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

## Completed Milestone 16C production procedure

After separate staging acceptance and production approval, Milestone 16C:

1. revalidated certificate coverage, remaining validity, backup, artifact,
   destination, rollback, and unaffected sites;
2. created one proxied Cloudflare record for the canonical hostname;
3. verified Full (Strict), redirects, routes, custom 404, headers, caching, and
   unchanged HTML at the edge;
4. added scoped HSTS only after origin and edge HTTPS passed;
5. achieved 100/100/100/100 Lighthouse scores on mobile and desktop;
6. passed live desktop/mobile overflow and axe checks on all 14 routes; and
7. restored and verified the post-launch artifact and certificate from Restic.

[Milestone 16C](MILESTONE_16C_PRODUCTION_ACTIVATION.md) records the production
evidence. [Milestone 16D](MILESTONE_16D_AUTOMATIC_SSL.md) records the completed
Automatic SSL enrollment and renewal validation.

No `www.quireforge.jamesjennison.net` record, analytics, GitHub integration,
scheduled build, persistent runtime, reverse proxy, database, or unrelated DNS
change is part of this plan.

## Rollback

After launch, application rollback atomically restores the retained previous
QuireForge artifact, validates the exact hostname and unrelated sites, and
preserves the failed release for diagnosis. If the origin is unusable, the
Cloudflare rollback uniquely re-resolves and removes only the QuireForge
record; it does not alter the apex, mail, status, or other projects.

Target recovery time is under 15 minutes after a rollback decision, excluding
external DNS cache expiry when a DNS rollback is required.
