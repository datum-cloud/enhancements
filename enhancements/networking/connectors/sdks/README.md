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
MASQUE CONNECT-IP ([RFC 9484][rfc9484]) tunnel or, when the application
chooses it, a WireGuard tunnel.

This enhancement defines the Datum Connect SDK: the library an application
embeds to join a gVPC.

A written [SDK contract](contract.md) is the single source of truth for the
SDK's behavior: its states and events, how it reconnects, how it handles
credentials, how it behaves on the wire, and how it exchanges packets with the
host. A conformance suite checks the SDK against the contract.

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

That library has to behave predictably: when it reconnects, how it refreshes
a credential and when it gives up. Applications built on it, and the people
who support them, depend on that behavior being written down and tested.

### Goals

- Applications can embed gVPC connectivity, whether they run on a phone, a
  desktop, a server or a device.
- The SDK's behavior is defined in one place: its states and events, its
  reconnect and backoff rules, and its handling of refused, rotated and
  revoked credentials.
- The contract is the single source of truth. The SDK proves it conforms by
  passing the conformance suite before each release.
- The SDK works inside the VPN frameworks of mobile operating systems.
- Server applications can reach the gVPC without elevated privileges or a
  virtual network interface.

### Non-Goals

- Tunnel protocols other than MASQUE CONNECT-IP and WireGuard, and falling
  back from one of those to the other.
- How the SDK is built, packaged and published.
- A connection profile fetched from Datum's API. The SDK takes an endpoint, a
  VPC and a credential. A profile API belongs to the Connections service and
  would be added to the SDK through the contract.
- Browser support. Browsers cannot open a virtual network interface or send
  raw IP packets.
- Datum's own desktop application and CLI. They use the SDK, but are tracked
  separately.
- IPv4 inside the tunnel and DNS for gVPC names. The provider carries IPv6
  only today and assigns no DNS servers.

## Proposal

The SDK presents these objects, described in the
[contract](contract.md#object-model):

- a **client** that keeps one tunnel to the gVPC up;
- a **credential source** the client asks for a credential on every attempt;
- a **device** where packets come from and go to;
- the **events**, **network** and **counters** the application reads.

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
happen, and stops the client at shutdown.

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
| The SDK drifts from the contract | The SDK passes the conformance suite before every release, and a contract change lands together with the scenarios that test it |
| The SDK passes the suite but misbehaves on real networks | Test the SDK against a real provider, not only the test provider, before its first release |
| A bug in handling network data is exploitable, since the client parses data from the provider | The SDK treats all provider data as untrusted, and gets a security review before beta |
| Credentials leak through logs or crash reports | The contract forbids logging credentials, grants, authorization headers or WireGuard private keys at any level |
| Mobile platforms reject the SDK (memory limits, background rules, store review) | Prove the SDK inside each platform's VPN extension limits early, with a sample app |

Security review covers how the SDK handles provider data and credentials. UX
review covers the SDK's public API.

## Design Details

### The contract

The [SDK contract](contract.md) is the single, normative definition of the
SDK's behavior. The SDK follows the contract, never the other way around:
when the SDK and the contract disagree, the SDK is wrong and changes. A change
in behavior starts as a change to the contract and its scenarios, and the SDK
then adopts it. The contract covers:

- the object model, error kinds, and the exact state names: `connecting`,
  `up`, `fallback`, `down`, `revoked`, `replaced`, `incompatible`;
- the client lifecycle: each attempt, the exponential backoff, refetching a
  refused credential once before giving up, network changes, and how events
  reach a slow reader;
- credential types, credential sources, and the grant format;
- the session every tunnel runs in, whatever its protocol: the request and
  the contract version it carries, how refusals map to errors, how the
  assigned network is built, moves between sessions, why the provider ended
  a session, and the packet rules;
- the transport interface between the client's core and a transport, so
  each SDK separates them the same way and the core can be tested against a
  scripted transport;
- what each transport has to define, and two transports in their own
  documents, which an application chooses between: the
  [MASQUE transport](transports/masque.md), CONNECT-IP over HTTP/3 with the
  HTTP/2 fallback and the move back to HTTP/3, and the
  [WireGuard transport](transports/wireguard.md);
- device modes, applying the network to the host, and logging rules;
- the conformance scenarios the SDK must pass.

Points that still need a decision are recorded as open questions in the
contract.

### The SDK's parts

```
  Application
      │  configuration, credential source, network changes
      ▼
  ┌──────────────────────── Datum Connect SDK ────────────────────────┐
  │  Client: states, events, reconnects, credential refetch            │
  │  Tunnel: MASQUE (HTTP/3, falling back to HTTP/2) or WireGuard      │
  │  Device: TUN, file descriptor, packet I/O or userspace             │
  └────────────────────────────────────────────────────────────────────┘
      │  session, CONNECT-IP or WireGuard    ▲  packets
      ▼                                      │
  Datum Connect provider ──► gVPC        Host or application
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

The userspace mode is not yet defined in the contract. It is an open question
there.

### Conformance suite

The suite is a test provider plus the contract's scenarios. The provider
speaks real CONNECT-IP over HTTP/3 and HTTP/2 and real WireGuard, and a test
can change its behavior between steps: refuse HTTP/3 or WireGuard, rotate its
token, end a session with a reason.

The contract lists 90 scenarios. Core, Credentials, Session and Devices are
in the contract, and MASQUE and WireGuard are in their transport documents.
A release of the
SDK requires a passing run against the contract version it claims.

### Versioning

- The contract carries a version. A change that an existing SDK release would
  fail is a new major version.
- The SDK states the contract version it meets, readable at run time, and
  sends it on every connection as `galactic-contract-version`.
- The provider admits a client whose contract major version it supports.
  While the contract is at version 0, each minor version counts as a major
  version.
- The provider refuses a missing or unsupported contract version with a
  compatibility refusal that lists the versions it supports. The SDK reports
  it as its own error kind, `IncompatibleContract`, and ends in the terminal
  state `incompatible`, never as a credential or configuration problem.
- The SDK SHOULD also send its build version, as `galactic-sdk-version`, for
  diagnostics only. Compatibility depends on the contract version alone: a
  compatible client that omits its build version still connects.
- While clients meeting an older version remain, the provider SHOULD support
  it alongside the newer ones. Dropping a version refuses those clients, which
  stop in `incompatible`, so the provider keeps it until its session count by
  contract version shows none of them left.
- Conformance scenarios MASQUE-23 to MASQUE-25 cover both outcomes.

See the contract's [Contract version](contract.md#contract-version) section.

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
breaks the contract would affect every application at once. The conformance
suite tests clients only, so it does not catch that. Provider-side checks,
including that a `0.1` session gets no `SESSION_END` and a `0.2` session
does, are not defined yet and are needed before the provider ships `0.2`.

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

Every client sends the contract version it meets when it connects, and
usually its SDK build version too (see [Versioning](#versioning)). The
provider counts sessions by contract version, and by build version where the
client sent one.

#### How can someone using this feature know that it is working for their instance?

- [x] Other
  - Details: the SDK reports its state (`up`, `fallback`, `down` and the
    terminal states) as events and as a snapshot, with the assigned network
    and the transport in use, and counts packets, bytes, reconnects and drops.
    Applications surface these to their users.

#### What are the reasonable SLOs (Service Level Objectives) for the enhancement?

SLOs belong to the Connections service. For the SDK, the bar is behavioral:
a client reconnects after a provider restart within its backoff bound (30
seconds by default), and a MASQUE tunnel moves from HTTP/2 back to HTTP/3
without a reconnect once HTTP/3 becomes available.

#### What are the SLIs (Service Level Indicators) an operator can use to determine the health of the service?

- [x] Other
  - Details: the provider's session metrics, split by contract version and by
    SDK build version.

#### Are there any missing metrics that would be useful to have to improve observability of this feature?

Sessions, refusals and fallbacks per contract version and SDK build version,
from the version headers clients send. Compatibility refusals by contract
version show which clients still need to upgrade.

### Dependencies

#### Does this feature depend on any specific services running in the cluster?

- The Connections service's provider, for MASQUE and WireGuard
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

No. Clients talk to the provider, not to Datum's API.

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
alive while idle, plus a second one for a few seconds while a MASQUE tunnel
moves from HTTP/2 to HTTP/3. A WireGuard client also adds one WireGuard peer on the
provider for each session.

#### Can enabling / using this feature result in resource exhaustion of some node resources (PIDs, sockets, inodes, etc.)?

On the provider, a reconnect storm after an outage. The contract's
exponential backoff, up to 30 seconds, applies to every client and limits how
often each one retries.

### Troubleshooting

#### How does this feature react if the API server is unavailable?

It doesn't depend on it. Clients connect to the provider directly.

#### What are other known failure modes?

- A credential is refused
  - Detection: the client reports `revoked` after one refetch.
  - Mitigations: issue a new credential.
  - Diagnostics: the SDK's logs name the refusal status, never the
    credential.
  - Testing: conformance scenarios CORE-07 to CORE-11.
- UDP is blocked on the client's network
  - Detection: a MASQUE client reports `fallback` with transport `h2`. A
    WireGuard client stays `down` and keeps retrying.
  - Mitigations: none needed for MASQUE. For WireGuard, configure the client
    to use MASQUE.
  - Diagnostics: the SDK logs each transport failure.
  - Testing: conformance scenarios MASQUE-05 and WG-06.
- The provider doesn't offer WireGuard
  - Detection: a WireGuard client reports `down` with a 501 provider status.
  - Mitigations: configure the client to use MASQUE.
  - Diagnostics: the provider's 501 refusal is logged.
  - Testing: conformance scenario WG-05.
- The provider no longer supports the SDK's contract version
  - Detection: the client reports `incompatible`, with the versions the
    provider supports.
  - Mitigations: upgrade the application to an SDK release that meets a
    supported contract version.
  - Diagnostics: the provider counts compatibility refusals by contract
    version.
  - Testing: conformance scenario MASQUE-25.

#### What steps should be taken if SLOs are not being met to determine the problem?

Compare session failures by SDK build version and contract version to tell a
client bug from a provider problem.

## Implementation History

- 2026-12-02: SDK contract drafted, and this enhancement opened as
  `provisional`. The SDK sends its contract version when it connects, and an
  unsupported version is refused with a compatibility error.
- 2026-12-07: Contract version 0.2 separates Datum Connect from MASQUE. The
  session, refusals, assigned network and packet rules stay in the contract,
  and MASQUE moves to its own transport document. The provider can now say
  why it ended a session, which settles how a replaced session is reported.
- 2026-12-07: Contract version 0.3 adds WireGuard as a second transport that
  an application can choose instead of MASQUE. MASQUE stays the default, and
  a client never falls back from one transport to the other.

## Drawbacks

- **Every behavior change goes through the contract.** Changing how the SDK
  behaves means changing the contract and its scenarios first, then the SDK.
  That is slower than changing the code alone.
- **The test provider must track the real one.** The conformance suite is
  only as good as its provider's match with the production provider, and
  keeping them in step is ongoing work.

## Alternatives

- **A separate agent instead of an embedded library.** Datum ships a program
  that applications drive. It suits desktops and servers, but not mobile
  apps, whose VPN extension must contain the code, nor applications that
  need a library rather than a second process.
- **The contract as prose only, without a conformance suite.** The contract
  is written down but not tested. Without scenarios and a test provider,
  nothing shows that a release of the SDK still meets it.
- **WireGuard configured through a separate control-plane API.** The client
  registers its key with an API and gets back a WireGuard configuration, as
  in Tailscale's model, and nothing but WireGuard runs afterwards. Stock
  WireGuard clients could use it too. But the API would need its own way to
  push network updates, and WireGuard drops an unknown peer silently, so the
  client couldn't tell a revoked credential or a replaced session from a
  network fault. A session over HTTPS keeps the contract's credential,
  refusal and update rules the same for both transports.
- **WireGuard only, without MASQUE.** WireGuard runs over UDP only. Networks
  that block UDP would have no path at all, where MASQUE over HTTP/2 still
  gets through on TCP port 443.
- **WireGuard preferred, with fallback to MASQUE.** The client tries
  WireGuard first and moves between the two transports as the path allows.
  It needs rules for moving a live tunnel between protocols, for two
  sessions per connector during a move, and for a path whose MTU WireGuard
  can't use, and on a network that blocks UDP it waits for WireGuard to fail
  before it connects. Letting the application choose one transport keeps
  each one's behavior simple to state and to test.

[rfc9484]: https://datatracker.ietf.org/doc/rfc9484/
[issue-883]: https://github.com/datum-cloud/enhancements/issues/883
