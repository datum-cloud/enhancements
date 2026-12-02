---
status: provisional
stage: alpha
latest-milestone: "v0.x"
---

# Datum Connect SDK

- [Summary](#summary)
- [Motivation](#motivation)
  - [Goals](#goals)
  - [Non-Goals](#non-goals)
- [Proposal](#proposal)
  - [User Stories (Optional)](#user-stories-optional)
  - [Notes/Constraints/Caveats (Optional)](#notesconstraintscaveats-optional)
  - [Risks and Mitigations](#risks-and-mitigations)
- [Design Details](#design-details)
  - [The contract](#the-contract)
  - [The SDK's parts](#the-sdks-parts)
  - [Device modes](#device-modes)
  - [Conformance suite](#conformance-suite)
  - [Versioning](#versioning)
- [Production Readiness Review Questionnaire](#production-readiness-review-questionnaire)
  - [Feature Enablement and Rollback](#feature-enablement-and-rollback)
  - [Rollout, Upgrade and Rollback Planning](#rollout-upgrade-and-rollback-planning)
  - [Monitoring Requirements](#monitoring-requirements)
  - [Dependencies](#dependencies)
  - [Scalability](#scalability)
  - [Troubleshooting](#troubleshooting)
- [Implementation History](#implementation-history)
- [Drawbacks](#drawbacks)
- [Alternatives](#alternatives)

## Summary

Datum Connect lets an application or a device outside Datum's platform join a
Galactic VPC (gVPC) and reach its workloads over private addresses, through a
MASQUE CONNECT-IP ([RFC 9484][rfc9484]) tunnel.

This enhancement defines the Datum Connect SDK: the library an application
embeds to join a gVPC. It defines what the SDK does, not how any one
implementation of it is built.

A written [SDK contract](contract.md) is the single source of truth for the
SDK's behavior: its states and events, how it reconnects, how it handles
credentials, how it behaves on the wire, and how it exchanges packets with the
host. Every implementation conforms to the contract and proves it by passing
a shared conformance suite.

## Motivation

The Connections service ([#883][issue-883]) gives consumers private access to
their gVPC from an office, a laptop, a server or another cloud. A desktop
application or a CLI covers people. It does not cover the software that needs
the same access:

- a mobile app that talks to a backend in the customer's gVPC;
- a service running in another cloud that calls a database in the gVPC;
- a device or appliance that reports into the gVPC;
- a desktop application that ships its own connectivity.

Each of these needs a library it can embed, not a separate program to
install.

Without one definition of that library, each implementation would decide for
itself when to reconnect, how to refresh a credential and when to give up.
The result would be clients that fail differently on the same network, and a
support burden that grows with every implementation.

### Goals

- Applications can embed gVPC connectivity, whether they run on a phone, a
  desktop, a server or a device.
- Every implementation of the SDK behaves the same way: the same states and
  events, the same reconnect and backoff rules, and the same handling of
  refused, rotated and revoked credentials.
- The contract is the single source of truth. An implementation proves it
  conforms by passing the shared conformance suite before each release.
- The SDK works inside the VPN frameworks of mobile operating systems.
- Server applications can reach the gVPC without elevated privileges or a
  virtual network interface.

### Non-Goals

- Tunnel protocols other than MASQUE CONNECT-IP.
- Which languages and platforms the SDK is implemented for, and how each
  implementation is built, packaged and published. Those are decided per
  implementation, within this contract.
- A connection profile fetched from Datum's API. The SDK takes an endpoint, a
  VPC and a credential. A profile API belongs to the Connections service and
  would be added to the SDK through the contract.
- Browser support. Browsers cannot open a virtual network interface or send
  raw IP packets.
- Datum's own desktop application and CLI. They use the SDK, but are tracked
  separately.
- IPv4 inside the tunnel and DNS for gVPC names. The provider carries IPv6
  only today, and the contract records DNS as an open question.

## Proposal

The SDK presents the same objects in every implementation, described in the
[contract](contract.md#object-model):

- a **client** that keeps one tunnel to the gVPC up;
- a **credential source** the client asks for a credential on every attempt;
- a **device** where packets come from and go to;
- the **events**, **network** and **counters** the application reads.

An implementation follows its platform's conventions for naming, asynchronous
calls and errors, but keeps the meaning the contract gives each object.

### User Stories (Optional)

#### A mobile app joins the gVPC

The developer embeds the SDK in their app's VPN extension. They create a
client with the provider's address, the VPC and a credential source that
reads the token from the device's secure storage, and hand it the packets the
operating system gives the extension. When the client reports `up`, the
extension applies the assigned address and routes. When the phone moves from
Wi-Fi to cellular, the extension tells the client, and the client reconnects
at once with the same address.

#### A service in another cloud calls a database in the gVPC

The service cannot create a virtual network interface in its container, so it
uses the userspace mode: the SDK keeps the tunnel up and the service connects
to the database's gVPC address through the SDK. When its token is rotated, the
SDK picks up the new one on the next attempt without a restart.

#### A device maker ships an agent

The agent runs the client in the background, receives state changes as they
happen, and stops the client at shutdown. It behaves exactly as every other
use of the SDK does, because every implementation passes the same conformance
suite.

#### A desktop application keeps its users connected

The application listens for state changes to show connection status, and
reads the counters to show throughput.

### Notes/Constraints/Caveats (Optional)

- **The provider carries IPv6 only, one VPC per client.** The SDK inherits
  these limits from the service, not from its own design.
- **Virtual interfaces need privileges.** A client that creates a virtual
  network interface needs elevated privileges. Applications that cannot get
  them use the userspace mode.
- **Some platforms hand over packets, not an interface.** A mobile VPN
  framework can give the application a stream of packets rather than an
  interface, so the SDK has a packet I/O device mode.

### Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| Implementations drift apart | Every implementation passes the same conformance suite before every release, and a contract change lands together with the scenarios that test it |
| An implementation passes the suite but misbehaves on real networks | Test each implementation against a real provider, not only the test provider, before its first release |
| A bug in handling network data is exploitable, since the client parses data from the provider | Implementations treat all provider data as untrusted, and each gets a security review before beta |
| Credentials leak through logs or crash reports | The contract forbids logging credentials, grants or authorization headers at any level |
| Mobile platforms reject the SDK (memory limits, background rules, store review) | Prove the SDK inside each platform's VPN extension limits early, with a sample app |

Security review covers how an implementation handles provider data and
credentials. UX review covers each implementation's public API against its
platform's conventions.

## Design Details

### The contract

The [SDK contract](contract.md) is the single, normative definition of the
SDK's behavior. Implementations follow the contract, never the other way
around: when an implementation and the contract disagree, the implementation
is wrong and changes. A change in behavior starts as a change to the contract
and its scenarios, and every implementation then adopts it. The contract
covers:

- the object model, error kinds, and the exact state names: `connecting`,
  `up`, `fallback`, `down`, `revoked`, `replaced`;
- the client lifecycle: each attempt, the exponential backoff, refetching a
  refused credential once before giving up, network changes, and how events
  reach a slow reader;
- credential types, credential sources, and the grant format;
- the MASQUE tunnel on the wire: the request, how refusals map to errors, how
  the assigned network is built, packet rules, and HTTP/2 fallback with the
  move back to HTTP/3;
- device modes, applying the network to the host, and logging rules;
- the conformance scenarios every implementation must pass.

Points that still need a decision are recorded as open questions in the
contract, and no implementation settles them on its own.

### The SDK's parts

```
  Application
      │  configuration, credential source, network changes
      ▼
  ┌──────────────────────── Datum Connect SDK ────────────────────────┐
  │  Client: states, events, reconnects, credential refetch            │
  │  Tunnel: MASQUE CONNECT-IP over HTTP/3, falling back to HTTP/2     │
  │  Device: TUN, file descriptor, packet I/O or userspace             │
  └────────────────────────────────────────────────────────────────────┘
      │  CONNECT-IP                          ▲  packets
      ▼                                      │
  Datum MASQUE provider ──► gVPC         Host or application
```

- **Client.** Owns the states and moves between them. It decides when to
  reconnect, when to refetch a credential and when to stop, and reports each
  change as an event.
- **Tunnel.** Opens the CONNECT-IP session, learns the assigned network,
  carries packets both ways, and moves between HTTP/3 and HTTP/2 as the path
  allows.
- **Device.** Exchanges packets with the host. The application chooses the
  mode; the client never closes the device.

The SDK never changes the host on its own. Applying the assigned network to
an interface is an optional step the application asks for.

### Device modes

| Mode | Where the packets are | Used by |
|------|------------------------|---------|
| TUN | A virtual network interface the SDK creates | Desktop and server agents |
| File descriptor | A virtual interface an OS VPN framework hands over | Mobile and desktop VPN frameworks |
| Packet I/O | The application hands packets in and takes packets out | Mobile VPN extensions, embedding |
| Userspace | A network stack inside the SDK, reached through the SDK | Applications without privileges |

An implementation states which modes it supports. The userspace mode is not
yet defined in the contract; it is an open question there.

### Conformance suite

The suite is a test provider plus the contract's scenarios. The provider
speaks real CONNECT-IP over HTTP/3 and HTTP/2, and a test can change its
behavior between steps: refuse HTTP/3, rotate its token, end a session. Every
implementation is checked against the same provider, so all of them are held
to the same behavior.

The contract lists 54 scenarios, grouped as Core, Credentials, MASQUE and
Devices. A release of any implementation requires a passing run against the
contract version it claims.

### Versioning

- The contract carries a version. A change that existing implementations
  would fail is a new major version.
- Every implementation states the contract version it meets, readable at run
  time.

## Production Readiness Review Questionnaire

The SDK is a client library that runs in customers' applications. It adds no
API types and no controllers, and changes nothing in Datum's clusters, so
most of this questionnaire concerns the Connections service rather than this
enhancement.

### Feature Enablement and Rollback

#### How can this feature be enabled / disabled in a live cluster?

- [x] Other
  - Describe the mechanism: an application opts in by embedding the SDK.
    Access to a gVPC is enabled and revoked through the Connections service
    and its credentials, not through the SDK.
  - Will enabling / disabling the feature require downtime of the control
    plane? No.
  - Will enabling / disabling the feature require downtime or reprovisioning
    of a node? No.

#### Does enabling the feature change any default behavior?

No. Nothing changes for an application that does not use the SDK.

#### Can the feature be disabled once it has been enabled (i.e. can we roll back the enablement)?

Yes. Revoking a client's credential in the Connections service stops it: the
contract requires the SDK to stop with `revoked` rather than retry a refused
credential forever.

#### What happens if we reenable the feature if it was previously rolled back?

A client given a new credential connects again and is assigned the same
network.

#### Are there any tests for feature enablement/disablement?

The conformance suite covers credential refusal, rotation and revocation.

### Rollout, Upgrade and Rollback Planning

#### How can a rollout or rollback fail? Can it impact already running workloads?

A faulty SDK release affects only the applications that upgrade to it, and an
application can pin the previous version. A change in the provider that
breaks the contract would affect every application at once, which is why
provider changes must pass the conformance suite too.

#### What specific metrics should inform a rollback?

On the provider: refused requests by status and client version, sessions
that end within a minute of starting, and HTTP/2 fallback rate by client
version.

#### Were upgrade and rollback tested? Was the upgrade->downgrade->upgrade path tested?

Not yet. The SDK keeps no state across restarts, so an application moves
between versions by restarting with the other version.

#### Is the rollout accompanied by any deprecations and/or removals of features, APIs, fields of API types, flags, etc.?

No.

### Monitoring Requirements

#### How can an operator determine if the feature is in use by workloads?

<<[UNRESOLVED client identification ]>>
The provider cannot tell which implementation or version a client runs.
Should every implementation identify itself, its version and its contract
version when it connects, so the provider can count sessions per
implementation?
<<[/UNRESOLVED]>>

#### How can someone using this feature know that it is working for their instance?

- [x] Other
  - Details: the SDK reports its state (`up`, `fallback`, `down` and the
    terminal states) as events and as a snapshot, with the assigned network
    and the transport in use, and counts packets, bytes, reconnects and drops.
    Applications surface these to their users.

#### What are the reasonable SLOs (Service Level Objectives) for the enhancement?

SLOs belong to the Connections service. For the SDK, the bar is behavioral:
a client reconnects after a provider restart within its backoff bound (30
seconds by default), and moves from HTTP/2 back to HTTP/3 without a
reconnect once HTTP/3 becomes available.

#### What are the SLIs (Service Level Indicators) an operator can use to determine the health of the service?

- [x] Other
  - Details: the provider's session metrics, split by implementation and
    version once clients identify themselves.

#### Are there any missing metrics that would be useful to have to improve observability of this feature?

Sessions, refusals and fallbacks per implementation and version, which need
the client identification above.

### Dependencies

#### Does this feature depend on any specific services running in the cluster?

- The Connections service's MASQUE provider
  - Usage description: every client connects to it.
    - Impact of its outage on the feature: clients report `down` and keep
      retrying with backoff.
    - Impact of its degraded performance or high-error rates on the feature:
      clients reconnect, or fall back to HTTP/2 when HTTP/3 fails.
- The grant authority that issues credentials
  - Usage description: applications obtain credentials from it.
    - Impact of its outage on the feature: running clients are unaffected;
      new and rotated credentials cannot be issued.

### Scalability

#### Will enabling / using this feature result in any new API calls?

No. Clients talk to the MASQUE provider, not to Datum's API.

#### Will enabling / using this feature result in introducing new API types?

No.

#### Will enabling / using this feature result in any new calls to the cloud provider?

No.

#### Will enabling / using this feature result in increasing size or count of the existing API objects?

No.

#### Will enabling / using this feature result in increasing time taken by any operations covered by existing SLIs/SLOs?

No.

#### Will enabling / using this feature result in non-negligible increase of resource usage in any components?

More clients means more provider sessions: one session per client, kept
alive while idle.

#### Can enabling / using this feature result in resource exhaustion of some node resources (PIDs, sockets, inodes, etc.)?

On the provider, a reconnect storm after an outage. The contract's
exponential backoff, up to 30 seconds, applies to every client and limits how
often each one retries.

### Troubleshooting

#### How does this feature react if the API server is unavailable?

It doesn't depend on it. Clients connect to the MASQUE provider directly.

#### What are other known failure modes?

- A credential is refused
  - Detection: the client reports `revoked` after one refetch.
  - Mitigations: issue a new credential.
  - Diagnostics: the SDK's logs name the refusal status, never the
    credential.
  - Testing: conformance scenarios CORE-07 to CORE-11.
- UDP is blocked on the client's network
  - Detection: the client reports `fallback` with transport `h2`.
  - Mitigations: none needed; the tunnel works over HTTP/2.
  - Diagnostics: the SDK logs each transport failure.
  - Testing: conformance scenario MASQUE-05.

#### What steps should be taken if SLOs are not being met to determine the problem?

Compare session failures by implementation and version, once clients
identify themselves, to tell a client bug from a provider problem.

## Implementation History

- 2026-12-02: SDK contract drafted, and this enhancement opened as
  `provisional`.

## Drawbacks

- **Every behavior change goes through the contract.** Changing how the SDK
  behaves means changing the contract and its scenarios first, then every
  implementation. That is slower than changing one implementation alone.
- **The test provider must track the real one.** The conformance suite is
  only as good as its provider's match with the production provider, and
  keeping them in step is ongoing work.
- **Existing implementations must change.** Where an implementation written
  before the contract differs from it, the implementation changes, which can
  break applications that relied on the old behavior.

## Alternatives

- **No shared contract.** Each implementation documents its own behavior. It
  is cheaper at first, but implementations drift, and applications on the
  same network fail in different ways.
- **A separate agent instead of an embedded library.** Datum ships a program
  that applications drive. It suits desktops and servers, but not mobile
  apps, whose VPN extension must contain the code, nor applications that
  need a library rather than a second process.
- **The contract as prose only, without a conformance suite.** Implementers
  read the contract and test against it themselves. Without shared scenarios
  and a shared test provider, nobody can show that two implementations agree.

[rfc9484]: https://datatracker.ietf.org/doc/rfc9484/
[issue-883]: https://github.com/datum-cloud/enhancements/issues/883
