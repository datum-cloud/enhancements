# Datum Connect SDK contract

**Status:** draft, contract version 0.1.

This document defines what every Datum Connect SDK does, whatever its
language: the objects it exposes, the client's states and how it moves between
them, how it handles credentials, and how it behaves on the wire. It describes
behavior, not how an SDK achieves it. Every SDK conforms to this contract and
proves it with the scenarios in [Conformance](#conformance).

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in
[RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119).

## Contents

- [Scope](#scope)
- [Object model](#object-model)
- [Client lifecycle](#client-lifecycle)
- [Credentials](#credentials)
- [MASQUE](#masque)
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
| MASQUE | The CONNECT-IP tunnel over HTTP/3 and HTTP/2 | Every SDK |
| Device modes | Where packets come from and go to | Each SDK lists the modes it supports |

Configuring the host's network ([Applying the network](#applying-the-network))
is optional and platform-specific.

Out of scope for this version: tunnel protocols other than MASQUE, a
connection profile fetched from Datum's API, a userspace network stack, IPv4,
and DNS. See [Open questions](#open-questions).

## Object model

Names below are the contract's. An SDK uses its language's conventions for
case and form (`network_changed`, `networkChanged`, `NetworkChanged`), but
keeps the meaning.

| Object | What it is |
|--------|------------|
| **Client** | Keeps one tunnel up. Owns the states, reconnects and credential refetches. |
| **Credential** | What the client authenticates with: a bearer token. |
| **Credential source** | Supplies a credential for every connection attempt. |
| **Device** | The host side of the tunnel: where packets come from and go to. |
| **Network** | What the provider assigned: prefix, address, routes, MTU. |
| **Path** | How the tunnel reached the provider: transport and whether it is a fallback. |
| **Event** | One state change, with the network, path or error that goes with it. |
| **Stats** | Counters of what the client forwarded. |

### Network

| Field | Meaning |
|-------|---------|
| `prefix` | The connector's delegated IPv6 prefix, such as a /96 |
| `address` | The IPv6 address the client sends from |
| `routes` | The IPv6 destinations the client may reach through the tunnel |
| `mtu` | The inner packet size to configure on the device |

### Path

| Field | Meaning |
|-------|---------|
| `transport` | `"h3"` or `"h2"` |
| `fallback` | True when the preferred path failed, or was skipped, and this one was used instead |

### Stats

| Field | Meaning |
|-------|---------|
| `packetsOut`, `bytesOut` | Packets and bytes sent into the tunnel |
| `packetsIn`, `bytesIn` | Packets and bytes delivered to the device |
| `reconnects` | Tunnels that came up and later went down |
| `dropped` | Device packets the client did not send, such as those from outside the assigned prefix |
| `path` | The path of the current or last tunnel |

Counters MUST NOT reset while the client exists.

### Errors

An SDK MUST let the caller tell these kinds apart, in whatever form is
idiomatic:

| Kind | Meaning | Client behavior |
|------|---------|-----------------|
| `CredentialRefused` | The provider refused the credential | Refetch once, then `Revoked` if refused again |
| `Revoked` | The credential stays refused | Terminal |
| `Replaced` | Another session took over this client's identity | Terminal |
| `NetworkChanged` | The client ended a tunnel because the host network changed | Reported with a `down` event, never terminal |
| `NoAssignment` | The provider admitted the request but assigned no address | Retried with backoff |
| `ProviderStatus` | The provider refused the request, with its HTTP status | See [Refusals](#refusals) |
| `InvalidConfig` | The configuration is incomplete or malformed | Reported when the client is created, never retried |

Every other failure is transient: the client retries it with backoff.

## Client lifecycle

### Creating a client

A client is created from its tunnel configuration, a credential source, and
optionally a backoff policy and a logger. Creating it MUST fail with
`InvalidConfig` when a required part is missing or malformed.

### States

| State | Meaning | Terminal |
|-------|---------|----------|
| `connecting` | An attempt is starting | No |
| `up` | Forwarding on the preferred path | No |
| `fallback` | Forwarding on a fallback path, such as MASQUE over HTTP/2 | No |
| `down` | Not forwarding; waiting to reconnect, or idle | No |
| `revoked` | The credential stays refused | Yes |
| `replaced` | Another session took over | Yes |

The state names are part of the contract: an SDK that exposes states as
strings MUST use them, and one that uses an enum MUST map to them one to one.

A client starts in `down`. It returns to `down` when the caller stops it. A
terminal state stays after the client stops.

### Running

Running the client keeps the tunnel up until one of:

- the caller stops it, which is not an error, whatever the client was doing;
- the credential is revoked, which ends the run with `Revoked`;
- the session is replaced, which ends the run with `Replaced`.

No other failure ends the run. Each attempt:

1. reports `connecting`;
2. takes a credential, from the source or a pending refetch; a source that
   fails, or returns nothing, is a transient failure;
3. opens the tunnel;
4. reports `up` or `fallback`, with the network and path, each time the
   tunnel comes up, including when it moves from a fallback path back to the
   preferred one within the same attempt;
5. when the tunnel ends, decides what follows:

| Outcome | Client action |
|---------|---------------|
| `Revoked` or `Replaced` | Report the terminal state and end the run with that error |
| The host network changed | Report `down` with `NetworkChanged`, reset the backoff, reconnect at once |
| `CredentialRefused` before the tunnel came up, first time | Fetch the credential again. The same credential revokes. A different one is tried at once, without a backoff wait |
| `CredentialRefused` before the tunnel came up, with a refetched credential | Report `revoked` and end the run with `Revoked` |
| Anything else, including `CredentialRefused` after the tunnel came up | Report `down` with the error, wait out the backoff, reconnect |

### Backoff

- The wait between attempts grows exponentially, by default from 1 second up
  to 30 seconds.
- A tunnel that stayed up for more than a minute resets the wait to its
  initial value. A shorter one does not, so a tunnel that keeps dropping soon
  after it comes up keeps backing off.
- A network change ends any wait at once and resets it.

### Events

An SDK MUST deliver events in order and MUST NOT let a slow reader hold up
the client. When a reader falls behind, the SDK drops the **oldest** pending
events, never the newest: a reader may miss intermediate states but always
sees the latest.

| Event state | Carries |
|-------------|---------|
| `connecting` | nothing |
| `up`, `fallback` | network and path |
| `down`, `revoked`, `replaced` | error |

### Snapshots

The caller can read, at any time and from any thread:

- the current state, which is always the state of the most recent event;
- the current network, while the state is `up` or `fallback`, so a caller that
  missed an event can still apply it;
- the counters.

### Network changes

The caller tells the client when the host's network changes, such as Wi-Fi to
cellular. The client then ends any tunnel that is running or being set up, or
any backoff wait, and reconnects at once, without ending the run. Telling it
never blocks, is safe from any thread, and has no effect while the client is
not running. Several changes reported before the client acts count as one.

## Credentials

### Bearer token

The MASQUE tunnel authenticates with a bearer token. Two credentials are the
same when their tokens are equal; that equality is how the client tells a
rotated credential from the one that was just refused.

### Sources

A credential source is asked for a credential on every attempt, so it can
pick up a rotated one. Every SDK MUST offer:

| Source | Behavior |
|--------|----------|
| Static | Always returns the same credential |
| File | Reads the file on every attempt |
| Environment | Reads an environment variable on every attempt |
| Callback | Asks application code, which may work asynchronously |
| Grant | Reads a [grant](#grant), from a file or an environment variable, on every attempt |

An empty credential is an error, whatever the source.

### Grant

The grant authority issues a grant as JSON. A client reads two fields and
ignores the rest:

```json
{
  "credential": "<bearer token>",
  "vpc": "example-namespace/example-vpc"
}
```

Text that is not a JSON object is a bare credential. The `vpc` field lets an
application take the VPC from the grant.

An SDK MUST NOT log a credential, a grant, or an authorization header.

## MASQUE

The client speaks CONNECT-IP
([RFC 9484](https://datatracker.ietf.org/doc/rfc9484/)) to the provider over
HTTP/3 ([RFC 9220](https://datatracker.ietf.org/doc/rfc9220/) Extended
CONNECT, with HTTP Datagrams from
[RFC 9297](https://datatracker.ietf.org/doc/rfc9297/)) and, as a fallback,
over HTTP/2 ([RFC 8441](https://datatracker.ietf.org/doc/rfc8441/) Extended
CONNECT, with DATAGRAM capsules).

### Configuration

| Field | Meaning |
|-------|---------|
| `authority` | Required. The provider's authority, sent exactly as the provider expects it |
| `vpc` | Required. The VPC to join, as `namespace/name` |
| `endpoint` | Where to connect, when it differs from `authority` |
| `serverName` | The TLS server name to verify, when it differs from the authority's host |
| `rootCAs` | Certificates that verify the provider, when not the system's |
| `transport` | `auto` (the default) tries HTTP/3 and falls back to HTTP/2; `h3` or `h2` use one transport only |
| `h3Retry` | How long a tunnel on HTTP/2 waits before trying to move back to HTTP/3, or off |

An SDK MAY offer a way to skip certificate verification for testing. It
SHOULD make that hard to enable by accident.

The client uses TLS 1.3 or later and verifies the provider's certificate.

### The request

The client opens the tunnel with one Extended CONNECT request:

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

The client fails the attempt when the provider does not support Extended
CONNECT and, over HTTP/3, HTTP Datagrams. It keeps an idle session alive and
ends a session when the provider goes silent.

### Refusals

| Provider response | Meaning | Client action |
|-------------------|---------|---------------|
| 401 | The credential expired | `CredentialRefused` |
| 403 | The credential was rotated, disabled or retired, or the VPC doesn't match | `CredentialRefused` |
| 400, 404, 421 | A configuration problem | End the attempt without trying the other transport |
| 503 over HTTP/3 | The provider refuses HTTP/3 on this path | Fall back to HTTP/2 |
| Any other refusal, or a connection failure | | Fall back to HTTP/2 when allowed, otherwise end the attempt |

### The assigned network

Once the provider admits the request:

1. It assigns the client a prefix with an `ADDRESS_ASSIGN` capsule. The client
   uses the first IPv6 prefix and ignores IPv4 ones. No IPv6 prefix within a
   bounded wait is `NoAssignment`.
2. It advertises the reachable destinations with a `ROUTE_ADVERTISEMENT`
   capsule. The client waits briefly for it; a network without routes is
   valid.
3. The client turns each advertised IPv6 range into the smallest set of
   prefixes that covers it exactly, and ignores IPv4 ranges. It drops the IP
   protocol of each range: a route table can't express it, and the provider
   enforces it.
4. The network's `address` is the first address after the prefix's own, and
   its `mtu` is 1280.

For example, an assignment of `2001:db8:1::/96` gives the address
`2001:db8:1::1`, and a range from `2001:db8:ff::` to
`2001:db8:ff:ffff:ffff:ffff:ffff:ffff` gives the route `2001:db8:ff::/48`.

The network reported for a session does not change during it, in this
version.

### Packets

- **Context.** IP packets travel as HTTP Datagrams on context ID 0. The client
  drops datagrams on any other context, such as the provider's MTU probes.
- **Source.** The client sends only IPv6 packets whose source is inside the
  assigned prefix, and counts the rest as `dropped`.
- **Hop limit.** As RFC 9484 section 4.3 requires, the client decrements each
  packet's hop limit and drops a packet whose hop limit would reach zero.
- **Too big.** A packet larger than the path can carry is not sent. The
  client answers it with an ICMPv6 Packet Too Big, reporting an MTU of 1280,
  delivered back to the device.
- **Capsules.** The client ignores capsule types it doesn't know. A malformed
  capsule ends the session.

Dropping a packet never ends the session.

### Fallback and moving back to HTTP/3

With `transport` set to `auto`:

1. Each attempt tries HTTP/3 first, then HTTP/2. After HTTP/3 fails, the
   client skips it for a while, across reconnects, and goes straight to
   HTTP/2.
2. A tunnel on HTTP/2 tries HTTP/3 again after `h3Retry`, 30 seconds by
   default, alongside the running HTTP/2 session.
3. If the provider admits the HTTP/3 session, the client moves the tunnel
   onto it without a reconnect, keeps the same address, closes the HTTP/2
   session, and reports `up` on HTTP/3.
4. If HTTP/3 refuses the credential, the client reconnects with a fresh one.
5. If HTTP/3 fails otherwise, the client stays on HTTP/2 and doubles the
   wait, up to 15 minutes, before trying again.
6. The provider allows one session per connector, so it ends the HTTP/2
   session when it admits the HTTP/3 one. If the move then doesn't complete
   promptly, the client reconnects.

## Devices

A device carries whole IPv6 packets. An SDK supports one or more of these
modes and documents which:

| Mode | Where the packets are | Typical use |
|------|------------------------|-------------|
| TUN | A virtual network interface the SDK creates | Desktop and server agents |
| File descriptor | A virtual interface an OS VPN framework hands over | Android, Linux |
| Packet I/O | The application hands packets in and takes packets out | iOS VPN extensions, embedding |

For every mode:

- The device belongs to the caller. The client never closes it.
- Packets read from the device during a reconnect SHOULD reach the next
  tunnel rather than be dropped.
- A device that needs privileges the process lacks is reported as an error.

## Applying the network

An SDK MAY offer to apply a network to an interface. When it does, it sets
the MTU, assigns the address, brings the interface up and routes each of the
network's routes through it. Applying a new network removes what an earlier
one added and the new one doesn't have. On a platform it doesn't support, it
fails rather than doing part of the work.

Applying the network is the caller's choice. The client never changes the
host by itself.

## Logging

An SDK SHOULD log through its language's usual logging interface and let the
caller supply a logger. An SDK MUST NOT log credentials, grants or
authorization headers, at any level.

## Language mapping

Each SDK follows its language's conventions for running, stopping, events and
errors. This table is a guide, not part of conformance:

| Language | Running and stopping | Events | Errors |
|----------|----------------------|--------|--------|
| Go | Blocking call, stopped by a context | Channel | Error values |
| Rust | Async call, stopped by cancellation | Async stream | Error enum |
| C | Blocking call on a caller's thread, stopped by a stop call | Callback | Error codes and messages |
| Python | Async call, stopped by cancelling the task | Async iterator or callback | Exceptions |
| Node.js | Promise, stopped by an abort signal | Event emitter or async iterator | Errors with codes |
| Java and Kotlin | Blocking call or coroutine, stopped by closing | Listener or flow | Exceptions |
| Swift | Async call, stopped by cancelling the task | Async stream | Error enum |

## Conformance

An SDK conforms when it passes every scenario of each part it claims. The
scenarios run against a test provider that can:

- accept a configured token and VPC, and refuse others;
- assign a configured prefix and advertise configured routes;
- answer the packets a client sends;
- leave HTTP/3 unanswered, or refuse it with a given status;
- rotate its token, so open sessions stay and new ones need the new token;
- end the open session, as it does when a grant expires;
- end the old session when a new one for the same connector is admitted;
- report which transports it admitted, in order.

### Core

| ID | Scenario |
|----|----------|
| CORE-01 | Creating a client with missing or malformed configuration fails |
| CORE-02 | State and network follow each transition; there is no network outside `up` and `fallback` |
| CORE-03 | A transient failure reconnects with backoff |
| CORE-04 | The backoff keeps growing while tunnels drop soon after coming up |
| CORE-05 | The backoff resets after a tunnel that stayed up past the stable window |
| CORE-06 | The stable window counts from the first `up` of an attempt |
| CORE-07 | A refused credential is refetched once and the fresh one tried at once |
| CORE-08 | A rotated credential is picked up after a refusal |
| CORE-09 | The same credential returned after a refusal revokes |
| CORE-10 | A fresh credential refused too revokes |
| CORE-11 | A revoked credential ends the run with `Revoked` |
| CORE-12 | A replaced session ends the run with `Replaced` |
| CORE-13 | A terminal state stays after the run ends |
| CORE-14 | A credential source failure is retried with backoff |
| CORE-15 | A source that returns no credential counts as a source failure, also on refetch |
| CORE-16 | Stopping during a backoff wait ends the run promptly, without an error |
| CORE-17 | Stopping during a credential fetch ends the run without an error |
| CORE-18 | Stopping while up ends the run without an error |
| CORE-19 | A network change ends a running tunnel and reconnects at once |
| CORE-20 | A network change cuts a backoff wait short |
| CORE-21 | A network change while the client is not running does nothing |
| CORE-22 | Concurrent network changes count as one |
| CORE-23 | A reader that falls behind loses the oldest events, never the newest |
| CORE-24 | A slow reader still sees the `up` after many failures |
| CORE-25 | Counters count traffic and reconnects |
| CORE-26 | A fallback path reports `fallback`, not `up` |

### Credentials

| ID | Scenario |
|----|----------|
| CRED-01 | Two credentials are equal only when their tokens match |
| CRED-02 | A file source picks up a rotated file |
| CRED-03 | An empty credential is an error, from any source |
| CRED-04 | Environment and callback sources |
| CRED-05 | A grant and a bare credential are both read |
| CRED-06 | The grant's VPC is available to the application |

### MASQUE

| ID | Scenario |
|----|----------|
| MASQUE-01 | Configuration without `authority` or `vpc` is rejected |
| MASQUE-02 | The client is assigned its network and forwards packets both ways over HTTP/3 |
| MASQUE-03 | Over HTTP/2, the same |
| MASQUE-04 | Refusals map to errors as in [Refusals](#refusals) |
| MASQUE-05 | HTTP/3 unanswered or refused with 503 falls back to HTTP/2 and reports `fallback` |
| MASQUE-06 | A reconnect while HTTP/3 is being skipped goes straight to HTTP/2 |
| MASQUE-07 | A tunnel on HTTP/2 moves back to HTTP/3 without a reconnect and keeps its address |
| MASQUE-08 | A failed move back keeps HTTP/2 and waits longer before the next try |
| MASQUE-09 | No move back when the transport is fixed or moving back is off |
| MASQUE-10 | A move back that refuses the credential leads to a reconnect with a fresh one |
| MASQUE-11 | The provider ending HTTP/2 during a successful move loses no tunnel |
| MASQUE-12 | The provider ending HTTP/2 when the move fails leads to a reconnect |
| MASQUE-13 | The provider ending the session leads to a reconnect |
| MASQUE-14 | An idle session stays up, and a silent provider ends it |
| MASQUE-15 | The hop limit is decremented, and a packet that would reach zero is dropped |
| MASQUE-16 | A packet too large for the path is answered with Packet Too Big |
| MASQUE-17 | Packets from outside the prefix are dropped and counted |
| MASQUE-18 | A malformed capsule ends the session |
| MASQUE-19 | The network is built from the assignment and routes as specified |

### Devices

| ID | Scenario |
|----|----------|
| DEV-01 | Packets read during a reconnect reach the next tunnel |
| DEV-02 | A device failure ends the attempt |
| DEV-03 | Stopping the client leaves the device open |

## Open questions

These need a decision before the contract reaches version 1:

1. **Replaced sessions.** The provider can't yet say why it ended a session,
   so a replaced session looks like a dropped one and reconnects. SDKs can
   report `Replaced` only once the provider signals it.
2. **Connection profile.** Every SDK will want one call that takes a token,
   fetches the tunnel configuration from Datum's API, and connects. The API
   doesn't exist yet.
3. **Userspace mode.** Server-side SDKs usually can't create a virtual
   interface. Reaching the gVPC through sockets inside the SDK needs its own
   part of the contract.
4. **Network updates.** RFC 9484 lets the provider assign addresses and
   advertise routes again during a session. Whether the client reports an
   updated network is open.
5. **Contract versioning.** How an SDK reports the contract version it meets,
   and how the test provider rejects an SDK it doesn't support.
6. **Destination filter.** Whether the client drops packets to destinations
   outside the advertised routes, and counts them as `dropped`, or sends them
   for the provider to drop. Either way, both transports behave the same.
7. **DNS.** RFC 9484 extensions let the provider assign DNS servers. Whether
   the network includes them, and when the provider sends them, is open.
