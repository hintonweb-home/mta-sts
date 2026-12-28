# mta-sts

The MTA-STS policy (RFC 8461) for **hintonweb.com**, served by GitHub Pages at
`https://mta-sts.hintonweb.com/.well-known/mta-sts.txt`.

- `.well-known/mta-sts.txt`: the policy. `mx:` lines are Fastmail's inbound servers, the MX records in
  homelab-infra `tofu/dnsimple/records.tf`.
- `CNAME`: the Pages custom domain. `.nojekyll`: without it Pages (Jekyll) skips the `.well-known` directory.

DNS (homelab-infra): `mta-sts` CNAME `hintonweb-home.github.io`, `_mta-sts` TXT `v=STSv1; id=...`, and
`_smtp._tls` TXT for TLS-RPT (reports to URIports and to the Fastmail DMARC folder).
Monitoring: k8s-gitops `apps/dmarc` (blackbox probes of this file and the TXT records; TLS-RPT parsing).

## Changing the policy

1. Edit `mta-sts.txt` here (for example `mode: testing` to `mode: enforce` after a few clean weeks of TLS-RPT).
2. **Bump the `id`** in `_mta-sts` (homelab-infra), or senders keep the cached policy until `max_age` (7 days).
3. Pages must serve it over HTTPS with no redirect: senders do not follow redirects.

GitHub Pages settings: source = this repo's default branch, root; custom domain `mta-sts.hintonweb.com`;
Enforce HTTPS on.
