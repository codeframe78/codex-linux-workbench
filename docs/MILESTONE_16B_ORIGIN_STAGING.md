# Milestone 16B: Webuzo Origin-Only Staging

- Status: Complete; origin staging and trusted TLS verified
- Date: 2026-07-22
- Source commit: `60a5be7f12b5f5ee84b968d1c72b129819831dd3`
- Public DNS changes: None
- Public production status: Not activated

## Outcome

The reviewed QuireForge static artifact is deployed to an isolated Webuzo
document root for origin-only staging. Webuzo owns the domain, document root,
generated Apache VirtualHost, ownership, and local DNS record. Cloudflare still
has no `quireforge.jamesjennison.net` record, so the deployment is not publicly
reachable by its intended hostname.

No generated VirtualHost or global web-server file was hand-edited. No public
DNS, Cloudflare setting, GitHub setting, scheduled task, persistent process,
reverse proxy, database, unrelated domain, or service port changed.

## Approved hosting state

| Surface | Staging state |
| --- | --- |
| Hostname | `quireforge.jamesjennison.net` |
| Webuzo owner | `jamesjen` |
| Domain type | Subdomain of `jamesjennison.net` |
| Document root | `/home/jamesjen/quireforge.jamesjennison.net` |
| Site server | Webuzo-managed Apache 2.4.68 |
| Artifact | Astro static output only |
| Public Cloudflare record | Absent |
| Public status | Origin-only; not production-approved |

The root retains Webuzo's `jamesjen:nobody` ownership and `0750` mode. The
deployed directories are `0755`, regular files are `0644`, and artifact files
are owned by `jamesjen`. The artifact contains no symbolic links.

## Local DNS reconciliation

The first supported Webuzo domain-create request was safely refused because 21
stale QuireForge records already existed in Webuzo's non-authoritative local
zone even though no matching Webuzo domain or public Cloudflare record existed.
After specific owner approval, those exact records were exported to a
root-only rollback file and deleted through Webuzo's end-user API. A comparison
against the pre-change Restic snapshot proved that every unrelated stored DNS
record was unchanged.

Webuzo then created the domain and its single required local A record. This
local record is not public because Cloudflare remains authoritative and still
has no QuireForge record.

## Document-root correction

Webuzo's create-domain API interprets `domainpath` relative to the Webuzo
user's home. The initial request supplied the approved absolute path, which
Webuzo prefixed with the home path and created an empty nested directory. No
artifact was copied there.

The supported Webuzo domain-edit action immediately corrected the value to the
home-relative `quireforge.jamesjennison.net`, which resolves to the exact
approved document root. Webuzo regenerated the VirtualHost, Apache syntax
passed, and the accidental nested directory was confirmed empty before being
removed. No Webuzo-generated configuration was edited manually.

## TLS repair

The create-domain request explicitly disabled Let's Encrypt issuance. Webuzo
nevertheless generated and attached a new self-signed placeholder certificate
for the new domain, replacing the previously stored unattached QuireForge
certificate files. This was a Webuzo side effect rather than an approved
certificate operation.

The pre-change Restic snapshot was inspected without restoring live files. It
contains the prior certificate, chain, and matching private key; the
certificate covers the approved hostname and remains valid through
2026-10-17. After separate exact owner approval, the certificate, chain, and
key were restored into a root-only temporary directory and revalidated before
installation. Webuzo's supported `install_cert` action installed them only for
the QuireForge hostname and reloaded the managed Apache configuration.

The live certificate matches the recovered certificate, the key matches, the
hostname is covered, and ordinary trusted OpenSSL and curl validation pass.
The temporary certificate directory was removed. The repair did not change
the application artifact, local DNS, apex certificate, webmail certificate,
or generated VirtualHost syntax.

Certificate renewal behavior must still be revalidated before production
activation. No renewal, issuance, or revocation operation was performed during
the repair, and no Cloudflare DNS record exposes the staging hostname.

## Artifact and deployment

The artifact was rebuilt outside all public document roots from the recorded
source commit. It contains 26 files totaling 257,501 bytes. Its canonical
relative-path manifest checksum remains
`fbf8a0dcbe9b58bfcdb1401434c34009f879ea1e10a97eafbdba7b57809261db`.
Origin transfer and restore checks retained each manifest path's leading `./`;
that equivalent representation has checksum
`b1bce2638caaf7a8e8272611cd75715494086c9e52241150823ddcf6381a582c`.
Both checksums derive from the same 26 per-file hashes.

The artifact audit found no `.git`, `.env`, credential, private-key, PEM,
source-map, dependency, private-documentation, or internal-log files. The exact
artifact was transferred to a root-only temporary staging directory, verified,
promoted with explicit ownership and permissions, and verified again. The
temporary staging directory was removed after validation.

## Backup and rollback evidence

Five encrypted Restic checkpoints protect the milestone without recording
secret values in this repository:

1. a pre-change server/Webuzo snapshot before any mutation;
2. a pre-deployment snapshot after domain creation and before artifact
   promotion; and
3. a post-deployment snapshot containing the deployed artifact and relevant
   Webuzo state;
4. a pre-TLS-repair snapshot preserving the self-signed placeholder and
   certificate configuration; and
5. a post-TLS-repair snapshot containing the trusted certificate and deployed
   artifact.

The post-deployment snapshot was restored into a root-only temporary directory,
and its artifact manifest matched the deployed build exactly. The post-repair
snapshot was separately restored and matched the live certificate, private-key
public identity, and artifact. Full Restic repository data checks reported no
errors, and both temporary restore directories were removed.

Before public DNS exists, content rollback restores the empty pre-deployment
document root from the retained snapshot and revalidates Apache and unaffected
sites. Domain or SSL rollback remains an explicit Webuzo operation and requires
the matching owner approval. Estimated execution after a rollback decision is
under 15 minutes.

## Validation evidence

- Webuzo reports the exact approved domain and document root.
- The generated Apache VirtualHost uses that root for HTTP and HTTPS.
- Apache configuration syntax is valid.
- All 14 sitemap routes return HTTP 200 from the origin and contain the
  semantic application shell.
- HTTP redirects with status 308 and preserves the request path and query
  string.
- The custom error page returns HTTP 404 with the expected content.
- The dormant `www.quireforge.jamesjennison.net` alias is denied with HTTP 403.
- Content Security Policy, referrer, content-type, frame, permissions, and
  cross-origin headers are present.
- Canonical, Open Graph, sitemap, and robots URLs use only the approved
  hostname.
- The master apex, master `www`, and public status site remained healthy.
- Cloudflare still reports zero public records for the QuireForge hostname.
- Trusted TLS passes on all 14 routes with OpenSSL verification `0 (ok)`.
- The live certificate covers the approved hostname and remains valid through
  2026-10-17.

## Remaining approval gates

Owner review and a separate Milestone 16C production approval are still
required before creating the single proxied Cloudflare DNS record, enabling
public traffic, adding HSTS, or treating the site as production. Certificate
coverage, remaining validity, and Webuzo renewal behavior must be revalidated
immediately before that activation.

Git push and pull-request creation also remain unapproved.
