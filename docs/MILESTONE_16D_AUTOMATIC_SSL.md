# Milestone 16D: Automatic SSL Enrollment

- Status: Complete
- Date: 2026-07-22
- Hostname: `quireforge.jamesjennison.net`
- Scope: Webuzo-managed origin certificate and renewal enrollment only

## Objective

Replace the manually installed, trusted origin certificate with a
Webuzo-managed Let's Encrypt certificate for the single approved QuireForge
hostname, then verify that Webuzo retains enough ACME state to renew it through
the server's existing daily renewal job.

No DNS, Cloudflare, document-root, application, web-server, alias, mail,
analytics, source-publication, or unrelated certificate change was authorized.

## Pre-enrollment safeguards

Read-only checks reconfirmed:

- Webuzo 4.7.4 owns the subdomain as user `jamesjen`;
- the isolated document root remains
  `/home/jamesjen/quireforge.jamesjennison.net`;
- Apache 2.4 syntax passes;
- exactly one proxied Cloudflare A record exists for the canonical hostname;
- Cloudflare remains in Full (Strict) mode;
- public and direct-origin TLS validation pass;
- the prior origin certificate remained valid through 2026-10-17;
- no QuireForge ACME directory existed before enrollment;
- the existing daily Webuzo renewal job was present;
- Webuzo-owned challenge routing excludes `.well-known` from application
  redirects and restrictions; and
- the Webuzo Restic backup timer was enabled and active.

A fresh pre-enrollment Restic checkpoint completed successfully. Its coverage
includes Webuzo certificate/configuration state and the `jamesjen` ACME
directory.

## Supported Webuzo operation

The owner explicitly approved Automatic SSL enrollment. Webuzo's supported
domain-scoped Let's Encrypt operation was used:

```text
webuzo --lets_encrypt --action=install --domain=quireforge.jamesjennison.net
```

Webuzo verified port 80 and its temporary HTTP challenge, excluded the dormant
`www` and mail aliases after their validation failed, requested a single-domain
certificate, installed it into the Webuzo-managed virtual host, and removed the
temporary challenge file. No Webuzo-generated virtual-host file was edited.

## Result

The installed origin certificate:

- has `quireforge.jamesjennison.net` as its only subject alternative name;
- is issued by Let's Encrypt;
- is valid from 2026-07-23 through 2026-10-21;
- passes trusted direct-origin hostname verification; and
- is served successfully through Cloudflare Full (Strict).

Webuzo created the matching canonical-domain ACME directory. Its recorded next
renewal time is 2026-09-20, and the existing daily Webuzo `renew_all` job remains
present. No `www`, mail, wildcard, or other DNS record was created.

## Validation

Post-enrollment checks confirmed:

- the public QuireForge site returns HTTP 200 with trusted edge TLS;
- direct-origin verification returns `0 (ok)`;
- HSTS and the reviewed content security policy remain active;
- Cloudflare still reports exactly one proxied QuireForge record;
- Cloudflare remains in Full (Strict) mode;
- Apache syntax passes;
- the temporary ACME challenge directory contains no leftover files;
- the master apex, canonical `www` redirect, and public status site remain
  healthy; and
- no persistent application process was introduced.

## Backup and rollback

A post-enrollment Restic checkpoint completed successfully and contains the
new QuireForge ACME state. A repository data-subset integrity check passed.

If a certificate regression is discovered, the rollback procedure is:

1. keep the public Cloudflare record and application artifact unchanged;
2. recover the pre-enrollment Webuzo certificate/configuration state and
   `jamesjen` ACME state from the verified Restic checkpoint;
3. restore the prior trusted certificate through Webuzo's supported certificate
   installation path;
4. validate Apache syntax before a graceful Webuzo-managed reload; and
5. repeat direct-origin, Full (Strict), public route, and unrelated-site checks.

Certificate revocation, manual deletion of Webuzo ACME state, or changes to
other hostnames require separate approval. Estimated rollback execution time is
under 15 minutes after a rollback decision.

## Remaining approval gates

Automatic origin renewal is now configured. These operations remain separate:

- changing Cloudflare's zone-wide minimum TLS version;
- adding a `www`, mail, wildcard, or other QuireForge DNS record;
- changing Webuzo's selected certificate authority;
- revoking or manually replacing the certificate;
- pushing the branch or opening a pull request; and
- publishing or linking the private source repository.
