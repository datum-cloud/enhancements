---
status: provisional
stage: alpha
latest-milestone: "v0.x"
---

# Datum Connect SDKs

- [Summary](#summary)
- [Motivation](#motivation)
  - [Goals](#goals)
  - [Non-Goals](#non-goals)
- [Proposal](#proposal)
  - [User Stories (Optional)](#user-stories-optional)
  - [Notes/Constraints/Caveats (Optional)](#notesconstraintscaveats-optional)
  - [Risks and Mitigations](#risks-and-mitigations)
- [Design Details](#design-details)
  - [Two implementations, one contract](#two-implementations-one-contract)
  - [The contract](#the-contract)
  - [The Rust core](#the-rust-core)
  - [Language bindings](#language-bindings)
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
Galactic VPC (gVPC) and reach its workloads over private addresses. Today the
only client is [connect-go][connect-go], a Go library that speaks MASQUE
CONNECT-IP ([RFC 9484][rfc9484]) over HTTP/3 and falls back to HTTP/2.

This enhancement proposes SDKs for Node.js, Python, Java, C, Rust, iOS and
Android, so that developers can build gVPC connectivity into their own
applications, services and devices in the language they already use.

A written [SDK contract](contract.md) defines how every SDK behaves, and a
shared conformance suite checks it. The contract is the single source of
truth: every SDK, connect-go included, conforms to it. connect-go stays the
Go SDK. A new Rust core with a C interface backs the other seven, with
bindings for each language.

## Motivation

The Connections service ([#883][issue-883]) gives consumers private access to
their gVPC from an office, a laptop, a server or another cloud. A desktop
application or a CLI covers people. It does not cover the software that needs
the same access:

- a mobile app that talks to a backend in the customer's gVPC;
- a Python or Java service running in another cloud that calls a database in
  the gVPC;
- a device or appliance, written in C or Rust, that reports into the gVPC;
- a Node.js or Electron application that ships its own connectivity.

Each of these needs a library it can embed, not a separate program to install.
Go reaches only some of them well: binding a Go library into Swift, Kotlin,
Python or C brings its runtime into the host process, and a Rust or C
developer will not adopt a library that needs one.

Without a shared definition, each SDK would decide for itself when to
reconnect, how to refresh a credential and when to give up. The result would
be clients that fail differently on the same network, and a support burden
that grows with every language.

### Goals

- Developers can connect an application to a gVPC from Node.js, Python, Java,
  C, Rust, Go, iOS and Android, with an SDK published to that language's usual
  package registry.
- Every SDK behaves the same way: the same states and events, the same
  reconnect and backoff rules, and the same handling of refused, rotated and
  revoked credentials.
- An SDK proves it conforms by passing a shared conformance suite before each
  release. connect-go is held to the same contract and suite as every other
  SDK.
- Mobile SDKs work inside the iOS and Android VPN frameworks.
- Server SDKs can reach the gVPC without elevated privileges or a virtual
  network interface.
- Go developers keep an SDK with no native dependencies.

### Non-Goals

- Tunnel protocols other than MASQUE CONNECT-IP.
- A connection profile fetched from Datum's API. The SDKs take an endpoint, a
  VPC and a credential. A profile API belongs to the
  Connections service and would be added to every SDK through the contract.
- Browser support. Browsers cannot open a TUN device or send raw IP packets.
- Datum's own desktop application and CLI. They use these SDKs, but are
  tracked separately.
- IPv4 inside the tunnel and DNS for gVPC names. The provider carries IPv6
  only today, and the contract records DNS as an open question.

## Proposal

Datum publishes one SDK per language, all built to one written contract:

| SDK | Built on |
|-----|----------|
| Go | connect-go |
| Rust | The Rust core, used directly |
| C | The Rust core's C interface |
| Python, Node.js, Java and Kotlin | Bindings to the Rust core |
| iOS and macOS | Swift bindings to the Rust core |
| Android | Kotlin bindings to the Rust core |

Every SDK exposes the same objects, described in the
[contract](contract.md#object-model): a client that keeps one tunnel up, a
credential source it asks on every attempt, a device where packets come from
and go to, and the events, network and counters the application reads. Each
SDK follows its language's conventions for naming, asynchronous code and
errors.

### User Stories (Optional)

#### An iOS developer adds gVPC access to an app

The developer adds the SDK and a VPN extension to their app. In the
extension they create a client with the provider's address, the
VPC and a credential source that reads the token from the keychain, and hand
it the extension's packet flow. When the client reports `up`, the extension
applies the assigned address and routes to the tunnel settings. When the
phone moves from Wi-Fi to cellular, the extension tells the client, and the
client reconnects at once with the same address.

#### A Python service in another cloud calls a database in the gVPC

The service cannot create a virtual network interface in its container, so
it uses the userspace mode: the SDK keeps the tunnel up and the service
connects to the database's gVPC address through the SDK. When its token is
rotated, the SDK picks up the new one on the next attempt without a restart.

#### A device maker ships a C agent

The agent embeds the C SDK. It runs the client on its own thread, receives
state changes through a callback, and stops the client at shutdown. The same
behavior and the same conformance results apply as for every other SDK.

#### A Node.js application keeps its users connected

An Electron application adds the SDK. It listens for state changes to show
connection status, and reads the counters to show throughput.

### Notes/Constraints/Caveats (Optional)

- **connect-go predates the contract.** It is pre-release, with no version
  tagged. Where it differs from the contract, connect-go changes to match.
- **The provider carries IPv6 only, one VPC per client.** Every SDK inherits
  these limits from the service, not from its own design.
- **Virtual interfaces need privileges.** A client that creates a virtual
  network interface needs elevated privileges. Server SDKs that cannot get
  them need the userspace mode, which is new work in both cores.
- **iOS hands over packets, not an interface.** The iOS VPN framework gives
  the extension a packet flow rather than an interface, so the core needs a
  packet I/O device mode.
- **Node.js has no stable QUIC.** Node.js has no stable built-in QUIC
  support, so a pure JavaScript client could not use HTTP/3.

### Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| The Go and Rust implementations drift apart | Both must pass the same conformance suite before every release, and a contract change lands with the scenarios that test it |
| An implementation passes the suite but misbehaves on real networks | Test both implementations against a real provider, not only the test provider, before their first release under the contract |
| A bug in parsing network data is exploitable, since the client parses data from the network | A memory-safe language for the new core, and a security review before beta |
| Credentials leak through logs or crash reports | The contract forbids logging credentials, grants or authorization headers at any level |
| The team takes on a second language and toolchain | Keep the core small, and start with one binding to learn the cost before committing to all seven |
| Mobile platforms reject the SDK (memory limits, background rules, store review) | Prove the SDK inside each platform's VPN extension limits early, with a sample app per platform |

Security review covers the core's parsers and its credential handling. UX
review covers each SDK's public API against its language's conventions.

## Design Details

### Two implementations, one contract

```
                     SDK contract + conformance suite
                    ┌──────────────┴──────────────┐
               connect-go (Go)            Rust core (C interface)
                    │            ┌────────┬───────┼───────┬────────┬────────┐
                 Go SDK        Rust      C     Python  Node.js   Java   iOS, Android
```

connect-go keeps serving Go users directly. Go developers get a library with
no native dependencies, and connect-go shares its language with the Galactic
data plane it connects to.

The other seven SDKs share one Rust core. A core in Rust brings no runtime or
garbage collector into the host process, links into C and Rust programs as a
native library, and can be bound into Swift, Kotlin, Python and Node.js from
one interface definition.

### The contract

The [SDK contract](contract.md) is the single, normative definition of SDK
behavior. Implementations follow the contract, never the other way around:
when an SDK and the contract disagree, the SDK is wrong and changes. A change
in behavior starts as a change to the contract and its scenarios, and every
SDK then adopts it. The contract covers:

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
- the conformance scenarios every SDK must pass.

Points that still need a decision are recorded as open questions in the
contract, and no SDK settles them on its own.

### The Rust core

The core implements every part of the contract once, for the seven SDKs
built on it:

- the client's states, reconnects and credential handling;
- the MASQUE tunnel over HTTP/3, with the fallback to HTTP/2 and the move
  back;
- the device modes.

It needs nothing from the host application, such as a runtime or an event
loop, and exposes one stable C interface that every binding wraps.

### Language bindings

Each binding wraps the core's C interface and presents it the way its
language expects: blocking calls or async calls, callbacks, streams or event
emitters, error codes or exceptions. The contract's
[language mapping](contract.md#language-mapping) lists the conventions for
each language. A binding adds no behavior of its own, so every SDK built on
the core behaves the same.

### Device modes

| Mode | Where the packets are | Used by |
|------|------------------------|---------|
| TUN | A virtual network interface the SDK creates | Desktop and server agents |
| File descriptor | A virtual interface an OS VPN framework hands over | Android, Linux |
| Packet I/O | The application hands packets in and takes packets out | iOS VPN extensions, embedding |
| Userspace | A network stack inside the SDK, reached through the SDK | Server SDKs without privileges |

Packet I/O and userspace modes are new work in connect-go and in the Rust
core.

### Conformance suite

The suite is a test provider plus the contract's scenarios. The provider
speaks real CONNECT-IP over HTTP/3 and HTTP/2, and a test can change its
behavior between steps: refuse HTTP/3, rotate its token, end a session.
Tests in any language drive the same provider, so every SDK is checked
against the same behavior.

The contract lists 54 scenarios, grouped as Core, Credentials, MASQUE and
Devices. A release of any SDK requires a passing run against the contract
version it claims.

### Versioning

- Every SDK states the contract version it implements, readable at run time.
- connect-go and the Rust core version independently, but a release of either
  states the contract version it meets.
- The SDKs built on the Rust core share its version, so they never mix core
  versions.

## Production Readiness Review Questionnaire

The SDKs are client libraries that run in customers' applications. They add
no API types and no controllers, and change nothing in Datum's clusters, so
most of this questionnaire concerns the Connections service rather than this
enhancement.

### Feature Enablement and Rollback

#### How can this feature be enabled / disabled in a live cluster?

- [x] Other
  - Describe the mechanism: an application opts in by adding an SDK. Access
    to a gVPC is enabled and revoked through the Connections service and its
    credentials, not through the SDKs.
  - Will enabling / disabling the feature require downtime of the control
    plane? No.
  - Will enabling / disabling the feature require downtime or reprovisioning
    of a node? No.

#### Does enabling the feature change any default behavior?

No. Nothing changes for an application that does not use an SDK.

#### Can the feature be disabled once it has been enabled (i.e. can we roll back the enablement)?

Yes. Revoking a client's credential in the Connections service stops it: the
contract requires every SDK to stop with `revoked` rather than retry a refused
credential forever.

#### What happens if we reenable the feature if it was previously rolled back?

A client given a new credential connects again and is assigned the same
network.

#### Are there any tests for feature enablement/disablement?

The conformance suite covers credential refusal, rotation and revocation.

### Rollout, Upgrade and Rollback Planning

#### How can a rollout or rollback fail? Can it impact already running workloads?

A faulty SDK release affects only the applications that upgrade to it. Each
SDK is versioned and published separately, so an application can pin the
previous version. A change in the provider that breaks the contract would
affect every SDK at once, which is why provider changes must pass the
conformance suite too.

#### What specific metrics should inform a rollback?

On the provider: refused requests by status and client version, sessions
that end within a minute of starting, and HTTP/2 fallback rate by client
version.

#### Were upgrade and rollback tested? Was the upgrade->downgrade->upgrade path tested?

Not yet. The SDKs keep no state across restarts, so an application moves
between versions by restarting with the other version.

#### Is the rollout accompanied by any deprecations and/or removals of features, APIs, fields of API types, flags, etc.?

No.

### Monitoring Requirements

#### How can an operator determine if the feature is in use by workloads?

<<[UNRESOLVED client identification ]>>
The provider cannot tell which SDK or version a client runs. Should every SDK
identify itself, its version and its contract version when it connects, so
the provider can count sessions per SDK?
<<[/UNRESOLVED]>>

#### How can someone using this feature know that it is working for their instance?

- [x] Other
  - Details: every SDK reports its state (`up`, `fallback`, `down` and the
    terminal states) as events and as a snapshot, with the assigned network
    and the transport in use, and counts packets, bytes, reconnects and drops.
    Applications surface these to their users.

#### What are the reasonable SLOs (Service Level Objectives) for the enhancement?

SLOs belong to the Connections service. For the SDKs, the bar is behavioral:
a client reconnects after a provider restart within its backoff bound (30
seconds by default), and moves from HTTP/2 back to HTTP/3 without a
reconnect once HTTP/3 becomes available.

#### What are the SLIs (Service Level Indicators) an operator can use to determine the health of the service?

- [x] Other
  - Details: the provider's session metrics, split by client SDK and version
    once clients identify themselves.

#### Are there any missing metrics that would be useful to have to improve observability of this feature?

Sessions, refusals and fallbacks per SDK and version, which need the client
identification above.

### Dependencies

#### Does this feature depend on any specific services running in the cluster?

- The Connections service's MASQUE provider
  - Usage description: every SDK connects to it.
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
exponential backoff, up to 30 seconds, applies to every SDK and limits how
often each client retries.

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

Compare session failures by SDK and version, once clients identify
themselves, to tell a client bug from a provider problem.

## Implementation History

- 2026-12-02: SDK contract drafted, and this enhancement opened as
  `provisional`.

## Drawbacks

- **Two implementations.** Every change to the client's behavior lands twice,
  in Go and in Rust, for as long as both exist. The conformance suite catches
  drift but does not remove the work.
- **A second language.** The team's services are written in Go. Rust adds a
  toolchain, CI and review load.
- **Native packaging.** Shipping a native library for every platform and
  language is a standing cost in build and release work.

## Alternatives

- **One Go core everywhere.** Bind connect-go into every other language. It
  is the cheapest start. It was not chosen because Go's runtime, made for
  standalone programs, would run inside every host application: each
  language needs hand-written glue around it, it competes for memory inside
  mobile VPN extensions, and Rust and C developers get a second-class
  library. It remains the fallback if the team cannot take on Rust.
- **A C core.** No runtime and the widest reach, but the client parses
  untrusted data from the network, and new code of that kind in C carries a
  memory-safety risk the team would have to manage indefinitely.
- **Native implementations per language.** Each SDK written from scratch in
  its own language. Seven implementations to keep in step, and not all
  languages have a usable QUIC stack: Node.js has none outside experimental
  builds.
- **Only a sidecar.** Ship connect-go as a program and give every language a
  thin client that drives it. It works for desktop and server applications,
  but not for mobile, where the VPN extension must contain the code, nor for
  applications that need a library rather than a second process.

[connect-go]: https://github.com/datum-cloud/connect-go
[rfc9484]: https://datatracker.ietf.org/doc/rfc9484/
[issue-883]: https://github.com/datum-cloud/enhancements/issues/883
