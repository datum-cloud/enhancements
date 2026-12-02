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
  - [Packaging and releases](#packaging-and-releases)
  - [Delivery phases](#delivery-phases)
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
- [Infrastructure Needed (Optional)](#infrastructure-needed-optional)

## Summary

Datum Connect lets an application or a device outside Datum's platform join a
Galactic VPC (gVPC) and reach its workloads over private addresses. Today the
only client is [connect-go][connect-go], a Go library that speaks MASQUE
CONNECT-IP ([RFC 9484][rfc9484]) over HTTP/3 and falls back to HTTP/2.

This enhancement proposes SDKs for Node.js, Python, Java, C, Rust, iOS and
Android, so that developers can build gVPC connectivity into their own
applications, services and devices in the language they already use.

The SDKs share one behavior, defined in a written [SDK contract](contract.md)
and checked by a shared conformance suite. connect-go stays the pure Go SDK
and the reference implementation. A new Rust core with a C interface backs the
other seven, with bindings generated for each language.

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

Without a shared definition, each SDK would copy connect-go's behavior in its
own way: when to reconnect, how to refresh a credential, when to give up. The
result would be clients that fail differently on the same network, and a
support burden that grows with every language.

### Goals

- Developers can connect an application to a gVPC from Node.js, Python, Java,
  C, Rust, Go, iOS and Android, with an SDK published to that language's usual
  package registry.
- Every SDK behaves the same way: the same states and events, the same
  reconnect and backoff rules, and the same handling of refused, rotated and
  revoked credentials.
- An SDK proves it conforms by passing a shared conformance suite, run in its
  own CI, before each release.
- Mobile SDKs work inside the platform VPN frameworks: `NEPacketTunnelProvider`
  on iOS and `VpnService` on Android.
- Server SDKs can reach the gVPC without root or a TUN interface, through
  sockets on a userspace network stack.
- connect-go stays a pure Go library with no cgo.

### Non-Goals

- New tunnel protocols. WireGuard and IPsec drivers are planned for
  connect-go and would reach the other SDKs through the same core, but are
  not part of this enhancement.
- A connection profile fetched from Datum's API. The SDKs take an endpoint, a
  VPC and a credential, as connect-go does today. A profile API belongs to the
  Connections service and would be added to every SDK through the contract.
- Browser support. Browsers cannot open a TUN device or send raw IP packets.
- Datum's own desktop application and CLI. They use these SDKs, but are
  tracked separately.
- IPv4 inside the tunnel and DNS for gVPC names. The provider carries IPv6
  only today, and the contract records DNS as an open question.

## Proposal

Datum publishes one SDK per language, all built to one written contract:

| SDK | Built on | Package |
|-----|----------|---------|
| Go | connect-go, pure Go | Go module |
| Rust | The Rust core, used directly | crates.io |
| C | The Rust core's C interface and header | Release archives, and system packages later |
| Python | Bindings to the Rust core | PyPI wheels |
| Node.js | Bindings to the Rust core | npm, with prebuilt binaries |
| Java and Kotlin | Bindings to the Rust core | Maven Central |
| iOS and macOS | Swift bindings to the Rust core | Swift Package Manager |
| Android | Kotlin bindings to the Rust core | Maven Central (AAR) |

Every SDK exposes the same objects, described in the
[contract](contract.md#object-model): a client that keeps one tunnel up, a
credential source it asks on every attempt, a device where packets come from
and go to, and the events, network and counters the application reads. Each
SDK follows its language's conventions for naming, asynchronous code and
errors.

### User Stories (Optional)

#### An iOS developer adds gVPC access to an app

The developer adds the Swift package and a packet tunnel extension to their
app. In the extension they create a client with the provider's address, the
VPC and a credential source that reads the token from the keychain, and hand
it the extension's packet flow. When the client reports `up`, the extension
applies the assigned address and routes to the tunnel settings. When the
phone moves from Wi-Fi to cellular, the extension tells the client, and the
client reconnects at once with the same address.

#### A Python service in another cloud calls a database in the gVPC

The service installs the wheel. It cannot create a TUN interface in its
container, so it uses the userspace mode: the SDK keeps the tunnel up and the
service opens TCP connections to the database's gVPC address through the
SDK's socket API. When its token is rotated, the SDK picks up the new one on
the next attempt without a restart.

#### A device maker ships a C agent

The agent links the static library and includes the header. It runs the
client on its own thread, receives state changes through a callback, and
stops the client at shutdown. The same behavior and the same conformance
results apply as for every other SDK.

#### A Node.js application keeps its users connected

An Electron application installs the npm package, which carries prebuilt
binaries for each platform. It listens for `state` events to show connection
status, and reads `stats()` to show throughput.

### Notes/Constraints/Caveats (Optional)

- **connect-go is pre-release.** No version is tagged and its API can change.
  The contract is at version 0.1 and changes with it until connect-go reaches
  v1.
- **The provider carries IPv6 only, one VPC per client.** Every SDK inherits
  these limits from the service, not from its own design.
- **TUN interfaces need privileges.** On Linux a client that creates a TUN
  interface needs `CAP_NET_ADMIN`. Server SDKs that cannot get it need the
  userspace mode, which is new work in both cores.
- **iOS gives no file descriptor.** The packet tunnel extension hands over a
  packet flow object, so the core needs a packet I/O device mode alongside TUN
  and file descriptor devices.
- **Node.js has no usable QUIC.** Node's built-in `node:quic` module is
  experimental and is not compiled into official Node.js builds, including
  the v28 nightlies, so a pure JavaScript client could not use HTTP/3.

### Risks and Mitigations

| Risk | Mitigation |
|------|------------|
| The Go and Rust implementations drift apart | Both must pass the same conformance suite before every release, and a contract change lands with the scenarios that test it |
| The Rust core's QUIC or CONNECT-IP stack behaves differently from connect-go's on real networks | Run both cores against the staging provider in CI, and soak the Rust core behind connect-go before the first Rust-based release |
| A bug in packet or capsule parsing is exploitable, since the client parses data from the network | Rust for the new core, fuzzing of the capsule and packet parsers in both cores, and a security review before beta |
| Credentials leak through logs or crash reports | The contract forbids logging credentials, grants or authorization headers at any level, and the conformance suite checks the logs it captures |
| The team takes on a second language and toolchain | Keep the core small, generate bindings rather than writing them, and start with one binding to learn the cost before committing to all seven |
| Mobile platforms reject the SDK (memory limits, background rules, store review) | Measure memory inside the iOS extension's limit early, and ship a sample app per platform that passes store review |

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

connect-go keeps serving Go users directly. Go developers avoid cgo, and
connect-go shares its language and tooling with the Galactic data plane it
connects to.

The other seven SDKs share one Rust core. A core in Rust has no runtime or
garbage collector to bring into the host process, links into C and Rust
programs as a native library, and generates bindings for Swift, Kotlin,
Python and Node.js from one interface definition.

### The contract

The [SDK contract](contract.md) is the normative definition every SDK meets.
It covers:

- the object model, error kinds, and the exact state names: `connecting`,
  `up`, `fallback`, `down`, `revoked`, `replaced`;
- the client lifecycle: each attempt, the exponential backoff, refetching a
  refused credential once before giving up, network changes, and how events
  reach a slow reader;
- credential types, credential sources, and the grant format;
- the MASQUE driver on the wire: the request, how refusals map to errors, how
  the assigned network is built, packet rules, and HTTP/2 fallback with the
  move back to HTTP/3;
- device modes, applying the network to the host, and logging rules;
- the conformance scenarios, each mapped to the connect-go tests that already
  prove the reference meets it.

Every rule in the contract is taken from connect-go's behavior today. Where
connect-go itself behaves differently between transports, the contract
records it as an open question rather than choosing silently.

<<[UNRESOLVED contract home ]>>
Where should the contract live once this enhancement merges: here, or in
connect-go next to the reference implementation with this document linking to
it? Keeping it in connect-go lets a behavior change and its contract change
land in one pull request.
<<[/UNRESOLVED]>>

### The Rust core

The core implements the contract's Core, Credentials, MASQUE and Device
parts, and exposes them through a C interface.

- **QUIC and HTTP/3.** Built on an existing Rust QUIC stack with HTTP/3 and
  HTTP Datagram support. The candidates are quinn with the h3 crates, and
  quiche. The choice depends on HTTP Datagram support, mobile build support
  and maintenance.
- **CONNECT-IP.** The capsule and datagram layer is small, about 160 lines in
  connect-go, and is written in the core rather than taken from a library.
- **HTTP/2 fallback.** Extended CONNECT over HTTP/2 with DATAGRAM capsules, as
  connect-go does.
- **Async runtime.** The core runs its own runtime on its own threads, so a
  host application never has to provide one.
- **C interface.** Opaque handles, callbacks with user data, integer error
  codes with messages, and a header generated from the Rust code.

<<[UNRESOLVED QUIC stack ]>>
quinn with h3, or quiche. Decide after a spike that runs the core against the
connect-go test provider on Linux, macOS, iOS and Android.
<<[/UNRESOLVED]>>

### Language bindings

| Language | How | Notes |
|----------|-----|-------|
| Rust | Native crate | The core's own API |
| C | Generated header, static and shared library | Callbacks run on core threads, so the header documents threading |
| Python | Generated bindings | Wheels for Linux, macOS and Windows; an asyncio API |
| Node.js | Native addon | Prebuilt per platform; `EventEmitter` and promises |
| Java and Kotlin | Generated Kotlin bindings, usable from Java | Same artifact serves the JVM and Android |
| iOS and macOS | Generated Swift bindings | Packaged as an XCFramework; async/await and `AsyncStream` |
| Android | Generated Kotlin bindings | AAR; coroutines and `Flow` |

The contract's [language mapping](contract.md#language-mapping) table lists
the conventions each binding follows for running, cancelling, events and
errors.

<<[UNRESOLVED Node.js before the Rust core ]>>
Node.js users could be served before the Rust core exists by a small Go
program built from connect-go that a Node.js package starts and drives over
standard input and output. Packets and the TUN device stay in Go. Is an early
Node.js SDK worth a stopgap that the native addon later replaces behind the
same JavaScript API?
<<[/UNRESOLVED]>>

### Device modes

| Mode | Where the packets are | Used by |
|------|------------------------|---------|
| TUN | A TUN interface the SDK creates by name | Linux, macOS and Windows agents |
| File descriptor | A TUN descriptor an OS VPN framework hands over | Android `VpnService`, Linux |
| Packet I/O | Callbacks: the application hands packets in and takes packets out | iOS packet tunnel extensions, embedding |
| Userspace | A network stack inside the SDK, offering TCP and UDP sockets | Server SDKs without privileges |

connect-go supports TUN and file descriptor devices today. Packet I/O and
userspace modes are new work in both cores. The userspace mode needs a
network stack, such as the gVisor stack that wireguard-go uses in Go and
smoltcp in Rust.

<<[UNRESOLVED userspace socket API ]>>
The shape of the userspace socket API in each language: native socket types
where the language allows them (Go `net.Conn`, Java `SocketFactory`, Python
socket-like objects), or one SDK-specific stream type everywhere.
<<[/UNRESOLVED]>>

### Conformance suite

The suite is a test provider plus a list of scenarios. The provider exists
today inside connect-go's tests: it speaks real CONNECT-IP over HTTP/3 and
HTTP/2 on localhost, and can refuse HTTP/3, rotate its token and end
sessions. This enhancement turns it into a standalone binary with a control
interface, so a test in any language can start it, change its behavior
between steps, and read what it admitted.

Each SDK runs the scenarios in its own CI. The contract lists 56 of them,
grouped as Core, Credentials, MASQUE and Devices, and connect-go already
passes all of them through its own tests. A release of any SDK requires a
passing run against the contract version it claims.

### Packaging and releases

- Every SDK carries the contract version it implements, readable at run time.
- The Rust core and its bindings are versioned together. A binding never mixes
  core versions.
- connect-go and the Rust core version independently, but a release of either
  states the contract version it meets.
- Native artifacts are built for Linux (x86-64, arm64), macOS (arm64, x86-64),
  Windows (x86-64), iOS (device and simulator) and Android (arm64, x86-64).

### Delivery phases

1. **Contract and conformance provider.** Agree the contract, settle the open
   questions that block implementation, and ship the standalone test
   provider.
2. **Rust core.** Pass every Core, Credentials and MASQUE scenario, with TUN
   and file descriptor devices, on Linux and macOS.
3. **C and Rust SDKs.** Publish the crate and the C library, and run them
   against the staging provider.
4. **Mobile SDKs.** Add the packet I/O device; publish the Swift package and
   the Android AAR with a sample app each.
5. **Python and Node.js SDKs.** Add the userspace mode to both cores; publish
   wheels and the npm package.
6. **Java SDK.** Publish to Maven Central, with the userspace mode.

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
send its name, version and contract version in a request header such as
`User-Agent`, so the provider can count sessions per SDK?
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

More clients means more provider sessions. The SDKs add no load beyond what
connect-go clients already create: one session per client, with keep-alives
every 10 seconds.

#### Can enabling / using this feature result in resource exhaustion of some node resources (PIDs, sockets, inodes, etc.)?

On the provider, a reconnect storm after an outage. The contract's
exponential backoff, up to 30 seconds, applies to every SDK and spreads
reconnects out.

<<[UNRESOLVED backoff jitter ]>>
The contract's backoff has no jitter, so clients that lose the provider at
the same moment retry in step. Add jitter to the contract before many
clients exist?
<<[/UNRESOLVED]>>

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

- 2026-12-02: SDK contract drafted from connect-go's behavior, and this
  enhancement opened as `provisional`.

## Drawbacks

- **Two implementations.** Every change to the client's behavior lands twice,
  in Go and in Rust, for as long as both exist. The conformance suite catches
  drift but does not remove the work.
- **A second language.** The team's services are written in Go. Rust adds a
  toolchain, CI and review load.
- **Native packaging.** Prebuilt binaries for every platform and language
  registry are a standing cost in CI time and release work.

## Alternatives

- **One Go core everywhere.** Build connect-go as a C library for C, Python,
  Java and Node.js, and with gomobile for iOS and Android. It is the cheapest
  start and is proven on mobile by WireGuard's apps. It was not chosen
  because each language needs hand-written glue around a runtime made for
  standalone programs: Go's runtime threads and signal handlers enter the
  host process, an application that calls `fork()` after loading it is
  unsafe, the iOS extension's memory limit is tighter, and Rust and C
  developers get a second-class library. It remains the fallback if the team
  cannot take on Rust.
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

## Infrastructure Needed (Optional)

- A repository for the Rust core and its bindings.
- Publishing accounts for crates.io, PyPI, npm and Maven Central, and a Swift
  package location.
- CI runners for macOS (iOS builds and tests) and Windows, alongside Linux.
- Code signing for macOS and Windows binaries.
- A staging MASQUE provider that SDK CI can reach, alongside the local
  conformance provider.

[connect-go]: https://github.com/datum-cloud/connect-go
[rfc9484]: https://datatracker.ietf.org/doc/rfc9484/
[issue-883]: https://github.com/datum-cloud/enhancements/issues/883
