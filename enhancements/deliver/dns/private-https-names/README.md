---
status: provisional
stage: alpha
latest-milestone: 'January 2027 - "Bessie"'
---

# Publicly trusted HTTPS for private VPC names

Tracking issue: [Trusted HTTPS for private VPC services (#974)](https://github.com/datum-cloud/enhancements/issues/974)

- [Summary](#summary)
- [Motivation](#motivation)
  - [Goals](#goals)
  - [Non-goals](#non-goals)
- [Proposal](#proposal)
  - [User stories](#user-stories)
  - [Notes, constraints, and caveats](#notes-constraints-and-caveats)
  - [Risks and mitigations](#risks-and-mitigations)
- [Design details](#design-details)
- [Production readiness review questionnaire](#production-readiness-review-questionnaire)
- [Implementation history](#implementation-history)
- [Drawbacks](#drawbacks)
- [Alternatives](#alternatives)
- [Infrastructure needed](#infrastructure-needed)

## Summary

Every Galactic VPC gets a second private domain under `gvpc.dev`, such as
`abcdef123456789.gvpc.dev`. Names in it resolve only inside the VPC, like
`datum.internal`, but they sit under a real public domain, so services can get
Let's Encrypt certificates that browsers and clients trust without extra setup.

## Motivation

[Private DNS](../internal-dns/README.md) gives instances and services names
such as `web-01.datum.internal`. No public certificate authority can issue a
certificate for those names: `.internal` is reserved for private use and never
exists in public DNS, and certificate authorities may not issue for internal
names. The same name also means a different host in every VPC, so a
certificate for it would be valid in every customer's network.

Today a customer who wants HTTPS between private services must run their own
certificate authority and install its root on every client, or skip
certificate checks. Both are work, and the second is unsafe.

### Goals

- A workload in a VPC reaches a supported resource at
  `<name>.<vpc-label>.gvpc.dev`, with the same answers as its `datum.internal`
  name.
- A customer obtains a Let's Encrypt certificate for those names with a
  standard ACME client, with no certificate authority to run and no root to
  distribute.
- Names and certificates stay scoped to one VPC: no VPC can resolve, or obtain
  a certificate for, another VPC's names.

### Non-goals

- Certificates for customer-owned domains attached as private zones. This is
  the intended next phase and reuses the challenge mechanism defined here.
- Making private services reachable from the internet. Public DNS never
  answers addresses for `gvpc.dev` names.
- Certificates for `datum.internal` names.
- Installing or renewing certificates inside customer applications beyond what
  a standard ACME client does.

## Proposal

### User stories

#### HTTPS between private services

When you create a VPC, Datum assigns it a random label and the domain
`<vpc-label>.gvpc.dev`. Every automatic `datum.internal` name also exists
under that domain.

```console
$ dig +short AAAA web-01.datum.internal.
2001:db8:123::10

$ dig +short AAAA web-01.abcdef123456789.gvpc.dev.
2001:db8:123::10
```

From outside the VPC, including the public internet, the name has no
addresses:

```console
$ dig @1.1.1.1 +short AAAA web-01.abcdef123456789.gvpc.dev.
$
```

#### Get a certificate with a standard ACME client

You request a certificate from Let's Encrypt with a client you already use,
such as certbot, lego, Caddy or cert-manager, using the DNS-01 challenge.
Datum publishes the challenge record in public DNS for names in your VPC's
domain only.

The recommended request is one wildcard per VPC,
`*.abcdef123456789.gvpc.dev`. It keeps individual hostnames out of public
Certificate Transparency logs and uses one certificate for every service.

```console
$ curl https://web-01.abcdef123456789.gvpc.dev/healthz
ok
```

#### Find your VPC's domain

The VPC's status, datumctl and the portal show its `gvpc.dev` domain next to
`datum.internal`, and whether certificate challenges are available.

### Notes, constraints, and caveats

- **The label is public once a certificate is issued.** Certificate
  Transparency logs every certificate, so the VPC label is visible to anyone.
  It is random and says nothing about the project, organization or VPC name.
  Non-wildcard certificates also publish each hostname.
- **`.dev` requires HTTPS in browsers.** The whole `.dev` domain is on the
  browsers' HTTPS-only preload list, so a `gvpc.dev` name serving plain HTTP
  does not open in a browser. `datum.internal` names are unaffected.
- **Certificates are short-lived.** Let's Encrypt certificates last weeks, not
  years, so renewal must be automated. Standard ACME clients already do this.
- **A wildcard covers one level.** `*.abcdef123456789.gvpc.dev` covers
  `web-01.abcdef123456789.gvpc.dev` but not deeper names.

### Risks and mitigations

| Risk | Mitigation |
|---|---|
| Every VPC shares one Let's Encrypt rate limit for `gvpc.dev`. | Add `gvpc.dev` to the Public Suffix List so each VPC domain counts on its own. General availability waits for the entry to reach Let's Encrypt. |
| One customer's site sets cookies read by another customer's site. | The same Public Suffix List entry makes each VPC domain a separate site in browsers. |
| A workload obtains a certificate for another VPC's names. | Challenge records can be written only under the requesting VPC's own label, by a principal authorized on that VPC. |
| A deleted VPC's label is reused, and old certificates match the new owner's names. | Labels are never reused. |
| A `gvpc.dev` certificate is used for phishing. | Public DNS returns no addresses for `gvpc.dev` names, so they resolve only inside the VPC that owns them. |
| Another certificate authority issues for `gvpc.dev`. | CAA records allow Let's Encrypt only. |

## Design details

```mermaid
flowchart LR
  W[Workload in VPC] -->|web-01.label.gvpc.dev| R[VPC resolver]
  R -->|label matches this VPC| P[Private DNS context]
  R -->|any other gvpc.dev name| X[Public DNS: no addresses]
  C[ACME client in VPC] -->|request challenge record| A[Datum challenge API]
  A -->|_acme-challenge TXT| PUB[Public gvpc.dev zone]
  LE[Let's Encrypt] -->|DNS-01 lookup| PUB
```

- **VPC label.** Assigned at VPC creation: random, lowercase alphanumeric,
  about 15 characters, unique across Datum and never reused.
- **Private resolution.** DNS allocates `<vpc-label>.gvpc.dev` as a second
  managed zone in the VPC's DNS context and mirrors automatic `datum.internal`
  records into it. Existing zone association rules decide which other VPCs may
  resolve it.
- **Public zone.** `gvpc.dev` is hosted on Datum's authoritative DNS. It holds
  only CAA records, the Public Suffix List verification record and
  `_acme-challenge` TXT records. It never holds address records.
- **Challenge API.** An authorized principal writes and removes
  `_acme-challenge` TXT records under its VPC's label. Datum ships an ACME
  client integration (a cert-manager DNS-01 webhook and a lego/certbot
  provider) so customers do not script the API.

<<[UNRESOLVED challenge authentication]>>
How a workload proves it may write challenge records:

1. A credential scoped to one VPC's challenge records, issued through the Datum
   API. Works with any ACME client; the credential has to be stored on the
   workload.
2. An endpoint inside the VPC that accepts requests by network attachment, so
   the workload carries no credential (the model of `tailscale cert`). This
   needs a Datum agent or client on the workload.

Proposed: option 1 for the first release, option 2 later.
<<[/UNRESOLVED]>>

<<[UNRESOLVED label choice]>>
Whether customers may choose or regenerate their VPC label. A chosen label
reveals more in Certificate Transparency logs; regenerating one retires every
issued certificate's names.
<<[/UNRESOLVED]>>

The DNS service owns the managed zone, the public zone and the challenge API.
Network services assigns the label. Product services publish records once,
and DNS mirrors them into both domains.

## Production readiness review questionnaire

Pending implementation design. Complete the questionnaire before changing the
enhancement status to implementable.

### Feature enablement and rollback

Define whether existing VPCs receive a label automatically, and what happens
to issued certificates if the feature is turned off for a VPC.

### Rollout, upgrade, and rollback planning

General availability depends on the Public Suffix List entry reaching Let's
Encrypt.

### Monitoring requirements

Define targets for challenge record publication time and private resolution
of `gvpc.dev` names. Track Let's Encrypt rate limit use per VPC domain.

### Dependencies

Private DNS, Datum authoritative DNS for the public zone, Let's Encrypt and
the Public Suffix List.

### Scalability

One managed zone and one label per VPC. Challenge records are short-lived.

### Troubleshooting

Define how customers diagnose a challenge record that never appears and a
`gvpc.dev` name that does not resolve.

## Implementation history

Initial proposal.

## Drawbacks

Each VPC has two names for every resource. Certificates expose VPC labels in
public logs.

## Alternatives

- **A private certificate authority for `datum.internal`.** Keeps the existing
  names, but every client must install and trust a Datum root.
- **Customer-owned domains only.** Works only for customers who bring a domain
  and manage its public DNS. Planned as the next phase.

## Infrastructure needed

- Register `gvpc.dev`, plus `gvpc.app`, `gvpc.cloud`, `gvpc.io` and
  `datumvpc.net`. The other four are held so no one can register lookalikes,
  and serve nothing.
- Delegate `gvpc.dev` to Datum authoritative DNS and publish CAA records that
  allow Let's Encrypt only.
- Submit `gvpc.dev` to the private section of the Public Suffix List.
