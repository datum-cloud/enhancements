# Datum Connect SDK contract

**Status:** draft, contract version 0.1. It changes with connect-go until
connect-go tags v1. It is part of the [Datum Connect SDKs](README.md)
enhancement.

This document defines what every Datum Connect SDK does, whatever its
language: the objects it exposes, the client's state machine, how it handles
credentials, and the MASQUE CONNECT-IP behavior on the wire. The Go library
[connect-go][connect-go] is the reference implementation. SDKs in other languages,
whether bindings to a shared core or native implementations, conform to this
contract and prove it with the scenarios in [Conformance](#conformance).

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in
[RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119).

## Contents

- [Scope](#scope)
- [Object model](#object-model)
- [Client lifecycle](#client-lifecycle)
- [Credentials](#credentials)
- [MASQUE driver](#masque-driver)
- [Devices](#devices)
- [Applying the network](#applying-the-network)
- [Logging](#logging)
- [Language mapping](#language-mapping)
- [Conformance](#conformance)
- [Open questions](#open-questions)

## Scope

An SDK connects one application or device to one Datum Galactic VPC (gVPC)
from outside Datum's platform. It keeps a tunnel up, reports the network the
provider assigns, and moves IP packets between the tunnel and a device.

The contract has three parts, each of which an SDK claims separately:

| Part | What it covers | Required |
|------|----------------|----------|
| Core | The client, its states and events, reconnects, credentials | Every SDK |
| MASQUE | The CONNECT-IP driver over HTTP/3 and HTTP/2 | Every SDK, until another protocol exists |
| Device modes | TUN, file descriptor and packet I/O devices | Each SDK lists the modes it supports |

Network configuration of the host ([Applying the network](#applying-the-network))
is optional and platform-specific.

Out of scope for this version: WireGuard and IPsec drivers, a connection
profile fetched from Datum's API, a userspace network stack, IPv4, and DNS.
See [Open questions](#open-questions).

## Object model

Names below are the contract's. An SDK uses its language's conventions for
case and form (`network_changed`, `networkChanged`, `NetworkChanged`), but
keeps the meaning.

| Object | What it is |
|--------|------------|
| **Client** | Keeps one tunnel up through one driver. Owns the state machine, reconnects and credential refetches. |
| **Driver** | Runs one protocol's tunnel once: connects, reports the network, forwards packets until the tunnel ends. The MASQUE driver is the only one today. An SDK MAY keep drivers internal. |
| **Credential** | What a driver authenticates with. One of: bearer token, key pair, certificate. |
| **Credential source** | Supplies a credential for every connection attempt. |
| **Device** | The host side of the tunnel: where packets come from and go to. |
| **Network** | What the provider assigned: prefix, address, routes, MTU. |
| **Path** | How the tunnel reached the provider: transport and whether it is a fallback. |
| **Event** | One state change, with the network, path or error that goes with it. |
| **Stats** | Counters of what the client forwarded. |

### Network

| Field | Type | Meaning |
|-------|------|---------|
| `prefix` | IPv6 prefix | The connector's delegated prefix, such as a /96, with host bits cleared |
| `address` | IPv6 address | The address the client sends from |
| `routes` | list of IPv6 prefixes | The destinations the client may reach through the tunnel, sorted by address then length, none contained in another |
| `mtu` | integer | The inner packet size to configure on the device |

### Path

| Field | Type | Meaning |
|-------|------|---------|
| `transport` | string | `"h3"` or `"h2"` for MASQUE |
| `fallback` | boolean | True when the preferred path failed, or was skipped, and this one was used instead |

### Stats

| Field | Meaning |
|-------|---------|
| `packetsOut`, `bytesOut` | Packets and bytes sent into the tunnel |
| `packetsIn`, `bytesIn` | Packets and bytes delivered to the device |
| `reconnects` | Tunnels that came up and later went down |
| `dropped` | Device packets the driver did not send, such as those from outside the assigned prefix |
| `path` | The path of the current or last tunnel |

Counters MUST be at least 64 bits and MUST NOT reset while the client exists.

### Errors

An SDK MUST let the caller tell these kinds apart, as error types, codes or
an enum, whatever is idiomatic:

| Kind | Meaning | Client behavior |
|------|---------|-----------------|
| `CredentialRefused` | The provider refused the credential (HTTP 401 or 403) | Refetch once, then `Revoked` if refused again |
| `Revoked` | The credential stays refused | Terminal: `run` returns it |
| `Replaced` | Another session took over this client's identity | Terminal: `run` returns it |
| `NetworkChanged` | The client ended a tunnel because the host network changed | Carried by a `down` event; `run` does not return it |
| `NoAssignment` | The provider admitted the request but assigned no address in time | Retried with backoff |
| `ProviderStatus(transport, code)` | The provider refused the request with an HTTP status | See [Refusals](#refusals) |
| `InvalidConfig` | The configuration is incomplete or malformed | Reported when the client or driver is created, never retried |

Every other failure is transient: the client retries it with backoff.

## Client lifecycle

### Creating a client

Creating a client takes a driver, a credential source, an optional backoff
and an optional logger. It MUST fail with `InvalidConfig` when the driver or
the credential source is missing. A backoff value of zero or less takes the
default.

### States

| State | Meaning | Terminal |
|-------|---------|----------|
| `connecting` | An attempt is starting | No |
| `up` | Forwarding on the preferred path | No |
| `fallback` | Forwarding on a fallback path, such as MASQUE over HTTP/2 | No |
| `down` | Not forwarding; waiting to reconnect, or idle | No |
| `revoked` | The credential stays refused | Yes |
| `replaced` | Another session took over | Yes |

The state strings above are part of the contract: an SDK that exposes states
as strings MUST use them, and one that uses an enum MUST map to them one to
one.

A client starts in `down`. It returns to `down`, without an event, when `run`
ends because the caller cancelled it. A terminal state stays after `run`
returns.

### Running

`run(device)` keeps the tunnel up until one of:

- the caller cancels it (a context, a cancellation token, `close()`): `run`
  completes without an error, including when cancelled during a credential
  fetch or a backoff wait;
- the credential is revoked: `run` fails with `Revoked`;
- the session is replaced: `run` fails with `Replaced`.

`run` MUST NOT end for any other failure. Each attempt goes:

1. Emit `connecting`.
2. Take the pending refetched credential if there is one; otherwise ask the
   credential source. A source error, or a source that returns no credential
   and no error, is a transient failure.
3. Run the driver once with the device and the credential.
4. When the driver reports the tunnel up, emit `up` or `fallback` with the
   network and path. A driver MAY report up more than once in one attempt,
   such as when it moves from a fallback path back to the preferred one;
   each report emits an event.
5. When the driver ends, decide what follows, as below.

| Driver outcome | Client action |
|----------------|---------------|
| `Revoked` | Emit `revoked` with the error; `run` fails with it |
| `Replaced` | Emit `replaced` with the error; `run` fails with it |
| Ended by `networkChanged()` | Emit `down` with an error of kind `NetworkChanged`, reset the backoff, reconnect at once |
| `CredentialRefused` before the tunnel came up, first time | Fetch the credential again. If the source fails, treat that as a transient failure. If it returns the same credential, emit `revoked` and fail. Otherwise keep it as the pending credential and start the next attempt at once, without a backoff wait |
| `CredentialRefused` before the tunnel came up, with a refetched credential | Emit `revoked`; `run` fails with `Revoked` |
| Anything else, including `CredentialRefused` after the tunnel came up | Emit `down` with the error, wait out the backoff, reconnect. A driver that returns no error counts as "tunnel ended" |

### Backoff

- The default backoff waits 1 second after the first failure, doubling after
  each failure up to 30 seconds.
- The wait resets to the initial value when the tunnel that just ended stayed
  up for more than 60 seconds, counted from the first `up` or `fallback` of
  that attempt. A shorter session does not reset it.
- `networkChanged()` during a backoff wait ends the wait at once and resets
  the backoff.

### Events

An SDK MUST deliver events in order and MUST NOT block the client on a slow
reader. It buffers at least 16 events; when the buffer is full, it drops the
**oldest** buffered event, so the newest one is always delivered. A reader
may miss intermediate states but never the latest.

| Event state | Payload |
|-------------|---------|
| `connecting` | none |
| `up`, `fallback` | network and path |
| `down`, `revoked`, `replaced` | error |

The state returned by `state()` MUST be the state of the most recently
emitted event, and changes together with it.

### Snapshots

- `state()` returns the current state. It is safe to call from any thread at
  any time.
- `network()` returns the network of the current tunnel while the state is
  `up` or `fallback`, and nothing otherwise. A caller that missed an event can
  apply the network from it. It MUST return a copy the caller may change.
- `stats()` returns the counters. It is safe to call from any thread at any
  time.

### Network changes

`networkChanged()` tells the client that the host's network changed, such as
Wi-Fi to cellular:

- If a tunnel is running or being set up, the client ends it, emits `down`
  with an error of kind `NetworkChanged`, and reconnects at once.
- If the client is waiting out a backoff, it stops waiting and reconnects at
  once.
- Either way the backoff starts over from its initial value, and `run` does
  not end.
- It never blocks, is safe from any thread, and does nothing while `run` is
  not running a driver or waiting. Calls made before `run` starts, or while
  the client fetches a credential, have no effect on the attempt that
  follows. Calls that arrive before the client handles the first are merged
  into one.

## Credentials

### Types

| Type | Used by | Equality |
|------|---------|----------|
| Bearer token | MASQUE | Same string |
| Key pair (Curve25519, private and public, 32 bytes each) | WireGuard, later | Same bytes. The private key is generated on the device and never leaves it |
| Certificate (X.509 chain and private key) | IPsec, later | Same DER certificate chain |

The set is closed. Equality is what lets the client tell a rotated
credential from the one that was just refused.

### Sources

A credential source is asked for a credential on every attempt, so it can
pick up a rotated one. Every SDK MUST offer:

| Source | Behavior |
|--------|----------|
| Static | Always returns the same credential |
| File | Reads the file on every call, trimming surrounding whitespace. An empty file is an error |
| Environment | Reads the variable on every call. An unset or empty variable is an error |
| Callback | Calls application code, which MAY be asynchronous |

The MASQUE part adds the grant file and grant environment sources, which read
[grant JSON](#grant-json).

### Grant JSON

The grant authority issues a grant as JSON. A client reads two fields and
ignores the rest:

```json
{
  "credential": "<bearer token>",
  "vpc": "example-namespace/example-vpc"
}
```

Text that does not start with `{`, after trimming whitespace, is a bare
credential. An empty `credential` is an error. The `vpc` field lets an
application fill in the driver's VPC from the grant.

An SDK MUST NOT log a credential, a grant, or an `Authorization` header.

## MASQUE driver

The MASQUE driver speaks CONNECT-IP
([RFC 9484](https://datatracker.ietf.org/doc/rfc9484/)) to the provider over
HTTP/3 ([RFC 9220](https://datatracker.ietf.org/doc/rfc9220/) Extended
CONNECT, with HTTP Datagrams from
[RFC 9297](https://datatracker.ietf.org/doc/rfc9297/)) and over HTTP/2
([RFC 8441](https://datatracker.ietf.org/doc/rfc8441/) Extended CONNECT, with
DATAGRAM capsules). It needs a bearer token credential and fails with an
error on any other.

### Configuration

| Field | Default | Rule |
|-------|---------|------|
| `authority` | required | The `:authority` the provider expects, sent byte for byte. A port is sent only when the authority carries one |
| `vpc` | required | The Galactic-VPC selector, `namespace/name`. Missing or without `/` is `InvalidConfig` |
| `endpoint` | `authority`, on port 443 when it has none | The `host:port` to dial |
| `serverName` | the host part of `authority`, without brackets | The TLS server name to verify |
| `rootCAs` | the system roots | Certificates that verify the provider |
| `insecureSkipVerify` | false | Turns off certificate verification. For testing only; an SDK SHOULD make it hard to enable by accident |
| `transport` | `auto` | `auto` tries HTTP/3 and falls back to HTTP/2; `h3` and `h2` use only that transport. Any other value is `InvalidConfig` |
| `dialTimeout` | 15 s | Bounds one connection attempt, including the wait for the provider's settings and response |
| `h3Retry` | 30 s | How long a tunnel on the HTTP/2 fallback waits before it tries to move back to HTTP/3. Negative turns moving back off. Applies only with `auto` |

TLS MUST be version 1.3 or later, with ALPN `h3` for HTTP/3 and `h2` for
HTTP/2. An HTTP/2 connection that negotiates any other ALPN fails.

### The request

Both transports send one Extended CONNECT request on one stream:

| Field | Value |
|-------|-------|
| `:method` | `CONNECT` |
| `:protocol` | `connect-ip` |
| `:scheme` | `https` |
| `:authority` | `authority` |
| `:path` | `/.well-known/masque/ip/*/*/` |
| `capsule-protocol` | `?1` |
| `authorization` | `Bearer <token>` |
| `galactic-vpc` | `vpc` |

Before it sends the request, the client waits for the provider's settings
and fails the attempt unless the provider enables Extended CONNECT
(`SETTINGS_ENABLE_CONNECT_PROTOCOL`) and, over HTTP/3, HTTP Datagrams
(`SETTINGS_H3_DATAGRAM`).

Transport parameters:

| | HTTP/3 (QUIC) | HTTP/2 (TLS over TCP) |
|---|---|---|
| Keep-alive | every 10 s | a PING every 10 s |
| Idle timeout | 30 s | 30 s without any frame from the provider, PING ACKs included |
| Datagrams | QUIC DATAGRAM frames enabled | DATAGRAM capsules on the request stream |
| Initial packet size | 1350 bytes | n/a |
| Receive window | library default | 1 MiB for the stream and the connection |

### Refusals

A response status of 300 or more is a `ProviderStatus` error for that
transport:

| Status | Meaning | Driver action |
|--------|---------|---------------|
| 401 | The credential expired | End the attempt with `CredentialRefused` |
| 403 | The credential was rotated, disabled or retired, or the VPC doesn't match | End the attempt with `CredentialRefused` |
| 400, 404, 421 | A configuration problem | End the attempt; do not try the other transport |
| 503 over HTTP/3 | The provider refuses HTTP/3, such as when the path can't carry its MTU probe | Fall back to HTTP/2 (with `auto`) |
| Anything else, or a transport failure | | Fall back to HTTP/2 (with `auto`), otherwise end the attempt |

### The assigned network

After a 2xx response:

1. Wait up to 10 seconds for an `ADDRESS_ASSIGN` capsule. Use the first IPv6
   prefix it carries; ignore IPv4 ones. No IPv6 prefix in time is
   `NoAssignment`.
2. Then wait up to 2 seconds more for a `ROUTE_ADVERTISEMENT` capsule. Missing
   routes are not an error: the network has none.
3. Convert each IPv6 route range, inclusive start to end, to the smallest set
   of prefixes that covers it exactly. Skip IPv4 ranges and ranges whose
   start is after their end. Drop the IP protocol: a route table cannot
   express it, and the provider enforces it. Sort by address then length,
   and drop prefixes contained in an earlier one.
4. Build the network: `prefix` is the assigned prefix with its host bits
   cleared; `address` is the first address after the prefix's own (the
   prefix itself when it is a /128); `mtu` is 1280.

For example, an assignment of `2001:db8:1::/96` gives the address
`2001:db8:1::1`, and a route range from `2001:db8:ff::` to
`2001:db8:ff:ffff:ffff:ffff:ffff:ffff` gives the route `2001:db8:ff::/48`.

A later `ADDRESS_ASSIGN` or `ROUTE_ADVERTISEMENT` on the same session does
not change the network already reported, in this version.

### Packets

- **Context ID.** Packets travel on HTTP Datagram context ID 0. Over HTTP/3
  the datagram payload is the quarter stream ID, the context ID, then the
  packet; over HTTP/2 it is a DATAGRAM capsule (type `0x00`) whose value is
  the context ID then the packet. Datagrams on any other context ID, such as
  the provider's MTU probes, MUST be dropped silently.
- **Source filter.** The client MUST send only IPv6 packets whose source
  address is inside the assigned prefix. It drops the rest, such as the
  kernel's own router solicitations and MLD reports, and counts them as
  `dropped`.
- **Hop limit.** As RFC 9484 section 4.3 requires, the client decrements the
  hop limit of every IPv6 packet it sends, in its own copy, and drops a packet
  whose hop limit would reach zero. A dropped packet is not an error: the
  session stays up.
- **Destination filter.** Over HTTP/3 the reference also drops, silently,
  packets whose destination is outside the advertised routes; over HTTP/2 it
  sends them and lets the provider decide. See
  [Open questions](#open-questions).
- **Too big.** Over HTTP/2 the provider accepts inner packets of up to 1500
  bytes. An IPv6 packet over that limit is not sent; the client answers it
  with an ICMPv6 Packet Too Big (RFC 4443 section 3.2) delivered back to the
  device, reporting an MTU of 1280 and quoting as much of the packet as fits
  in 1280 bytes. Over HTTP/3 the QUIC datagram size sets the limit, and the
  client answers the same way.
- **Unknown capsules.** Capsules of unknown types MUST be ignored. A capsule
  value over 65,551 bytes MAY be skipped without reading it into memory.
- **Malformed capsules.** A malformed `ADDRESS_ASSIGN` or
  `ROUTE_ADVERTISEMENT`, or a stream that ends inside a capsule, ends the
  session.

### Fallback and moving back to HTTP/3

With `transport` set to `auto`:

1. Each attempt tries HTTP/3 first, then HTTP/2. If HTTP/3 fails, HTTP/3 is
   not tried again at connect time until the current HTTP/3 wait has passed;
   attempts inside that window go straight to HTTP/2 and count as a fallback.
2. A tunnel that came up on HTTP/2 as a fallback, with `h3Retry` positive,
   tries HTTP/3 again after the remaining HTTP/3 wait, or `h3Retry` when none
   remains. The attempt opens a new HTTP/3 session alongside the HTTP/2 one.
3. If the provider admits it, the client moves packet forwarding onto the
   HTTP/3 session without a reconnect, closes the HTTP/2 session, and reports
   the tunnel up again on `{transport: "h3", fallback: false}`. The address
   stays the same.
4. If the attempt fails with 401 or 403, the attempt ends with
   `CredentialRefused`, and the client reconnects with a fresh credential.
5. If it fails otherwise, the client stays on HTTP/2 and doubles the wait, up
   to 15 minutes, before the next try.
6. The provider allows one session per connector, so it ends the HTTP/2
   session as it admits the HTTP/3 one. If the HTTP/2 session ends while a
   move is in progress, the client waits up to 5 seconds for the move's
   outcome. If the HTTP/3 session doesn't follow in that time, or fails, the
   attempt ends and the client reconnects.
7. Any HTTP/3 session that comes up resets the HTTP/3 wait to `h3Retry`.

The HTTP/3 wait is kept by the driver across reconnects, not per attempt.

## Devices

A device reads and writes whole IPv6 packets, with no link-layer header. An
SDK supports one or more of these modes and documents which:

| Mode | Where the packets are | Typical platform |
|------|------------------------|------------------|
| TUN | A TUN interface the SDK creates by name | Linux, macOS (utun), Windows (Wintun) |
| File descriptor | A TUN descriptor an OS VPN framework hands over | Android `VpnService`, Linux |
| Packet I/O | Callbacks: the application hands packets in and takes packets out | iOS `NEPacketTunnelProvider`, embedding |

Rules for every mode:

- The device belongs to the caller. The client and driver MUST NOT close it.
- Stopping the driver stops its reads. A read blocked on the device MAY
  continue until the device is closed.
- Packets read from the device during a reconnect SHOULD reach the next
  tunnel rather than be dropped.
- Creating a TUN interface needs privileges (on Linux, `CAP_NET_ADMIN`). An
  SDK MUST report the missing privilege as an error, not exit.

## Applying the network

An SDK MAY offer to apply a network to an interface. When it does:

- It enables IPv6 on the interface, sets the MTU, adds `address` as a /128
  without duplicate address detection (nothing else is on the link), brings
  the interface up, and adds a route for each entry in `routes` through the
  interface. It rejects a network whose address or routes are not IPv6.
- It removes addresses and routes that an earlier network applied to the
  same interface and that the new network doesn't have.
- On a platform it doesn't support, it fails with an "unsupported" error
  rather than doing part of the work.

Applying the network is the caller's choice. The client never changes the
host by itself.

## Logging

An SDK SHOULD log through its language's usual logging interface and let the
caller supply a logger. Logs are structured key and value pairs where the
language allows. An SDK MUST NOT log credentials, grants or authorization
headers, at any level.

## Language mapping

These conventions are a guide, not part of conformance. Each SDK documents
its choices.

| Language | Run and cancel | Events | Errors |
|----------|----------------|--------|--------|
| Go | `Run(ctx, dev)`; cancel the context | Channel | Wrapped sentinels, `errors.Is` |
| Rust | `async fn run(&self, dev)`; drop the future or a cancellation token | `Stream` | `enum` error kind |
| C | `connect_client_run(client, dev)` on a caller thread; `connect_client_stop(client)` | Callback with user data | Integer codes and a message |
| Python | `async def run(dev)`; cancel the task | Async iterator, plus a callback | Exception subclasses |
| Node.js and TypeScript | `run(dev)` returns a promise; `AbortSignal` | `EventEmitter` and async iterator | `Error` subclasses with `code` |
| Java and Kotlin | `run(dev)` blocking, or a coroutine; `close()` | Listener, or `Flow` | Exception subclasses |
| Swift | `func run(device:) async throws`; cancel the task | `AsyncStream` | `enum` conforming to `Error` |

## Conformance

An SDK conforms when it passes every scenario of each part it claims. The
scenarios run against a test provider that can:

- accept a configured token and VPC, and refuse others with 401 or 403;
- assign a configured prefix and advertise configured routes;
- echo ICMPv6 echo requests, or answer with a custom handler;
- leave HTTP/3 unanswered, or refuse it with a given status;
- rotate its token, so open sessions stay and new ones need the new token;
- end the open session, as it does when a grant expires;
- end the old session when a new one for the same connector is admitted;
- report which transports it admitted, in order.

connect-go passes these scenarios with the in-process provider in its
[`masque/masquetest`][masquetest] package; the Go reference column names
the connect-go tests that prove each one. A standalone build of that provider, with a control
interface any language's tests can drive, is the next step for this
contract; until it exists, a non-Go SDK runs these scenarios against its own
test provider with the same behavior.

### Core

| ID | Scenario | Go reference |
|----|----------|--------------|
| CORE-01 | Creating a client without a driver or credential source fails | `TestNewRequiresDriverAndCredential` |
| CORE-02 | States and network follow each transition; `network()` is empty outside `up` and `fallback` | `TestStateAndNetworkFollowTransitions` |
| CORE-03 | A transient failure reconnects with backoff | `TestTransientFailureReconnects` |
| CORE-04 | The backoff keeps doubling after short sessions | `TestBackoffKeepsGrowingAfterShortSession` |
| CORE-05 | The backoff resets after a session that stayed up past the stable window | `TestBackoffResetsAfterStableSession` |
| CORE-06 | The stable window counts from the first `up` of an attempt | `TestStableWindowStartsAtFirstUp` |
| CORE-07 | A refused credential is refetched once and the fresh one used at once | `TestRefusedCredentialIsRefetchedOnce` |
| CORE-08 | A rotated credential is picked up after a refusal | `TestRotatedCredentialIsRefetched` |
| CORE-09 | The same credential returned after a refusal revokes | `TestSameCredentialAfterRefusalRevokes` |
| CORE-10 | A fresh credential refused too revokes | `TestFreshCredentialRefusedTooRevokes` |
| CORE-11 | A revoked credential stops `run` with `Revoked` | `TestRevokedCredentialStops` |
| CORE-12 | A replaced session stops `run` with `Replaced` | `TestReplacedStops` |
| CORE-13 | A terminal state stays after `run` returns | `TestTerminalStateSticksAfterRun` |
| CORE-14 | A credential source error is retried with backoff | `TestCredentialSourceErrorRetries` |
| CORE-15 | A source returning no credential and no error is a source error, also on refetch | `TestNilCredentialIsASourceError`, `TestNilCredentialOnRefetchIsASourceError` |
| CORE-16 | Cancelling during a backoff wait returns promptly without an error | `TestCancelDuringBackoffReturnsPromptly` |
| CORE-17 | Cancelling during a credential fetch returns without an error | `TestCancelDuringCredentialFetchReturnsNil` |
| CORE-18 | Cancelling after `up` returns without an error | `TestUpThenCancelReturnsNil` |
| CORE-19 | `networkChanged()` ends a running tunnel and reconnects at once | `TestNetworkChangedReconnectsAtOnce` |
| CORE-20 | `networkChanged()` cuts a backoff wait short | `TestNetworkChangedSkipsBackoffWait` |
| CORE-21 | `networkChanged()` while idle does nothing | `TestNetworkChangedWhileIdleIsHarmless` |
| CORE-22 | Concurrent `networkChanged()` calls merge into one | `TestNetworkChangedConcurrentCalls` |
| CORE-23 | A full event buffer drops the oldest event, never the newest | `TestEmitKeepsNewestWhenFull` |
| CORE-24 | A slow reader still receives the `up` after many failures | `TestSlowReaderStillGetsUpAfterManyFailures` |
| CORE-25 | Counters count traffic and reconnects | `TestReporterCountsTraffic` |
| CORE-26 | An `up` reported after the driver's run ended is ignored | `TestReporterAfterRunReturns` |
| CORE-27 | A fallback path emits `fallback`, not `up` | `TestFallbackPathReportsFallback` |

### Credentials

| ID | Scenario | Go reference |
|----|----------|--------------|
| CRED-01 | Credential equality per type | `TestCredentialEquality` |
| CRED-02 | A file source trims whitespace and picks up a rotated file | `TestFileTrimsAndPicksUpRotation` |
| CRED-03 | An empty file or variable is an error | `TestEmptyIsAnError` |
| CRED-04 | Environment and callback sources | `TestEnv`, `TestFunc` |
| CRED-05 | Grant JSON and a bare credential both parse; an empty grant credential is an error | `TestGrantFileReadsBareAndGrantJSON`, `TestEmptyGrantCredentialIsAnError` |
| CRED-06 | The grant's `vpc` is available to the application | `TestGrantVPC` |

### MASQUE

| ID | Scenario | Go reference |
|----|----------|--------------|
| MASQUE-01 | Configuration defaults, and missing `authority` or `vpc` fail | `TestConfigDefaults`, `TestConfigRequiresAuthorityAndVPC` |
| MASQUE-02 | The driver needs a bearer token | `TestDriverNeedsBearerToken` |
| MASQUE-03 | Over HTTP/3, the client is assigned its network and forwards packets both ways | `TestDialAssignsNetworkAndForwards`, `TestClientOverHTTP3` |
| MASQUE-04 | Refusals map to errors as in [Refusals](#refusals) | `TestDialRefusals` |
| MASQUE-05 | HTTP/3 unanswered or refused with 503 falls back to HTTP/2 and reports `fallback` | `TestFallbackToHTTP2` |
| MASQUE-06 | A reconnect inside the HTTP/3 wait skips HTTP/3 | `TestReconnectSkipsHTTP3WhileItBacksOff` |
| MASQUE-07 | A fallback tunnel moves back to HTTP/3 without a reconnect and keeps its address | `TestMovesBackToHTTP3WithoutReconnect`, `TestProviderSeesMoveBackToHTTP3` |
| MASQUE-08 | A failed move back keeps HTTP/2 and backs off | `TestFailedMoveKeepsHTTP2AndBacksOff` |
| MASQUE-09 | No move back with `transport` forced or `h3Retry` negative | `TestNoMoveBackWhenForcedOrDisabled` |
| MASQUE-10 | A move back refused with 401 or 403 ends the attempt with `CredentialRefused` | `TestMoveBackRefusedCredentialEndsRun` |
| MASQUE-11 | The provider ending HTTP/2 during a successful move loses no session | `TestProviderEndsHTTP2DuringSuccessfulMove` |
| MASQUE-12 | The provider ending HTTP/2 and the move failing ends the attempt | `TestProviderEndsHTTP2AndMoveFails`, `TestHTTP2EndsDuringMoveBackDial` |
| MASQUE-13 | The provider ending the session leads to a reconnect | `TestReconnectsAfterProviderEndsSession` |
| MASQUE-14 | The dial timeout bounds the request, not the session | `TestH3DialTimeoutBoundsRequest`, `TestH3SessionOutlivesDialTimeout`, `TestH2StreamOutlivesHandshakeContext` |
| MASQUE-15 | HTTP/2 keep-alive PINGs hold the stream open, and a silent provider fails it | `TestH2PingsKeepStreamAlive`, `TestH2SilentPeerFailsStream` |
| MASQUE-16 | The hop limit is decremented, and a packet that would reach zero is dropped | `TestH2WritePacketDecrementsHopLimit` |
| MASQUE-17 | An oversized packet is answered with ICMPv6 Packet Too Big | `TestH2WritePacketTooBig` |
| MASQUE-18 | Packets from outside the prefix are dropped and counted | `TestSourcedFrom` |
| MASQUE-19 | Capsules round-trip, and truncated or short ones are rejected | `TestCapsuleRoundTrip`, `TestCapsuleTruncated`, `TestParseAddressAssignRejectsShort` |
| MASQUE-20 | Route ranges convert to prefixes; the address is the first after the prefix | `TestRangesToPrefixes`, `TestNetworkFrom` |

### Devices

| ID | Scenario | Go reference |
|----|----------|--------------|
| DEV-01 | Packets read during a reconnect reach the next tunnel | `TestPacketsReadBetweenRunsReachNextRun`, `TestUnsentPacketGoesToNextRun` |
| DEV-02 | A device failure ends the attempt | `TestDeviceFailureEndsRun` |
| DEV-03 | Stopping the driver stops its device reads without closing the device | `TestCloseStopsPumpOnceDeviceCloses`, `TestCloseStopsPumpBlockedOnFullQueue` |

## Open questions

These need a decision before the contract reaches version 1:

1. **Replaced sessions.** The provider can't yet say why it closed a
   session, so no driver reports `Replaced` today; a replaced session looks
   like a dropped one and reconnects. The contract needs the provider's
   signal (a capsule, a status or an error code) before SDKs can implement it.
2. **Connection profile.** Every SDK will want one call that takes a token,
   fetches the endpoint, authority, VPC and credential from Datum's API, and
   connects. The API doesn't exist yet.
3. **Userspace mode.** Server-side SDKs (Python, Java, Node.js) usually can't
   create a TUN interface. A userspace network stack that offers dial and
   listen through the tunnel needs its own section: which socket API, and
   which stack (the gVisor stack wireguard-go uses, or smoltcp in Rust).
4. **Packet I/O shape.** The packet I/O device needs a defined batch size,
   buffer ownership and back-pressure rule, so the iOS and embedding SDKs
   agree.
5. **Address and route updates.** RFC 9484 allows `ADDRESS_ASSIGN` and
   `ROUTE_ADVERTISEMENT` again during a session. The contract freezes the
   network at the first report; whether to emit a new `up` with the updated
   network is open.
6. **Event buffer size.** Whether 16 stays the minimum, or SDKs choose their
   own, is open.
7. **Contract versioning.** How an SDK reports the contract version it
   implements, and how the conformance provider rejects an SDK it doesn't
   support.
8. **Destination filter.** The reference behaves differently per transport:
   over HTTP/3 its CONNECT-IP library drops packets to destinations outside
   the advertised routes and still counts them in `packetsOut`; over HTTP/2
   it sends them. The contract should pick one rule, most likely "drop and
   count as `dropped`" on both, and the reference should follow it.
9. **DNS.** RFC 9484 extensions define `DNS_ASSIGN` and `PREF64` capsules,
   which the HTTP/3 library already parses. Whether the network gains DNS
   servers, and when the provider sends them, is open.

[connect-go]: https://github.com/datum-cloud/connect-go
[masquetest]: https://github.com/datum-cloud/connect-go/tree/main/masque/masquetest
