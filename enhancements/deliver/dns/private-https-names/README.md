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

Enable **Managed certificates** on a supported private service. Datum
obtains a publicly trusted Let's Encrypt certificate, delivers it to the
workload and renews it automatically. Customers configure their service
to load the TLS files. They need no ACME software, account or DNS credentials.

Every Galactic VPC receives a private domain under `gvpc.dev`. Addresses
stay private. Issuance is opt-in because individual certificates disclose
hostnames publicly. Customers who need custom automation can choose
[their own client](#optional-bring-your-own-acme-client).

## Motivation

[Private DNS](https://github.com/datum-cloud/enhancements/pull/922) gives instances and services names
such as `web-01.datum.internal`. No public certificate authority can issue a
certificate for those names: `.internal` is reserved for private use and never
exists in public DNS, and certificate authorities may not issue for internal
names. The same name also means a different host in every VPC, so a
certificate for it would be valid in every customer's network.

The short name and `web-01.datum.internal` provide address discovery.
For HTTPS, tenants connect using the full `web-01.<vpc-label>.gvpc.dev`
name so the client verifies the certificate against that name. The address
and traffic stay inside the VPC. Browsers and operating systems can use
their existing trusted roots. No public ingress is required.

Today a customer who wants HTTPS between private services must run their own
certificate authority and install its root on every client, or skip
certificate checks. Both are work, and the second is unsafe.

### Goals

- A workload in a VPC reaches a supported resource at
  `<name>.<vpc-label>.gvpc.dev`, with the same answers as its `datum.internal`
  name.
- Datum manages issuance, secure delivery, rotation and recovery by default
  whenever a customer enables certificates. Customers can monitor renewal
  and expiry through the same interfaces they use to enable the feature.

- Names and certificates stay scoped to one VPC: no VPC can resolve, or obtain
  a certificate for, another VPC's names through Datum.

### Non-goals

- Certificates for customer-owned domains attached as private zones. This is
  the intended next phase and reuses the challenge mechanism defined here.
- Making private services reachable from the internet. Public DNS never
  answers addresses for `gvpc.dev` names.
- Certificates for `datum.internal` names.
- Terminating application TLS for customers or changing arbitrary application
  configurations. The service must load and reload its certificate and key.

## Proposal

### User stories

#### HTTPS between private services

When you create a VPC, Datum assigns it a random label and the domain
`<vpc-label>.gvpc.dev`. Every automatic `datum.internal` name also exists
under that domain.

For example, take VPC ID `21` from [Galactic’s CNI examples](https://github.com/datum-cloud/galactic/blob/main/docs/cni/conflist-examples.md).
Suppose Datum assigns it the domain `m7q2v9k4x6p8r3s.gvpc.dev`. Use the
domain from VPC status in the HTTPS URL. Datum derives the certificate
name from the service registration.

```console
$ dig +short AAAA web-01.datum.internal.
2001:db8:123::10

$ dig +short AAAA web-01.m7q2v9k4x6p8r3s.gvpc.dev.
2001:db8:123::10
```

From outside the VPC, including the public internet, the name has no
addresses:

```console
$ dig @1.1.1.1 +short AAAA web-01.m7q2v9k4x6p8r3s.gvpc.dev.
$
```

#### Enable a managed certificate

1. Select `web-01` in the portal, API or datumctl and enable **Managed
   certificates**. Review the full public certificate name before confirming.
2. Configure the service to read `fullchain.pem` and `privkey.pem` from
   the read-only directory shown in resource status and reload on rotation.
3. Wait for `CertificateReady=True`, then verify the service from the VPC.

```console
$ curl https://web-01.m7q2v9k4x6p8r3s.gvpc.dev/healthz
ok
```

Datum operates the ACME client, handles validation and retries, rotates
the files and alerts you if renewal needs attention. Each service gets
its own certificate and key by default.

#### Optional: bring your own ACME client

Choose **Custom** for an existing Caddy configuration, cert-manager Secret,
custom key storage or deployment hooks. You operate the client and account,
choose the renewal schedule, install the certificate and handle failures.
Datum supplies scoped DNS validation, a resolver for self-checks and reliable
CA connectivity. No custom client setup applies to managed certificates.

#### Wildcards in either mode

A VPC administrator can request a wildcard,
`*.m7q2v9k4x6p8r3s.gvpc.dev`. It keeps individual hostnames out of public
Certificate Transparency logs. Use individual certificates and separate keys
when tenants within the VPC should have independent service identities.
Anyone with a shared wildcard key can impersonate every covered service
to a client that connects to them, even when all traffic stays inside the VPC.
Both modes require an explicit administrator grant for a wildcard and
a designated target. Datum never copies a wildcard key across the VPC.

#### Find your VPC's domain

The VPC's status, datumctl and the portal show its `gvpc.dev` domain next to
`datum.internal`, and whether certificate challenges are available.

### Notes, constraints, and caveats

- **The label is public once a certificate is issued.** Certificate
  Transparency logs every certificate, so the VPC label is visible to anyone.
  It is random and says nothing about the project, organization or VPC name.
  Individual requests expose hostnames in public challenge lookups even if
  issuance fails. Individual certificates also publish them in public logs.
- **`.dev` requires HTTPS in browsers.** The whole `.dev` domain is on the
  browsers' HTTPS-only preload list, so a `gvpc.dev` name serving plain HTTP
  does not open in a browser. `datum.internal` names are unaffected.
- **Certificates are short-lived.** Let's Encrypt certificates last weeks, not
  years, so renewal must be automated. Datum handles renewal in managed mode.
- **A wildcard covers one level.** `*.m7q2v9k4x6p8r3s.gvpc.dev` covers
  `web-01.m7q2v9k4x6p8r3s.gvpc.dev` but not deeper names.

### Risks and mitigations

| Risk | Mitigation |
|---|---|
| VPCs share the Let's Encrypt registered-domain limit for `gvpc.dev`. | Add `gvpc.dev` to the Public Suffix List so each VPC domain counts on its own. General availability waits for the entry to reach Let's Encrypt. |
| One customer's site sets cookies read by another customer's site. | The same Public Suffix List entry makes each VPC domain a separate site in browsers. |
| A workload obtains a certificate for another VPC's names. | Challenge records can be written only under the requesting VPC's own label, by a principal authorized on that VPC. |
| A deleted VPC's label is reused, and old certificates match the new owner's names. | Labels are never reused. |
| Private addresses appear in public DNS. | Public DNS returns no addresses for `gvpc.dev` names, so they resolve only inside the VPC that owns them. |
| Another certificate authority issues for `gvpc.dev`. | CAA records allow Let's Encrypt only. |

## Design details

See the [C4 architecture diagrams](docs/architecture/README.md) for system
boundaries, address publication, issuance, challenge authorization and
readiness checks.

Blue marks existing Datum services and green marks proposed additions.
Dashed arrows show readiness checks. The new zones run on existing DNS
infrastructure. The managed outbound path is a new connectivity requirement
and can use existing network infrastructure.

```mermaid
flowchart LR
  subgraph Tenant["Customer VPC"]
    W["Workload"]
    T["Private TLS service"]
    B["Optional customer ACME client"]
  end
  subgraph Existing["Datum · existing services"]
    N["Network services"]
    R["VPC resolver"]
    P["Private DNS context"]
    D["Public authoritative DNS"]
  end
  subgraph Added["Datum · additions in this proposal"]
    L["Permanent label assignment"]
    Z["Private HTTPS zone and record mirroring"]
    S["ACME public DNS view"]
    C["Datum-managed agent on workload"]
    A["Private challenge API"]
    PUB["Public gvpc.dev zone"]
    E["Managed outbound HTTPS path"]
    H["Readiness probes and status"]
  end
  LE["Let's Encrypt · external CA"]

  N -->|assign| L
  L -->|provision| Z
  W -->|service lookup| R
  R -->|owning VPC| P
  P -->|private addresses| Z
  R -->|ACME self-check| S
  S -->|TXT and authority lookup| D
  C -->|self-check| R
  C -->|workload identity| A
  C -->|rotate local TLS files| T
  W -->|private HTTPS| T
  B -->|optional plugin| A
  B --> E
  B -->|self-check| R
  A -->|publish TXT| PUB
  D -->|serve| PUB
  C --> E
  E -->|ACME requests| LE
  LE -->|DNS-01 validation| D
  H -.-> R
  H -.-> A
  H -.-> D
  H -.-> E

  style Existing fill:#eff6ff,stroke:#2563eb,color:#172554
  style Added fill:#ecfdf5,stroke:#047857,color:#064e3b
```

### Ownership and resolution

Network services assigns one immutable random lowercase alphanumeric label
of about 15 characters to each new and existing logical network. All cells
use the same assignment. Customers choose only the resource label, such as
`web` or `db`. They cannot choose or rotate the VPC label.

Galactic [reads the 32-bit index](https://github.com/datum-cloud/galactic/blob/main/internal/cloud/fabricidentity/identity.go)
of an allocated IPv6 /64 within a /32 and represents the VPC ID in
[Base62](https://github.com/datum-cloud/galactic/blob/main/internal/cloud/identifier/identifier.go).
Base62 distinguishes uppercase and lowercase letters. DNS treats them as
equivalent, so lowercasing an ID can collapse distinct networks onto one name.

Galactic allocates [globally unique fabric identities](https://github.com/datum-cloud/galactic/blob/main/docs/controller/README.md),
but its [allocator](https://github.com/datum-cloud/galactic/blob/main/internal/cloud/fabricidentity/identity.go)
deliberately lets a recreated network inherit an identity while its claim
persists. Retention can also expire. Bind the DNS assignment to the
project and immutable source network UID. Persist retired assignments
across restore and never reissue them, even on same-name recreation.

Product services submit addresses and eligibility once. DNS mirrors each
automatic single-label resource registration into a second managed zone in
the same resolver context, including updates and withdrawals. Customer
zones, aliases and peer discovery names are outside this mapping. Reserve
`gvpc.dev` and its descendants against customer zone claims. Reject
association of the HTTPS zone with any other network. Only the owning
context answers private address queries. All other views have no addresses.
Backfill must preserve existing associations even at the current zone limit.
Account for the extra managed zone separately and surface existing namespace
conflicts before enabling it.

### Managed issuance and delivery

The proposed workload integration runs a Datum-managed agent on each
supported target. Enabling managed certificates requires permission on
the target and registration. Bind the requested mode and destination to
their UIDs. Report unsupported targets before creating an order. Never
silently switch to custom mode. DNS publication alone triggers no order.

The agent authenticates with short-lived workload identity scoped to the
approved grant. Datum provisions and rotates the ACME account credentials
in protected local storage. The agent generates a separate local TLS key,
submits a signing request for the approved name, completes DNS-01 and
verifies the returned chain, name, validity and key match. Keep keys out
of the API, logs and status. Restrict the mount to the selected service.

Stage a versioned directory and atomically switch the active directory
after verification. The application reads both files from the same version.
Persist order state across restarts, serialize renewals per target and
retry with jitter and CA backoff well before expiry. Preserve the last
valid pair on failure. Alert the owner before the remaining lifetime
falls below the recovery budget.

Only one mode controls a given delivery target at a time. On handoff,
stop the previous renewal loop and withdraw its grant before authorizing
the replacement. Keep serving the last valid pair until the replacement
is verified. On removal, cancel pending work, revoke delivery access and
remove agent-owned keys. Recheck UIDs before activation to prevent late
delivery to a recreated service.

### Shared validation and connectivity

DNS operates the public zone and a privately reachable challenge API.
Apart from DNS infrastructure records, publish only Let's Encrypt CAA,
PSL verification and challenge TXT records. Provide revocable, expiring
credentials with overlapping rotation. Bind each to the owning network UID
and either a specific registration UID or explicit VPC wildcard authority.
Network attachment alone grants no issuance rights.

Accept a challenge digest and authorized resource reference or wildcard
request. Construct the exact owner server-side as
`_acme-challenge.<resource>.<label>.gvpc.dev` or
`_acme-challenge.<label>.gvpc.dev`. Allow no arbitrary owners, delegations,
CNAMEs or other record types. DNS-01 proves control of both a base name
and its immediate wildcard at the same owner. Resource credentials therefore
also authorize a wildcard below that resource, where Datum serves no names.
VPC wildcard authority also covers the apex. Audit writes, limit outstanding
values per principal and VPC, add and delete individual values idempotently,
and expire abandoned values without disturbing concurrent orders.

Datum provides redundant outbound HTTPS connectivity from each supported
VPC to the Let's Encrypt directory and ACME endpoints, including renewals
from networks without customer internet gateways. Preserve end-to-end TLS.
Provide DNS resolution for those endpoints and a private recursive resolver
path to the public challenge view. Never require inbound connections.
Exercise failover and renewals with customer internet egress disabled.

The private zone would otherwise hide public TXT records during client
self-checks. Route challenge TXT lookups to the public view. Provide a
private resolver endpoint exposing public authority discovery and TXT
answers for ACME checks. Configure [cert-manager recursive-only checks](https://cert-manager.io/docs/configuration/acme/dns01/)
against that endpoint in custom mode. Ship and test a cert-manager webhook, certbot DNS
plugin, lego provider and Caddy DNS module. Document resolver configuration
for each, including any direct authority access required. Bound retries
using positive and negative TTLs and report propagation timeouts.

### Readiness is a release requirement

Follow the [Private DNS API contract](https://github.com/datum-cloud/dns/blob/main/docs/architecture/private-dns/api-contract.md)
and [serving canary](https://github.com/datum-cloud/dns/pull/319).
Expose the same conditions, reasons, observed generations and transition
times through the API, datumctl and portal. Automation must be able to wait
on these conditions without sleeps or trial certificate orders.

| Condition | Evidence required for True |
|---|---|
| DomainAssigned | The durable assignment matches the live network UID. |
| PrivateDNSReady | The resolver context and required regional access bindings are Ready, the HTTPS zone is Published and a VPC canary returns the expected address. |
| ChallengePublicationReady | A synthetic challenge passes write, exact TXT readback from every advertised authority and the private client path, and cleanup. |
| ACMEReachable | The VPC path resolves and fetches the production directory over verified HTTPS and reaches the advertised nonce endpoint. |
| CertificateChallengesReady | All four conditions above are current and true. |

For each resource also require current registration and contribution
`Published=True` for the HTTPS mirror, with `status.publishedRevision`
matching the intended revision. Track mirror evidence separately so a
working internal name cannot mask a missing HTTPS record. Regional
acknowledgments alone do not prove a local client path. Verify each enabled
path with an expected-answer probe. A negative isolation test must first
prove the querying resolver works.

Ignore stale generations and replaced UIDs. Require valid serving leases
and probe results within a published freshness window. Report Unknown
when evidence expires or observations are unavailable, False for a known
failure, and include the failing dependency and region. Only True permits
a positive readiness indication. For each real challenge report publication
only after its exact value is visible through both views. A successful
platform check cannot guarantee CA approval, customer credentials or
certificate installation.

For managed targets expose separate resource conditions and timestamps.

| Condition | Evidence required for True |
|---|---|
| CertificateReady | The agent confirms a currently valid matching pair in the active directory on the live target for the requested name and generation. |
| RenewalHealthy | The agent has a fresh heartbeat and a scheduled renewal within the safe window, with no unresolved renewal failure. |

Show the active revision, expiry, next attempt and last error. A failed
renewal can leave CertificateReady true while RenewalHealthy is false.
Expiry makes CertificateReady false. Stale delivery evidence yields Unknown.
Application reload and endpoint health require a separate HTTPS check.
Custom mode exposes challenge status only for issuance. Datum cannot
attest to customer-managed key installation.

## Production readiness review questionnaire

### Feature enablement and rollback

Backfill in stages after checking zone capacity and conflicts. On disablement
stop new challenges, revoke credentials, clean pending TXT values and
withdraw the mirror while preserving `datum.internal`. Keep the assignment
on temporary disablement. Retire it permanently on deletion. Revoke resource
access on replacement. Existing certificates can remain valid until expiry
or CA revocation. Document revocation and key disposal before reusing a
resource name. Removing TXT records cannot invalidate an issued certificate
or cancel an existing CA authorization.

### Rollout, upgrade, and rollback planning

Gate general availability on verified PSL adoption by Let's Encrypt and
supported browsers. This separates registered-domain limits and browser
sites across VPCs. Account limits and within-VPC cookie sharing remain.
Until adoption, restrict trials to controlled test tenants. If declined,
hold multi-tenant rollout and revisit the domain choice.

First prove a customer with no ACME tools or credentials can enable the
feature, serve HTTPS and rotate to a new certificate without intervention.
Verify the served certificate changes after reload. Exercise restart,
failed rotation, expiry alerting, target replacement and mode handoff.

Separately test initial issuance and unattended renewal with each client
against staging, plus controlled production validation. Exercise concurrent
orders, cached negative answers, credential rotation, backend loss, stale
acks, same-name recreation and outbound path failover. Halt rollout on
cross-VPC answers, unauthorized publication or false readiness.

### Monitoring requirements

Measure time to private publication, public TXT visibility, cleanup and
readiness recovery by region. Alert on failed canaries, stale evidence,
unexpected public records and ACME path failures. Set probe intervals,
freshness limits, availability targets and incident ownership before alpha.

### Dependencies

Coordinate the second managed zone and reserved suffix with
[Private DNS #922](https://github.com/datum-cloud/enhancements/pull/922).
Network services owns assignment and outbound connectivity. DNS owns
both views, challenge publication and readiness evidence. Protect registrar
access and renewals separately from challenge credentials.

### Scalability

Budget one additional managed zone per VPC. Share public and egress probes
only across equivalent serving paths. Use staging for recurring issuance
tests to conserve production limits.

### Troubleshooting

Show the affected name, publication revision, last successful check and
next retry. Distinguish missing private answers, public propagation delay,
unreachable ACME endpoints, delivery failures and application reload errors.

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

- Build the managed workload integration, protected storage, workload
  identity grants, rotation notifications and expiry alerts.
- Register and maintain `gvpc.dev`. Evaluate defensive registrations separately.

- Delegate `gvpc.dev` to Datum authoritative DNS and publish CAA records that
  allow Let's Encrypt only.
- Submit `gvpc.dev` to the private section of the Public Suffix List.
