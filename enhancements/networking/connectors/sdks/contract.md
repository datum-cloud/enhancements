# Datum Connect SDK contract

**Status:** draft, contract version 0.2.

This document defines what the Datum Connect SDK does: the objects it
exposes, the client's states and how it moves between them, how it handles
credentials, and how it behaves on the wire. It describes behavior, not how
the SDK achieves it. The SDK conforms to this contract and proves it with the
scenarios in [Conformance](#conformance).

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in
[RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119).

## Contents

- [Scope](#scope)
- [Changes from 0.1](#changes-from-01)
- [Object model](#object-model)
- [Client lifecycle](#client-lifecycle)
- [Credentials](#credentials)
- [Session](#session)
- [MASQUE](#masque)
- [WireGuard](#wireguard)
- [Devices](#devices)
- [Applying the network](#applying-the-network)
- [Logging](#logging)
- [Conformance](#conformance)
- [Open questions](#open-questions)

## Scope

The SDK connects one application or device to one Datum Galactic VPC (gVPC)
from outside Datum's platform. It keeps a tunnel up, reports the network the
provider assigns, and moves IP packets between the tunnel and a device.

The contract has these parts:

| Part | What it covers |
|------|----------------|
| Core | The client, its states and events, reconnects, credentials |
| Session | Signing in, the contract version, refusals, the assigned network and how a session ends, for every transport |
| MASQUE | Packets over CONNECT-IP, on HTTP/3 and HTTP/2 |
| WireGuard | Packets over WireGuard, with a session that signs in and assigns the network |
| Device modes | Where packets come from and go to |

Configuring the host's network ([Applying the network](#applying-the-network))
is optional and platform-specific.

Out of scope for this version: tunnel protocols other than MASQUE and
WireGuard, WireGuard peers configured without the SDK, a connection profile
fetched from Datum's API, IPv4, and DNS servers assigned by the provider. A
userspace mode is an [open question](#open-questions).

## Changes from 0.1

Version 0.2 is not compatible with 0.1 (see
[Contract version](#contract-version)). It:

- adds [WireGuard](#wireguard) as a transport, preferred over MASQUE when the
  transport is `auto`;
- moves signing in, the contract version, refusals, the assigned network and
  network updates out of MASQUE into [Session](#session), which every
  transport shares;
- adds the session end capsule, so the provider can say why it ended a
  session, and a replaced session can be told apart from a dropped one;
- adds the `masque` and `wg` transport settings and the `wgRetry` and
  `handshakeTimeout` fields.

Conformance scenarios keep their 0.1 IDs, even where the rule they check moved
to [Session](#session).

## Object model

Names below are the contract's. The SDK may spell them to suit its API, but
keeps the meaning each object has here.

| Object | What it is |
|--------|------------|
| **Client** | Keeps one tunnel up. Owns the states, reconnects and credential refetches. |
| **Credential** | What the client authenticates a session with: a bearer token. |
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
| `transport` | `"wg"`, `"h3"` or `"h2"`: WireGuard, or MASQUE over HTTP/3 or HTTP/2 |
| `fallback` | True when the preferred path failed, or was skipped, and this one was used instead |

### Stats

| Field | Meaning |
|-------|---------|
| `packetsOut`, `bytesOut` | Packets and bytes sent into the tunnel |
| `packetsIn`, `bytesIn` | Packets and bytes delivered to the device |
| `reconnects` | Tunnels that came up and later went down |
| `dropped` | Device packets the client did not send, such as those from outside the assigned prefix or to destinations outside the routes |
| `path` | The path of the current or last tunnel |

Counters MUST NOT reset while the client exists.

### Errors

The SDK MUST let the caller tell these kinds apart, in whatever form is
idiomatic:

| Kind | Meaning | Client behavior |
|------|---------|-----------------|
| `CredentialRefused` | The provider refused the credential | Refetch once, then `Revoked` if refused again |
| `Revoked` | The credential stays refused | Terminal |
| `Replaced` | Another session took over this client's identity | Terminal |
| `IncompatibleContract` | The provider doesn't support the contract version the SDK meets. Carries the versions the provider supports | Terminal |
| `NetworkChanged` | The client ended a tunnel because the host network changed | Reported with a `down` event, never terminal |
| `NoAssignment` | The provider admitted the session but assigned no address, or, for WireGuard, no peer | Retried with backoff |
| `ProviderStatus` | The provider refused the session, with its HTTP status | See [Refusals](#refusals) |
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
| `fallback` | Forwarding on a fallback path, such as MASQUE when WireGuard failed, or MASQUE over HTTP/2 | No |
| `down` | Not forwarding; waiting to reconnect, or idle | No |
| `revoked` | The credential stays refused | Yes |
| `replaced` | Another session took over | Yes |
| `incompatible` | The provider doesn't support the SDK's contract version | Yes |

The state names are part of the contract. The SDK MUST expose states with
these names, or map to them one to one.

A client starts in `down`. It returns to `down` when the caller stops it. A
terminal state stays after the client stops.

### Running

Running the client keeps the tunnel up until one of:

- the caller stops it, which is not an error, whatever the client was doing;
- the credential is revoked, which ends the run with `Revoked`;
- the session is replaced, which ends the run with `Replaced`;
- the provider refuses the SDK's contract version, which ends the run with
  `IncompatibleContract`.

No other failure ends the run. Each attempt:

1. reports `connecting`;
2. takes a credential, from the source or a pending refetch; a source that
   fails, or returns nothing, is a transient failure;
3. opens a session and its tunnel;
4. reports `up` or `fallback`, with the network and path, each time the
   tunnel comes up, including when it moves from a fallback path back to the
   preferred one within the same attempt;
5. when the tunnel ends, decides what follows:

| Outcome | Client action |
|---------|---------------|
| `Revoked`, `Replaced` or `IncompatibleContract` | Report the terminal state and end the run with that error |
| The host network changed | Report `down` with `NetworkChanged`, reset the backoff, reconnect at once |
| `CredentialRefused` before the tunnel came up, first time | Fetch the credential again. The same credential revokes. A different one is tried at once, without a backoff wait |
| `CredentialRefused` before the tunnel came up, with a refetched credential | Report `revoked` and end the run with `Revoked` |
| The provider ended the session for its credential (see [Ending a session](#ending-a-session)) | As `CredentialRefused` before the tunnel came up, first time |
| Anything else, including `CredentialRefused` after the tunnel came up | Report `down` with the error, wait out the backoff, reconnect |

### Backoff

- The wait between attempts grows exponentially, by default from 1 second up
  to 30 seconds.
- A tunnel that stayed up for more than a minute resets the wait to its
  initial value. A shorter one does not, so a tunnel that keeps dropping soon
  after it comes up keeps backing off.
- A network change ends any wait at once and resets it.

### Events

The SDK MUST deliver events in order and MUST NOT let a slow reader hold up
the client. When a reader falls behind, the SDK drops the **oldest** pending
events, never the newest: a reader may miss intermediate states but always
sees the latest.

| Event state | Carries |
|-------------|---------|
| `connecting` | nothing |
| `up`, `fallback` | network and path |
| `down`, `revoked`, `replaced`, `incompatible` | error |

When the provider updates the network during a session, the client reports
its current state again, `up` or `fallback`, with the updated network. See
[Network updates](#network-updates).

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

A session authenticates with a bearer token, whatever its transport. Two
credentials are the same when their tokens are equal; that equality is how
the client tells a rotated credential from the one that was just refused.

### Sources

A credential source is asked for a credential on every attempt, so it can
pick up a rotated one. The SDK MUST offer:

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

The SDK MUST NOT log a credential, a grant, or an authorization header.

## Session

Every tunnel starts with a session: one Extended CONNECT request that signs
in, states the contract version, and stays open for as long as the tunnel
runs. On it the provider assigns the network, updates it, and says why it
ends the session. The tunnel lives exactly as long as its session.

- For **MASQUE**, the session is the CONNECT-IP request, and its packets
  travel on the same request (see [MASQUE](#masque)).
- For **WireGuard**, the session carries no packets. It signs in, exchanges
  WireGuard keys and assigns the network; the packets travel over WireGuard
  (see [WireGuard](#wireguard)).

### Configuration

| Field | Meaning |
|-------|---------|
| `authority` | Required. The provider's authority, sent exactly as the provider expects it |
| `vpc` | Required. The VPC to join, as `namespace/name` |
| `endpoint` | Where to connect, when it differs from `authority` |
| `serverName` | The TLS server name to verify, when it differs from the authority's host |
| `rootCAs` | Certificates that verify the provider, when not the system's |
| `transport` | `auto` (the default) tries WireGuard, then MASQUE. `masque` tries MASQUE over HTTP/3, then HTTP/2. `wg`, `h3` or `h2` use one transport only |
| `wgRetry` | How long a tunnel on MASQUE waits before trying to move to WireGuard, or off. 30 seconds by default |
| `h3Retry` | How long a tunnel on HTTP/2 waits before trying to move back to HTTP/3, or off. 30 seconds by default |
| `handshakeTimeout` | How long a WireGuard tunnel waits for its first handshake. 5 seconds by default |

The SDK MAY offer a way to skip certificate verification for testing. It
SHOULD make that hard to enable by accident.

The client uses TLS 1.3 or later and verifies the provider's certificate.

### The request

The client opens a session with one Extended CONNECT request. Every session
carries:

| Field | Value |
|-------|-------|
| `:method` | `CONNECT` |
| `:scheme` | `https` |
| `:authority` | `authority` |
| `capsule-protocol` | `?1` |
| `authorization` | `Bearer <token>` |
| `galactic-vpc` | `vpc` |
| `galactic-contract-version` | The contract version the SDK meets, such as `0.2` |
| `galactic-sdk-version` | Optional. The SDK's build version, for diagnostics |

And, by transport:

| Field | MASQUE | WireGuard |
|-------|--------|-----------|
| `:protocol` | `connect-ip` | `galactic-wireguard` |
| `:path` | `/.well-known/masque/ip/*/*/` | `/.well-known/galactic/wireguard/` |
| `galactic-wireguard-key` | absent | The client's WireGuard public key, in base64 |
| HTTP version | HTTP/3, or HTTP/2 as a fallback | HTTP/2 |

The client fails the attempt when the provider does not support Extended
CONNECT and, for MASQUE over HTTP/3, HTTP Datagrams. It keeps an idle session
alive and ends a session when the provider goes silent.

### Contract version

The client MUST send `galactic-contract-version` on every request. It is the
same version the SDK reports at run time.

The provider supports a set of contract versions and admits a request whose
version has the same major version as one of them. While the contract is at
version 0, each minor version counts as a major version: `0.1` and `0.2` are
not compatible. A request without a version, or with one the provider doesn't
support, is refused as described in [Refusals](#refusals).

A provider that supports `0.2` admits a WireGuard session only from a client
that sends `0.2`. While clients meeting `0.1` remain, the provider SHOULD
support both versions.

`galactic-sdk-version` names the SDK build, such as a release tag, so the
provider can count and diagnose sessions by build. The SDK SHOULD send it. The
provider MUST NOT refuse a request because it is missing or because of its
value: compatibility is decided by the contract version alone.

### Refusals

| Provider response | Meaning | Client action |
|-------------------|---------|---------------|
| 401 | The credential expired | `CredentialRefused` |
| 403 | The credential was rotated, disabled or retired, or the VPC doesn't match | `CredentialRefused` |
| 400 with a `galactic-contract-versions` header | The provider doesn't support the request's contract version. The header lists the versions it supports, comma-separated | `IncompatibleContract`, carrying the supported versions, without trying another transport |
| 400 without that header, 404, 421 | A configuration problem, such as a malformed WireGuard key | End the attempt without trying another transport |
| 501 to a WireGuard session | The provider doesn't offer WireGuard | Fall back to MASQUE when allowed, otherwise end the attempt |
| 503 to MASQUE over HTTP/3 | The provider refuses HTTP/3 on this path | Fall back to HTTP/2 |
| Any other refusal, or a connection failure | | Fall back to the next transport when allowed, otherwise end the attempt |

### The assigned network

Once the provider admits the session:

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

The capsules are the ones [RFC 9484](https://datatracker.ietf.org/doc/rfc9484/)
defines, on both transports. The provider assigns a connector the same prefix
on every session, whatever its transport.

For example, an assignment of `2001:db8:1::/96` gives the address
`2001:db8:1::1`, and a range from `2001:db8:ff::` to
`2001:db8:ff:ffff:ffff:ffff:ffff:ffff` gives the route `2001:db8:ff::/48`.

### Network updates

The provider may send `ADDRESS_ASSIGN` and `ROUTE_ADVERTISEMENT` capsules
again during a session. The client builds the network from them by the same
rules and, when the result differs from the current network:

- reports its current state again, `up` or `fallback`, with the new network,
  without a reconnect;
- updates the network snapshot, and applies the source and destination rules
  of its transport to the new network at once.

An update that assigns no IPv6 prefix ends the session, and the client
reconnects.

### Ending a session

The provider keeps one session per connector. Admitting a new session ends
the old one, except as [WireGuard](#moving-between-wireguard-and-masque)
describes.

Before it ends a session on purpose, the provider sends a `SESSION_END`
capsule (type `0x67616c02`) whose value is one variable-length integer, the
reason:

| Reason | Meaning | Client action |
|--------|---------|---------------|
| 0, or one the client doesn't know | No reason given | Reconnect with backoff |
| 1 | Another session took over this connector | `Replaced` |
| 2 | The credential expired or was retired | Refetch the credential, as for `CredentialRefused` before the tunnel came up |

A session that ends without a `SESSION_END` capsule ends with no reason given.

While the client moves its own tunnel to a new session (see
[Moving back to HTTP/3](#fallback-and-moving-back-to-http3) and
[Moving between WireGuard and MASQUE](#moving-between-wireguard-and-masque)),
the old session's end is part of the move, whatever its reason.

## MASQUE

The client speaks CONNECT-IP
([RFC 9484](https://datatracker.ietf.org/doc/rfc9484/)) to the provider over
HTTP/3 ([RFC 9220](https://datatracker.ietf.org/doc/rfc9220/) Extended
CONNECT, with HTTP Datagrams from
[RFC 9297](https://datatracker.ietf.org/doc/rfc9297/)) and, as a fallback,
over HTTP/2 ([RFC 8441](https://datatracker.ietf.org/doc/rfc8441/) Extended
CONNECT, with DATAGRAM capsules). The request, refusals and assigned network
are in [Session](#session).

### Packets

- **Context.** IP packets travel as HTTP Datagrams on context ID 0. The client
  drops datagrams on any other context, such as the provider's MTU probes.
- **Source.** The client sends only IPv6 packets whose source is inside the
  assigned prefix, and counts the rest as `dropped`.
- **Destination.** The client sends only packets whose destination is inside
  one of the network's routes, and counts the rest as `dropped`. Both
  transports apply this rule.
- **Hop limit.** As RFC 9484 section 4.3 requires, the client decrements each
  packet's hop limit and drops a packet whose hop limit would reach zero.
- **Too big.** A packet larger than the path can carry is not sent. The
  client answers it with an ICMPv6 Packet Too Big, reporting an MTU of 1280,
  delivered back to the device.
- **Capsules.** The client ignores capsule types it doesn't know. A malformed
  capsule ends the session.

Dropping a packet never ends the session.

### Fallback and moving back to HTTP/3

When MASQUE may use both HTTP versions (`transport` is `auto` or `masque`):

1. Each MASQUE attempt tries HTTP/3 first, then HTTP/2. After HTTP/3 fails,
   the client skips it for a while, across reconnects, and goes straight to
   HTTP/2.
2. A tunnel on HTTP/2 tries HTTP/3 again after `h3Retry`, alongside the
   running HTTP/2 session.
3. If the provider admits the HTTP/3 session, the client moves the tunnel
   onto it without a reconnect, keeps the same address, closes the HTTP/2
   session, and reports its state on HTTP/3: `up` when MASQUE is the
   preferred transport, `fallback` otherwise.
4. If HTTP/3 refuses the credential, the client reconnects with a fresh one.
5. If HTTP/3 fails otherwise, the client stays on HTTP/2 and doubles the
   wait, up to 15 minutes, before trying again.
6. The provider ends the HTTP/2 session when it admits the HTTP/3 one. If the
   move then doesn't complete promptly, the client reconnects.

## WireGuard

The client carries packets over WireGuard
([whitepaper](https://www.wireguard.com/papers/wireguard.pdf)), with a
[session](#session) that signs in, exchanges keys and assigns the network.

### Keys

The client generates a new X25519 key pair for every session. It sends the
public key in `galactic-wireguard-key` and keeps the private key in memory
only: the SDK MUST NOT store, log or expose it.

### The peer

Once the provider admits the session, it sends a `WIREGUARD_PEER` capsule
(type `0x67616c01`) with:

| Field | Size | Value |
|-------|------|-------|
| Public key | 32 bytes | The provider's WireGuard public key |
| Port | 2 bytes | The UDP port of the provider's WireGuard endpoint, in network byte order |
| Address | 4 or 16 bytes | Its IPv4 or IPv6 address; the capsule's length says which |

No peer within the same bounded wait as the assignment is `NoAssignment`. A
capsule of another length is malformed and ends the session.

The provider may send a new `WIREGUARD_PEER` capsule during the session. The
client then switches to the new peer without a reconnect and without an
event.

### Bringing the tunnel up

With the network and the peer, the client sets up WireGuard: its own key, the
provider as its one peer, and the network's routes as the peer's allowed IPs.
The tunnel is up when the first handshake completes; the client then reports
`up` or `fallback` with transport `wg`.

When no handshake completes within `handshakeTimeout`, WireGuard has failed:
the client closes the session and falls back as
[Moving between WireGuard and MASQUE](#moving-between-wireguard-and-masque)
describes.

### Keeping it up

- The client sends a WireGuard keepalive every 25 seconds, so a NAT on its
  path keeps the mapping, and keeps the session alive as any idle session.
- WireGuard rekeys on its own; the session plays no part in it.
- When no handshake has completed for 3 minutes, the client closes the
  session and reconnects.
- When the session ends, the client takes the WireGuard tunnel down at once.

### Packets

- **Source.** The client sends only IPv6 packets whose source is inside the
  assigned prefix, and counts the rest as `dropped`.
- **Destination.** The client sends only packets whose destination is inside
  one of the network's routes, and counts the rest as `dropped`.
- **Too big.** A packet larger than the network's MTU is not sent. The client
  answers it with an ICMPv6 Packet Too Big, reporting an MTU of 1280,
  delivered back to the device.
- **Receive.** The client delivers only IPv6 packets whose destination is
  inside the assigned prefix, and drops the rest.

The client does not change the hop limit; the provider forwards as a router
does. Dropping a packet never ends the session.

### Moving between WireGuard and MASQUE

When `transport` is `auto`:

1. Each attempt tries WireGuard first. When the provider refuses the WireGuard
   session with 501, or WireGuard fails as above, the client closes the
   session and opens a MASQUE one, following MASQUE's own fallback, and
   reports `fallback`. After WireGuard fails, the client skips it for a while,
   across reconnects, and goes straight to MASQUE.
2. A tunnel on MASQUE tries WireGuard again after `wgRetry`, alongside the
   running MASQUE session.
3. The provider admits that WireGuard session alongside the MASQUE one, and
   ends the MASQUE session only once the first WireGuard handshake completes.
   The client then moves the tunnel onto WireGuard without a reconnect, keeps
   the same address, and reports `up` with transport `wg`.
4. If the WireGuard session refuses the credential, the client reconnects with
   a fresh one.
5. If WireGuard fails otherwise, the client closes the WireGuard session,
   stays on MASQUE, and doubles the wait, up to 15 minutes, before trying
   again.

With `transport` set to `wg`, a WireGuard failure ends the attempt, and the
client retries with backoff. With `masque`, `h3` or `h2`, the client never
tries WireGuard.

## Devices

A device carries whole IPv6 packets. The SDK supports these modes:

| Mode | Where the packets are | Typical use |
|------|------------------------|-------------|
| TUN | A virtual network interface the SDK creates | Desktop and server agents |
| File descriptor | A virtual interface an OS VPN framework hands over | Mobile and desktop VPN frameworks |
| Packet I/O | The application hands packets in and takes packets out | Mobile VPN extensions, embedding |

For every mode:

- The device belongs to the caller. The client never closes it.
- Packets read from the device during a reconnect SHOULD reach the next
  tunnel rather than be dropped.
- A device that needs privileges the process lacks is reported as an error.

The WireGuard transport uses the same device as MASQUE. It does not create a
WireGuard interface in the host's kernel.

## Applying the network

The SDK MAY offer to apply a network to an interface. When it does, it sets
the MTU, assigns the address, brings the interface up and routes each of the
network's routes through it. Applying a new network removes what an earlier
one added and the new one doesn't have. On a platform it doesn't support, it
fails rather than doing part of the work.

Applying the network is the caller's choice. The client never changes the
host by itself.

## Logging

The SDK SHOULD let the caller supply a logger. The SDK MUST NOT log
credentials, grants, authorization headers or WireGuard private keys, at any
level.

## Conformance

The SDK conforms when it passes every scenario. The scenarios run against a
test provider that can:

- accept a configured token and VPC, and refuse others;
- assign a configured prefix and advertise configured routes, and send a new
  assignment or new routes during a session;
- answer the packets a client sends, over MASQUE and over WireGuard;
- leave HTTP/3 unanswered, or refuse it with a given status;
- refuse WireGuard sessions with a given status, leave WireGuard handshakes
  unanswered, and send a new peer during a session;
- rotate its token, so open sessions stay and new ones need the new token;
- end the open session, with or without a `SESSION_END` reason;
- end the old session when a new one for the same connector is admitted;
- report which transports it admitted, in order;
- support a configured set of contract versions, and report the version
  headers each request carried.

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

### Session

| ID | Scenario |
|----|----------|
| SESSION-01 | A session ended with reason 1 reports `replaced` and ends the run with `Replaced`, over every transport |
| SESSION-02 | A session ended with reason 2 refetches the credential: a fresh one reconnects at once, the same one revokes |
| SESSION-03 | A session ended with reason 0, an unknown reason or no `SESSION_END` capsule reconnects with backoff |
| SESSION-04 | The old session's end during a move, whatever its reason, neither ends the run nor reconnects |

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
| MASQUE-20 | New routes during a session are reported with the current state, without a reconnect |
| MASQUE-21 | A new assignment during a session changes the address, and one with no IPv6 prefix leads to a reconnect |
| MASQUE-22 | Packets to destinations outside the routes are dropped and counted, over both transports |
| MASQUE-23 | Every request carries the contract version the SDK reports at run time, over every transport |
| MASQUE-24 | A client that sends no SDK build version, with a supported contract version, is admitted and reports `up` |
| MASQUE-25 | A refused contract version reports `incompatible` and ends the run with `IncompatibleContract`, carrying the provider's supported versions, without trying another transport or retrying |

### WireGuard

| ID | Scenario |
|----|----------|
| WG-01 | The client is assigned its network and forwards packets both ways over WireGuard, and reports `up` with transport `wg` |
| WG-02 | Every session sends a new public key in `galactic-wireguard-key` |
| WG-03 | A session with no peer within the wait is `NoAssignment`, and a malformed peer capsule ends the session |
| WG-04 | A new peer during a session takes effect without a reconnect or an event |
| WG-05 | A WireGuard session refused with 501 falls back to MASQUE and reports `fallback` |
| WG-06 | A handshake that doesn't complete within `handshakeTimeout` falls back to MASQUE and reports `fallback` |
| WG-07 | A reconnect while WireGuard is being skipped goes straight to MASQUE |
| WG-08 | A tunnel on MASQUE moves to WireGuard without a reconnect, keeps its address and reports `up` |
| WG-09 | A failed move to WireGuard keeps MASQUE and waits longer before the next try |
| WG-10 | No move to WireGuard when the transport isn't `auto` or `wgRetry` is off |
| WG-11 | With `transport` set to `wg`, a WireGuard failure reconnects with backoff and never tries MASQUE |
| WG-12 | The session ending takes the WireGuard tunnel down and leads to a reconnect |
| WG-13 | No completed handshake for 3 minutes ends the session and leads to a reconnect |
| WG-14 | Packets from outside the prefix, or to destinations outside the routes, are dropped and counted |
| WG-15 | A packet larger than the network's MTU is answered with Packet Too Big |
| WG-16 | Network updates during a session apply as over MASQUE, without a reconnect |

### Devices

| ID | Scenario |
|----|----------|
| DEV-01 | Packets read during a reconnect reach the next tunnel |
| DEV-02 | A device failure ends the attempt |
| DEV-03 | Stopping the client leaves the device open |

## Open questions

These need a decision before the contract reaches version 1:

1. **Userspace mode.** Server applications usually can't create a virtual
   interface. Reaching the gVPC through connections the SDK opens and accepts
   on the application's behalf needs its own part of the contract.
2. **WireGuard path MTU.** WireGuard adds 80 bytes over IPv6 and 60 over IPv4,
   so a 1280-byte inner packet needs a path MTU of 1360 bytes over IPv6. On a
   smaller path, large packets are lost without an error, and the handshake,
   which is small, still succeeds. The contract needs a rule to detect this,
   such as a probe after the first handshake, and to fall back to MASQUE when
   it fails.
3. **More than one WireGuard endpoint.** The peer capsule names one endpoint.
   A provider reachable over both IPv4 and IPv6, or through several sites, may
   need to offer a list for the client to try in order.
