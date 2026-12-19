# Datum Connect SDK contract: MASQUE transport

**Status:** draft, part of contract version 0.3.

This document defines the MASQUE transport of the
[Datum Connect SDK contract](../contract.md). The client speaks CONNECT-IP
([RFC 9484](https://datatracker.ietf.org/doc/rfc9484/)) to the provider over
HTTP/3 ([RFC 9220](https://datatracker.ietf.org/doc/rfc9220/) Extended
CONNECT, with HTTP Datagrams from
[RFC 9297](https://datatracker.ietf.org/doc/rfc9297/)) and, as a fallback,
over HTTP/2 ([RFC 8441](https://datatracker.ietf.org/doc/rfc8441/) Extended
CONNECT, with DATAGRAM capsules).

Everything the contract defines for every transport applies here: the
session, refusals, the assigned network, moves, how a session ends, and the
packet rules. This document adds what is specific to MASQUE.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in
[RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119).

## Contents

- [Configuration](#configuration)
- [The session](#the-session)
- [Paths](#paths)
- [Keeping a session alive](#keeping-a-session-alive)
- [Packets](#packets)
- [Fallback and moving back to HTTP/3](#fallback-and-moving-back-to-http3)
- [The transport interface](#the-transport-interface)
- [Conformance](#conformance)

## Configuration

These fields add to the contract's
[Configuration](../contract.md#configuration):

| Field | Meaning |
|-------|---------|
| `http` | `auto` (the default) tries HTTP/3 and falls back to HTTP/2; `h3` or `h2` use one HTTP version only |
| `h3Retry` | How long a tunnel on HTTP/2 waits before trying to move back to HTTP/3. 30 seconds by default; 0 turns the move back off |

An unknown `http` value, or a negative `h3Retry`, is `InvalidConfig`.

## The session

The session is the CONNECT-IP request itself, and the tunnel's packets travel
on it. The request carries the contract's
[common fields](../contract.md#the-request), with:

| Field | Value |
|-------|-------|
| `:protocol` | `connect-ip` |
| `:path` | `/.well-known/masque/ip/*/*/` |

Over HTTP/3, the client fails the attempt when the provider doesn't enable
Extended CONNECT and HTTP Datagrams in its settings. Over HTTP/2, it fails
when the provider doesn't enable Extended CONNECT.

## Paths

| Path | `Path.transport` | Preferred |
|------|------------------|-----------|
| CONNECT-IP over HTTP/3 | `"h3"` | Yes |
| CONNECT-IP over HTTP/2 | `"h2"` | No: a fallback when `http` is `auto` |

A client with `http` set to `h2` is on its only path, so it reports `up`, not
`fallback`.

MASQUE adds one row to the contract's
[Refusals](../contract.md#refusals):

| Provider response | Meaning | Client action |
|-------------------|---------|---------------|
| 503 over HTTP/3 | The provider refuses HTTP/3 on this path | Fall back to HTTP/2 when `http` is `auto`, otherwise end the attempt |

Any other refusal or connection failure over HTTP/3 also falls back to
HTTP/2 when `http` is `auto`. The refusals the contract says end the attempt
without trying another path (401, 403, 400, 404 and 421) never fall back.

## Keeping a session alive

- Over HTTP/3, the client sends a QUIC keepalive after 10 seconds without
  other traffic.
- Over HTTP/2, the client sends an HTTP/2 PING after 10 seconds without other
  traffic.
- On either, when the client has received nothing from the provider for 30
  seconds, it ends the session and reconnects. Any packet or frame from the
  provider counts, acknowledgements included.

The SDK MUST let the conformance suite shorten these timers, and SHOULD keep
that out of its public API.

## Packets

- **Context.** IP packets travel as HTTP Datagrams on context ID 0, or over
  HTTP/2 as DATAGRAM capsules for context ID 0. The client drops datagrams on
  any other context, such as the provider's MTU probes.
- **Hop limit.** As RFC 9484 section 4.3 requires, the client decrements each
  packet's hop limit, and drops and counts a packet whose hop limit would
  reach zero. Datagrams on other contexts are not packets and are not
  counted.

The contract's [packet rules](../contract.md#packets) apply on both HTTP
versions.

## Fallback and moving back to HTTP/3

With `http` set to `auto`:

1. Each attempt tries HTTP/3 first, then HTTP/2. After HTTP/3 fails, the
   client skips it, across reconnects, and goes straight to HTTP/2. It skips
   HTTP/3 for the current wait between moves back, or for 30 seconds when
   `h3Retry` is 0. A network change ends the skip.
2. The wait between moves back starts at `h3Retry`, and counts from when the
   tunnel comes up on HTTP/2. After it, the tunnel tries HTTP/3 again as a
   [move](../contract.md#moves): it opens an HTTP/3 session alongside the
   running HTTP/2 one.
3. When the move completes, the client reports `up` on HTTP/3, and the wait
   goes back to `h3Retry`.
4. When the move fails, the client stays on HTTP/2 and doubles the wait, up
   to 15 minutes or `h3Retry` if that is longer, before trying again. That
   includes a move whose credential is refused, or whose source fails to
   supply one, while the HTTP/2 session is up. A move refused with 503 and a
   `Retry-After` header doesn't double the wait: the client tries again
   after the `Retry-After` delay, or after the longest wait if that is
   shorter. A network change resets the wait to `h3Retry`. A move whose
   credential is refused after the HTTP/2 session ended ends the tunnel, as
   the contract's [Moves](../contract.md#moves) says.

With `http` set to `h3` or `h2`, or `h3Retry` set to 0, the client never
moves between HTTP versions.

## The transport interface

How MASQUE meets the contract's
[transport interface](../contract.md#transport-interface):

- **Run.** A run opens a CONNECT-IP session on HTTP/3, or on HTTP/2 when
  HTTP/3 fails or is being skipped, as
  [Fallback and moving back to HTTP/3](#fallback-and-moving-back-to-http3)
  says. Falling back and moving back happen inside the run.
- **Up.** The run reports `up` with path `h3` or `h2` once the session has
  delivered its network, again after each network update, and again after a
  move back to HTTP/3 completes.
- **Across runs.** The transport remembers that HTTP/3 is being skipped, and
  the current wait between moves back.

| Way the run ends | Outcome |
|------------------|---------|
| The core stopped the run | `Stopped` |
| 401 or 403 on the attempt's session. On a move's new session, 401 or 403 after the HTTP/2 session ended, or a Connector key's 403 | `CredentialRefused(status)` |
| 400 with `galactic-contract-versions` on the attempt's session | `IncompatibleContract(versions)` |
| No IPv6 prefix within the wait on the attempt's session, or a network update with none | `NoAssignment` |
| 400 without that header, 404 or 421 on the attempt's session; any other refusal on the last path, which is HTTP/2, or HTTP/3 when `http` is `h3` | `ProviderStatus(status)` |
| A `SESSION_END` outside a move; during a move, one with reason 1 on either session, or with reason 2 on the old session or on the new one before the move completes | `SessionEnded(reason)` |
| A failed connection on the last path, 30 seconds of silence, a malformed capsule, the session ending without a `SESSION_END` outside a move, a move that failed or didn't complete within 5 seconds after the old session ended, or a device that failed | `Transient(error)` |

On a move's new session, while the HTTP/2 session is up, every refusal but
a Connector key's 403 fails the move and keeps the run on HTTP/2, as the
contract's [Moves](../contract.md#moves) says. So does a credential source
that fails to supply a credential for the move.

## Conformance

Besides what the contract's test provider can do, the MASQUE test provider
serves CONNECT-IP over HTTP/3 and HTTP/2, and can leave HTTP/3 unanswered or
refuse it with a given status.

| ID | Scenario |
|----|----------|
| MASQUE-01 | Configuration without `authority` or `vpc` is rejected |
| MASQUE-02 | The client is assigned its network and forwards packets both ways over HTTP/3 |
| MASQUE-03 | Over HTTP/2, the same |
| MASQUE-04 | Refusals map to errors as in the contract's [Refusals](../contract.md#refusals) and [Paths](#paths): 401, 403, 400, 404 and 421 over HTTP/3 never try HTTP/2, and any other refusal over HTTP/2, or over HTTP/3 with `http` set to `h3`, reports `down` with `ProviderStatus` |
| MASQUE-05 | HTTP/3 unanswered or refused with 503 falls back to HTTP/2 and reports `fallback` |
| MASQUE-06 | A reconnect while HTTP/3 is being skipped goes straight to HTTP/2, also when `h3Retry` is 0, and a network change ends the skip |
| MASQUE-07 | A tunnel on HTTP/2 moves back to HTTP/3 without a reconnect, and keeps its network when the provider assigns the same one |
| MASQUE-08 | A failed move back keeps HTTP/2 and doubles the wait before the next try, and a completed move resets it to `h3Retry`. A move back refused with 503 and a `Retry-After` tries again after that delay, or after the longest wait if that is shorter, and leaves the wait as it was |
| MASQUE-09 | No move back when `http` is `h3` or `h2`, or `h3Retry` is 0 |
| MASQUE-10 | A move back whose credential is refused, or whose source fails to supply one, while HTTP/2 is up keeps HTTP/2 and the run and doubles the wait. One refused after HTTP/2 ended reconnects after the backoff with the credential the source then returns |
| MASQUE-11 | The provider ending HTTP/2 with reason 3 during a successful move loses no tunnel |
| MASQUE-12 | The provider ending HTTP/2 when the move fails leads to a reconnect with backoff |
| MASQUE-13 | The provider ending the session without a `SESSION_END`, over HTTP/3 or HTTP/2, leads to a reconnect with backoff |
| MASQUE-14 | An idle session stays up, and a provider that stops answering at the transport level for 30 seconds ends it, over HTTP/3 and HTTP/2 |
| MASQUE-15 | The hop limit is decremented, and a packet that would reach zero is dropped and counted |
| MASQUE-16 | A packet too large for the path is answered with Packet Too Big |
| MASQUE-17 | Device packets with a source outside the prefix are dropped and counted |
| MASQUE-18 | A malformed capsule, including one longer than 64 KiB, ends the session |
| MASQUE-19 | The network is built from the assignment and routes as specified |
| MASQUE-20 | New routes during a session are reported with the current state, without a reconnect |
| MASQUE-21 | A new assignment during a session changes the address, and one with no IPv6 prefix leads to a reconnect |
| MASQUE-22 | Packets to destinations outside the routes are dropped and counted, over HTTP/3 and HTTP/2 |
| MASQUE-23 | Every request carries the contract version the SDK reports at run time, over HTTP/3 and HTTP/2 |
| MASQUE-24 | A client that sends no SDK build version, with a supported contract version, is admitted and reports `up` |
| MASQUE-25 | A refused contract version reports `incompatible` and ends the run with `IncompatibleContract`, carrying the provider's supported versions, without trying HTTP/2 or retrying |
| MASQUE-26 | Received packets to addresses outside the assigned prefix are dropped and counted, over HTTP/3 and HTTP/2 |
| MASQUE-27 | A session that assigns no IPv6 prefix within the wait reports `down` with `NoAssignment` and retries with backoff |
