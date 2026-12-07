# Datum Connect SDK contract: WireGuard transport

**Status:** draft, part of contract version 0.3.

This document defines the WireGuard transport of the
[Datum Connect SDK contract](../contract.md). The client carries packets
over WireGuard ([whitepaper](https://www.wireguard.com/papers/wireguard.pdf)),
with a [session](../contract.md#session) that signs in, exchanges keys and
assigns the network.

Everything the contract defines for every transport applies here: the
session, refusals, the assigned network, how a session ends, and the packet
rules. This document adds what is specific to WireGuard.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in
[RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119).

## Contents

- [Configuration](#configuration)
- [The session](#the-session)
- [Keys](#keys)
- [The peer](#the-peer)
- [Bringing the tunnel up](#bringing-the-tunnel-up)
- [Keeping it up](#keeping-it-up)
- [Packets](#packets)
- [The transport interface](#the-transport-interface)
- [Conformance](#conformance)
- [Open questions](#open-questions)

## Configuration

A client uses this transport when its `tunnel` field is `wireguard`. This
field adds to the contract's [Configuration](../contract.md#configuration):

| Field | Meaning |
|-------|---------|
| `handshakeTimeout` | How long the client waits for a WireGuard handshake to complete. 10 seconds by default |

A `handshakeTimeout` of 0 or less is `InvalidConfig`.

WireGuard runs over UDP only. On a network that blocks UDP, the client stays
`down` and keeps retrying with backoff; it never falls back to MASQUE. An
application that has to work on such networks uses MASQUE.

## The session

The session signs in, exchanges keys and assigns the network. It carries no
packets. The request carries the contract's
[common fields](../contract.md#the-request), with:

| Field | Value |
|-------|-------|
| `:protocol` | `galactic-wireguard` |
| `:path` | `/.well-known/galactic/wireguard/` |
| `galactic-wireguard-key` | The client's WireGuard public key, as 44 characters of standard base64 with padding |

`galactic-wireguard` and `/.well-known/galactic/wireguard/` are Datum's own
values, not registered with IANA.

The session runs over HTTP/2. Its only path has `Path.transport` `"wg"`, so
the client reports `up`, never `fallback`.

WireGuard adds one row to the contract's
[Refusals](../contract.md#refusals):

| Provider response | Meaning | Client action |
|-------------------|---------|---------------|
| 501 | The provider doesn't offer WireGuard | `ProviderStatus`. Report `down` and retry with backoff |

On a WireGuard session the client also ignores `DATAGRAM` capsules.

## Keys

The client generates a new X25519 key pair for every session. It sends the
public key in `galactic-wireguard-key` and keeps the private key in memory
only: the SDK MUST NOT store, log or expose it.

## The peer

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
event:

1. It drops outbound packets until a handshake with the new peer completes,
   and counts them as `dropped`.
2. It starts a handshake with the new peer at once, and restarts the silence
   timer in [Keeping it up](#keeping-it-up).
3. When that handshake doesn't complete within `handshakeTimeout`, the client
   closes the session and reconnects with backoff.

## Bringing the tunnel up

With the network and the peer, the client sets up WireGuard: its own key, and
the provider as its one peer, with `::/0` as the peer's allowed IPs. The
client enforces the network's prefix and routes itself, through the
contract's [packet rules](../contract.md#packets), so a route update never
changes the peer.

The client sends its handshake initiation as soon as it has the peer, and a
keepalive as soon as the handshake completes. `handshakeTimeout` counts from
the first initiation to a peer. A new `WIREGUARD_PEER` before the first
handshake completes replaces the peer, and the client starts a handshake
with it and restarts the count; the first handshake with any peer brings the
tunnel up. The tunnel is up when the first
handshake completes; the client then reports `up` with transport `wg`.

When no handshake completes within `handshakeTimeout`, the client closes the
session and reconnects with backoff.

## Keeping it up

- The session keeps its HTTP/2 connection alive with a PING after 10 seconds
  without other traffic. When the client has received nothing on that
  connection for 30 seconds, it ends the session. Capsules are rare on a
  WireGuard session, so the client judges silence by the connection, never
  by capsules.
- Both the client and the provider send a WireGuard keepalive after 25
  seconds without other traffic.
- When the client has received no authenticated WireGuard packet from the
  provider for 75 seconds, it closes the session and reconnects with backoff.
- WireGuard rekeys on its own; the session plays no part in it.
- When the session ends, the client takes the WireGuard tunnel down at once.

A test build of the SDK MAY shorten these timers, and `handshakeTimeout`'s
default, so the scenarios run quickly.

## Packets

The contract's [packet rules](../contract.md#packets) apply. A packet larger
than the network's MTU, 1280 bytes, is too big. The client does not change
the hop limit; the provider forwards as a router does.

The WireGuard transport uses the contract's device modes. It does not create
a WireGuard interface in the host's kernel.

## The transport interface

How WireGuard meets the contract's
[transport interface](../contract.md#transport-interface):

- **Run.** A run generates a key pair, opens the session, waits for the
  network and the peer, and brings WireGuard up. It has one path and never
  falls back or moves, so every `SESSION_END`, reason 3 included, ends the
  run as `SessionEnded(reason)`. The core then acts on it as the contract's
  [Ending a session](../contract.md#ending-a-session) says: for reason 3, it
  reports `down` and reconnects with backoff.
- **Up.** The run reports `up` with path `wg` once the first handshake has
  completed, and again after each network update from then on. An update
  that arrives before the first handshake is applied, and the first `up`
  carries it. A switch to a new peer reports nothing.
- **Across runs.** The transport keeps nothing; every run starts with a new
  key pair.

| Way the run ends | Outcome |
|------------------|---------|
| The core stopped the run | `Stopped` |
| 401 or 403 | `CredentialRefused` |
| 400 with `galactic-contract-versions` | `IncompatibleContract(versions)` |
| No IPv6 prefix or no peer within the wait, or a network update with no prefix | `NoAssignment` |
| 400 without that header, 404, 421, 501, or any other refusal | `ProviderStatus(status)` |
| A `SESSION_END` | `SessionEnded(reason)` |
| A failed connection, no handshake within `handshakeTimeout`, 75 seconds without an authenticated WireGuard packet, 30 seconds of silence on the session's connection, a malformed capsule, the session ending without a `SESSION_END`, or a device that failed | `Transient(error)` |

## Conformance

Besides what the contract's test provider can do, the WireGuard test provider
runs a real WireGuard endpoint, and can:

- refuse WireGuard sessions with a given status;
- send no peer, a malformed peer, or a new peer during a session;
- leave handshakes unanswered, or stop answering after the first one;
- stop sending WireGuard keepalives.

| ID | Scenario |
|----|----------|
| WG-01 | The client is assigned its network and forwards packets both ways over WireGuard, and reports `up` with transport `wg` and `fallback` false |
| WG-02 | Every session sends a new public key in `galactic-wireguard-key`, as 44 characters of base64 |
| WG-03 | A session with no peer within the wait is `NoAssignment` and retried with backoff, and a malformed peer capsule ends the session |
| WG-04 | A new peer during a session takes effect without a reconnect or an event, restarts the silence timer, and leads to a reconnect when its handshake fails |
| WG-05 | A WireGuard session refused with 501, or with a status the contract doesn't list such as 503, reports `down` with `ProviderStatus` and retries with backoff, without opening a MASQUE session |
| WG-06 | A handshake that doesn't complete within `handshakeTimeout` leads to a reconnect with backoff, without opening a MASQUE session |
| WG-07 | The client sends its handshake initiation as soon as it has the peer, and a keepalive as soon as the handshake completes |
| WG-08 | The session ending takes the WireGuard tunnel down and leads to a reconnect, and a `SESSION_END` with reason 3 reports `down` and reconnects with backoff |
| WG-09 | No authenticated WireGuard packet from the provider for 75 seconds ends the session and leads to a reconnect |
| WG-10 | A healthy WireGuard tunnel with no capsules on its session stays up past the session's 30-second silence limit, and a dead HTTP/2 connection ends it |
| WG-11 | Packets from outside the prefix, or to destinations outside the routes, are dropped and counted, and received packets to addresses outside the prefix are dropped |
| WG-12 | A packet larger than 1280 bytes is answered with Packet Too Big |
| WG-13 | Network updates during a session apply without a reconnect, including routes added after the tunnel came up |
| WG-14 | The private key never appears in the SDK's output, at any log level |
| WG-15 | A client with no `tunnel` set uses MASQUE, a client set to `wireguard` never opens a MASQUE session, and configuration that mixes the two transports' fields is rejected |

## Open questions

1. **Path MTU.** WireGuard adds 80 bytes over IPv6 and 60 over IPv4, so a
   1280-byte inner packet needs a path MTU of 1360 bytes over IPv6. On a
   smaller path, large packets are lost without an error, while the
   handshake, which is small, still succeeds. A probe with a full-size packet
   before the client reports `up` would catch it.
2. **More than one endpoint.** The peer capsule names one endpoint. A
   provider reachable over both IPv4 and IPv6, or through several sites, may
   need to offer a list for the client to try in order.
3. **Implementation.** The SDK needs a userspace WireGuard implementation, a
   UDP socket next to its HTTP connections, and a test provider that speaks
   real WireGuard. Whether that fits the SDK's design is checked before this
   version is final.
