---
status: provisional
stage: alpha
latest-milestone: 'January 2027 - "Bessie"'
---

# Publicly trusted HTTPS for private VPC names

Tracking issue: [Trusted HTTPS for private VPC services (#974)](https://github.com/datum-cloud/enhancements/issues/974)

- [Summary](#summary)
- [Motivation](#motivation)
- [Proposal](#proposal)
- [Design details](#design-details)
- [Readiness](#readiness-is-a-release-requirement)
- [Production readiness review questionnaire](#production-readiness-review-questionnaire)
- [Alternatives](#alternatives)

## Summary

Enable **Private HTTPS** on a supported service and use the URL it
returns. Datum obtains and renews a publicly trusted Let's Encrypt
certificate. The service handles TLS automatically. Customers never need
to configure TLS, handle keys or run certificate software in managed mode.

Every Galactic VPC receives a private domain under `gvpc.dev`. Addresses
stay private. Issuance is opt-in because individual certificates disclose
hostnames publicly. Customers who need custom automation can choose
[their own client](#optional-bring-your-own-acme-client).

## Motivation

[Private DNS](https://github.com/datum-cloud/enhancements/pull/922) resolves
`web-01.datum.internal` to a private address. Public CAs cannot issue for
that name. A unique name under a registered domain lets clients verify
the same service with their existing trust stores.

### Goals

- Mirror automatic resource names at the same private addresses.
- Provide managed HTTPS without public ingress or a customer internet gateway.
- Restrict address resolution and issuance to the owning VPC.

### Non-goals

Customer-owned zones, peer aliases, certificates for `datum.internal` and
the internal TLS implementation of each service are outside this proposal.

## Proposal

### Enable private HTTPS

For [Galactic VPC ID `21`](https://github.com/datum-cloud/galactic/blob/main/docs/cni/conflist-examples.md),
suppose Datum assigns `m7q2v9k4x6p8r3s.gvpc.dev`. The API, datumctl and
portal show the domain and readiness. Select `web-01`, review the public
certificate name and enable **Private HTTPS**. When `HTTPSReady=True`,
use the returned URL inside the VPC.

```console
$ curl https://web-01.m7q2v9k4x6p8r3s.gvpc.dev/healthz
ok
```

### Optional: bring your own ACME client

Choose **Custom** for existing automation, key storage or deployment hooks.
Datum supplies scoped DNS validation and a resolver for self-checks. You
provide CA connectivity and manage a dedicated account per target,
installation, renewal and recovery.

### Drawbacks and risks

- Individual orders expose hostnames through public challenge lookups.
  Certificate Transparency also records issued names and the VPC label.
- A wildcard such as `*.m7q2v9k4x6p8r3s.gvpc.dev` keeps individual names
  out of logs but lets its key holder impersonate any immediate child.
  Both modes require an administrator grant and a designated target.
  Datum never distributes a wildcard key across the VPC.
- Browsers require HTTPS for `.dev`. Plain HTTP remains available on
  `datum.internal`. Services within a VPC share a browser site boundary.

## Design details

![Customer enables private HTTPS while Datum handles DNS and issuance](docs/architecture/context.png)

[Detailed C4 diagrams and sources](docs/architecture/README.md)

### Ownership and resolution

Network services assigns each new or existing VPC one immutable random
lowercase alphanumeric label of about 15 characters across all cells. Customers choose only the
resource name. Galactic's [Base62 IDs](https://github.com/datum-cloud/galactic/blob/main/internal/cloud/identifier/identifier.go)
are case-sensitive and [can survive recreation](https://github.com/datum-cloud/galactic/blob/main/internal/cloud/fabricidentity/identity.go).
Bind labels to project and network UID. Preserve retired labels across
restores and never reissue them.

Reserve `gvpc.dev` and its descendants against customer claims. DNS mirrors
eligible single-label registrations, updates and withdrawals from the same
address contribution into a second managed zone. Only the owning resolver
context can serve its addresses. Prohibit cross-network association.

### Managed issuance and service activation

Extend Datum's [certificate service](https://github.com/milo-os/certificates)
for managed issuance. Its [TLSCertificate API](https://github.com/milo-os/certificates/blob/main/api/v1alpha1/tlscertificate_types.go)
currently accepts names and issuance mode. The [controller](https://github.com/milo-os/certificates/blob/main/internal/controller/tlscertificate_controller.go)
uses cert-manager and stores the issued key pair. The Envoy edge
[mirrors wildcard key pairs](https://github.com/datum-cloud/network-services-operator/blob/main/internal/controller/gateway_certificate_service.go#L576-L662)
to gateway Secrets. Private HTTPS requires a new certificate signing
request (CSR) path with direct TXT validation and isolated ACME accounts.
Never fall back to the existing Secret or CNAME delegation path.

Authorize enablement against the target service and registration UIDs.
Use a short-lived service identity scoped to the approved name. DNS
publication alone never starts an order. Report unsupported targets
before ordering and never switch to custom mode automatically.

Each service generates, stores, rotates and destroys its TLS key in
protected storage within its own security boundary. Only a signed CSR
leaves that boundary for issuance. The certificate service never generates,
receives or stores the service key. It verifies the CSR signature and
requires the exact authorized name as the sole subject alternative name.
Reject extra identifiers or stale grants before ordering.

On initial issuance and renewal, return only the signed chain. Before
activation the service rechecks the target UID, hostname, validity,
trust chain and match to its local key. Keep secrets out of logs and status.

Persist pending orders across restarts, serialize renewals per target
and retry with jitter and CA backoff before expiry. Preserve the last
valid certificate if activation fails. Alert the service team before
the recovery window closes. On removal cancel pending work, revoke grants
and retire managed keys. An explicit switch to custom mode transfers
renewal responsibility only after verifying the replacement.

### Account isolation and retirement

A CA can reuse an existing authorization without another TXT lookup.
Datum creates a distinct ACME account and signing key for each network
UID, target UID and grant. Never share accounts across VPCs, workloads,
host and wildcard grants, or test and production. Persist this binding
across retries and restarts. Keep account keys in the managed signer.
Only the managed issuer may request signatures for the live binding.
Customer workloads receive neither the key nor a generic signing API.

On removal, grant withdrawal, handoff or suspected compromise, block new
orders and signing for that binding immediately. Cancel retries and clear
pending proofs. Use an isolated retirement process to revoke affected
certificates and [deactivate the account](https://www.rfc-editor.org/rfc/rfc8555.html#section-7.3.6).
Deactivation alone leaves issued certificates valid. Track both outcomes,
retry failures and alert on incomplete retirement. Destroy the retired
key after cleanup. After compromise require fresh credentials, a new
account and revalidation before resuming. Custom clients own the same
retirement duties for their accounts.

### DNS-01 authorization

DNS operates the public zone and a privately reachable challenge API.
Limit public data beyond DNS infrastructure to PSL verification, challenge
TXT and [CAA](https://letsencrypt.org/docs/caa/). Set both `issue` and
`issuewild` to `letsencrypt.org;validationmethods=dns-01` at `gvpc.dev`.

Provide revocable, expiring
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

### Restricted access to Let's Encrypt

Network services provides redundant platform egress for the managed
issuer and its fixed readiness probes. No VPC route, forwarding proxy
or general internet access is added. A VPC owner can disable managed
ACME for the network. Show the renewal impact before confirmation, stop
orders, probes and renewals, and report Disabled. Isolated retirement
remains available for revocation and deactivation.

The trusted client constructs requests for the [production directory](https://letsencrypt.org/docs/acme-protocol-updates/)
at `https://acme-v02.api.letsencrypt.org/directory`. Allow only that exact
host on HTTPS port 443 for every request, including directory-provided
URLs and order links. Reject redirects, alternate authorities and caller
supplied destinations. Derive TLS SNI, certificate hostname verification
and HTTP authority from the same approved name. The client terminates
its own TLS connection directly with the CA. Shared CDN addresses never
authorize a destination. Restrict staging to separate test identities
and `acme-staging-v02.api.letsencrypt.org`.

### DNS self-checks

A private resolver endpoint exposes public authority discovery and TXT
answers so the private zone cannot hide challenges. Bound retries using
positive and negative TTLs. Report propagation timeouts. Provide tested
integrations for cert-manager, certbot, lego and Caddy.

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
| ACMEReachable | The authorized managed issuer path resolves and fetches the production directory over verified HTTPS and reaches the advertised nonce endpoint. |
| CertificateChallengesReady | All four conditions above are current and true. |

Report challenge publication only after exact readback through both views.
For custom clients expose DNS readiness independently of managed egress.
Datum cannot attest to customer-managed installation.

### Managed service conditions

Require `Published=True` on the mirror's current registration and
contribution, with `status.publishedRevision` matching the intended
revision. Regional acknowledgments alone cannot prove local resolution.
Verify expected answers on each enabled path.

| Condition | Evidence required for True |
|---|---|
| HTTPSReady | Current private publication and a fresh in-VPC TLS handshake on every serving path confirm the requested hostname, trusted chain and expected active certificate for this service generation. |
| RenewalHealthy | Renewal is scheduled within the safe window and no renewal failure remains unresolved. |

For all conditions check UIDs, observed generations, leases and evidence
freshness. Report Unknown for missing or stale evidence and False for
known failures, including the dependency and region. Only True establishes
readiness. Show URL, active revision, expiry, next attempt and last error.
Renewal can fail while HTTPS remains ready. Expiry or a failed handshake
makes HTTPSReady false. TLS readiness does not guarantee application health.

## Production readiness review questionnaire

### Feature enablement and rollback

Backfill in stages. Check namespace conflicts and budget the extra zone
separately to preserve existing associations at capacity. On feature
rollback stop challenges, revoke grants, clean up TXT values and withdraw
the mirror while preserving `datum.internal` and the assignment. Retire
the label on deletion. Before name reuse address old certificates and CA
authorizations explicitly. Removing TXT records invalidates neither.

### Rollout, upgrade, and rollback planning

Limit trials to controlled test tenants until Let's Encrypt and supported
browsers recognize `gvpc.dev` in the Public Suffix List. Verify independent
registered-domain limits and browser cookie boundaries before general
availability. If declined, pause multi-tenant rollout and revisit the domain.

Before release, verify these scenarios in staging and validate production
with controlled orders.

- Prove managed activation and unattended rotation without a customer
  gateway through restart and failover. Exercise failed activation,
  expiry alerts and rollback. Test handoff, issuance and unattended renewal
  with each supported custom client.
- Verify that no service TLS key reaches the issuer during issuance or
  rotation. Reject invalid CSR signatures, extra names and key mismatches.
  Check DNS-01-only CAA policy for host and wildcard orders.
- Confirm rejection of cross-target account reuse, unauthorized TXT writes,
  workload egress, off-host links and redirects. Test owner disablement,
  compromise recovery and same-name recreation.
- Test concurrent challenges, negative caching, credential rotation and
  stale acknowledgments. Prove the resolver works before testing isolation.

Halt rollout on cross-VPC answers, unauthorized issuance or publication,
egress policy violations or false readiness.

### Monitoring requirements

Measure time to private publication, public TXT visibility, cleanup and
readiness recovery by region. Alert on failed canaries, stale evidence,
unexpected public records and ACME path failures. Set probe intervals,
freshness limits, availability targets and incident ownership before alpha.

### Dependencies

Coordinate the second managed zone and reserved suffix with
[Private DNS #922](https://github.com/datum-cloud/enhancements/pull/922).
Network services owns labels and restricted egress. DNS owns both views,
challenge publication and readiness evidence. Register and renew `gvpc.dev`,
delegate it to Datum authoritative DNS and submit it to the private PSL
section. Keep registrar access separate from challenge credentials.
Service teams own TLS activation and endpoint verification.

### Scalability

Plan for [new account limits per source IP and IPv6 range](https://letsencrypt.org/docs/rate-limits/)
separately from registered-domain limits. Budget shared egress capacity
for peak onboarding, recovery and failover. Queue registrations fairly
by VPC, honor CA retry times and monitor queue age and throttling. Prove
capacity before expanding rollout. Never pool accounts to relieve pressure.
Share probes only across equivalent serving paths. Use staging for
recurring issuance tests.

### Troubleshooting

Show the affected name, publication revision, last successful check and
next retry. Distinguish missing private answers, public propagation delay,
unreachable ACME endpoints, activation failures and TLS verification errors.

## Alternatives

- **A private certificate authority for `datum.internal`.** Keeps the existing
  names, but every client must install and trust a Datum root.
- **Customer-owned domains only.** Works only for customers who bring a domain
  and manage its public DNS. Planned as the next phase.
