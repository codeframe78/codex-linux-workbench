# Milestone 16C: Production Activation

- Status: Public production activation complete
- Date: 2026-07-22
- Production URL: `https://quireforge.jamesjennison.net`
- Public repository link: None
- Subsequent operational milestone: Automatic SSL enrollment completed in
  [Milestone 16D](MILESTONE_16D_AUTOMATIC_SSL.md)

## Outcome

QuireForge is publicly available from its approved canonical hostname. Webuzo
continues to own the isolated Apache origin and document root, while Cloudflare
provides authoritative DNS, the proxied edge, public TLS, and caching.

Exactly one public DNS record was created:

| Name | Type | Proxy | Purpose |
| --- | --- | --- | --- |
| `quireforge.jamesjennison.net` | A | Proxied | Canonical QuireForge website |

No `www.quireforge.jamesjennison.net`, mail, wildcard, secondary project,
GitHub Pages, or Cloudflare Pages record was created. No unrelated DNS,
Cloudflare setting, Webuzo domain, user, service, certificate, or site changed.

## Pre-launch state and approval

The owner explicitly approved Milestone 16C before the DNS mutation. Preflight
then confirmed:

- the exact Webuzo domain and isolated document root;
- the 26-file reviewed static artifact;
- valid trusted origin TLS with more than 30 days remaining;
- Apache syntax;
- active Webuzo Restic backup and maintenance timers;
- Cloudflare Full (Strict), Always Use HTTPS, and Rocket Loader off;
- no existing QuireForge Cloudflare record; and
- a verified pre-launch Restic checkpoint.

The initial read-only Cloudflare audit token correctly refused a write. A
separate active locally stored credential was resolved and used only for the
approved record. No credential value was printed, copied into the repository,
or placed in the public document root.

## DNS and TLS

Cloudflare reports one proxied A record for the canonical hostname. Public DNS
returns Cloudflare edge addresses rather than the origin address. The public
edge and direct origin both pass trusted certificate validation, and
Cloudflare's Full (Strict) mode remains active.

At production activation, the installed origin certificate covered the
approved hostname and was valid through 2026-10-17. It was a manually installed
Webuzo certificate without a matching active ACME directory. No certificate
issuance, renewal, replacement, or revocation was authorized or performed
during Milestone 16C. The owner subsequently approved and completed
[Milestone 16D](MILESTONE_16D_AUTOMATIC_SSL.md), which enrolled the canonical
hostname in Webuzo-managed Automatic SSL.

The zone-wide minimum TLS version remains 1.0 because changing it could affect
unrelated hostnames and was outside the approved domain-specific scope.

## HSTS activation

HSTS was confirmed absent before public HTTPS validation. After the proxied
hostname passed edge and origin TLS, the version-controlled Apache policy added:

```apache
Header always set Strict-Transport-Security "max-age=31536000"
```

The policy intentionally omits `includeSubDomains` and `preload`; it applies
only through the approved QuireForge document root and does not claim control
over dormant aliases or unrelated names.

The artifact validator now requires that exact HSTS value and fails if
`includeSubDomains` or `preload` is added without a later reviewed decision.

## Production artifact

The HSTS-enabled artifact contains 26 files totaling 257,566 bytes. Its
canonical relative-path manifest checksum is
`223060660052517faf5c9472598c080ecbeb0c14399e05e1ee77c3de755db669`.
The equivalent deployment manifest with leading `./` paths is
`6fd176a595169f6d6b40e86bb8ed74e6ce6917677151dcd169108d28f14c4b10`.

The artifact contains no Git metadata, environment files, credentials,
private keys, PEM files, source maps, dependency trees, private documentation,
or internal logs. It was built outside public storage, staged in a root-only
temporary directory, verified before and after promotion, and deployed with
explicit ownership and permissions. The temporary release and rollback
directories were removed after the post-launch backup passed.

## Production validation

- Public DNS resolved through Cloudflare without returning the origin address.
- Both public edge and direct origin TLS returned verification `0 (ok)`.
- All 14 public routes returned HTTP 200.
- HTTP-to-HTTPS redirects preserved the complete path and query string.
- The custom error page returned HTTP 404.
- Public HTML matched the reviewed origin HTML byte-for-byte.
- HSTS, CSP, referrer, content-type, frame, permissions, and cross-origin
  headers were present.
- The hashed CSS asset returned
  `Cache-Control: public, max-age=31536000, immutable` and a Cloudflare cache
  HIT.
- The canonical, Open Graph, robots, and sitemap URLs use only the approved
  hostname.
- The dormant `www` and mail aliases have no Cloudflare records.
- The master apex, master `www`, project directory, contact page, and public
  status site remained healthy.
- Rocket Loader stayed disabled, and Cloudflare did not transform the reviewed
  HTML.

### Browser and accessibility

Live Playwright checks exercised all 14 routes at desktop and mobile profiles:

- 28 successful route/profile combinations;
- no response or horizontal-overflow failures; and
- no automatically detectable axe accessibility violations.

### Lighthouse

| Profile | Performance | Accessibility | Best Practices | SEO | FCP | LCP | CLS | TBT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Mobile | 100 | 100 | 100 | 100 | 866 ms | 866 ms | 0 | 0 ms |
| Desktop | 100 | 100 | 100 | 100 | 243 ms | 243 ms | 0 | 0 ms |

## Backup and rollback

The launch used:

1. a verified pre-launch Restic checkpoint;
2. a retained pre-HSTS artifact during promotion; and
3. a verified post-production Restic checkpoint.

The production snapshot was restored to a root-only temporary directory. Its
artifact, certificate, and private-key public identity matched production, and
a full Restic repository data check reported no errors. Temporary restore and
deployment directories were removed.

The DNS rollback is deterministic: re-resolve the one exact proxied record by
hostname, require a unique match, delete only that record through Cloudflare,
and verify that no QuireForge record remains. Application rollback restores
the pre-launch artifact from Restic to the Webuzo-confirmed document root,
validates Apache, and rechecks unrelated sites. Estimated execution after a
rollback decision is under 15 minutes, excluding external resolver caching.

## Remaining approval gates

The public website is active. Automatic origin-certificate renewal enrollment
was subsequently completed in Milestone 16D. These actions remain separately
approval-gated:

- change the zone-wide minimum TLS version;
- add a `www`, mail, wildcard, or other QuireForge record;
- add analytics or a contact form;
- alter Cloudflare caching or security rules;
- push the branch or open a pull request; and
- publish or link the private source repository.
