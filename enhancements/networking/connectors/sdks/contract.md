# Datum Connect SDK contract

**Status:** draft, contract version 0.4.

This document defines what the Datum Connect SDK does: the objects it
exposes, the client's states and how it moves between them, how it handles
credentials, and how a session with the provider behaves, whatever protocol
carries the tunnel. It describes behavior, not how the SDK achieves it. The
SDK conforms to this contract and proves it with the scenarios in
[Conformance](#conformance).

Each tunnel protocol, a **transport**, is defined in its own document under
[`transports/`](transports/). This version defines one:

| Transport | Document |
|-----------|----------|
| MASQUE CONNECT-IP over HTTP/3 and HTTP/2 | [transports/masque.md](transports/masque.md) |

One contract version covers this document and every transport document. A
change to any of them that an existing SDK release would fail is a new
version of the whole contract.

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are used as in
[RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119).

## Contents

- [Scope](#scope)
- [Changes from 0.3](#changes-from-03)
- [Changes from 0.2](#changes-from-02)
- [Changes from 0.1](#changes-from-01)
- [Object model](#object-model)
- [Client lifecycle](#client-lifecycle)
- [Credentials](#credentials)
- [Session](#session)
- [Packets](#packets)
- [Transports](#transports)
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

| Part | Where | What it covers |
|------|-------|----------------|
| Core | This document | The client, its states and events, reconnects, credentials |
| Session | This document | Signing in, the contract version, refusals, the assigned network, moves and how a session ends, for every transport |
| Packets | This document | The rules every transport applies to the packets it carries |
| Transports | [`transports/`](transports/) | How each protocol opens a session, carries packets and keeps them alive |
| Device modes | This document | Where packets come from and go to |

Configuring the host's network ([Applying the network](#applying-the-network))
is optional and platform-specific.

Out of scope for this version: transports other than MASQUE, a connection
profile fetched from Datum's API, IPv4, and DNS servers assigned by the
provider. A userspace mode is an [open question](#open-questions).

## Changes from 0.3

Version 0.4 is not compatible with 0.3, because a 0.3 SDK ends a working
tunnel when a move's new session refuses the credential. Nothing changes on
the wire (see [Contract version](#contract-version)). Version 0.4:

- asks the credential source for a credential on every [move](#moves), not
  only on every attempt, so a short-lived credential that expired since the
  attempt began isn't sent;
- makes a refused credential on a move's new session, or a source that fails
  to supply one, only fail the move while the old session is up. It still
  ends the tunnel when the old session has already ended, and a Connector key
  refused with 403 still ends the run with `Revoked`;
- lets a transport ask the core for each move's credential, and tells it
  whether the credential comes from a Connector key;
- has MASQUE try the next move back after the `Retry-After` delay of a 503,
  without doubling the wait;
- adds SESSION-14, bringing the total to 84 scenarios.

## Changes from 0.2

Version 0.3 is not compatible with 0.2, because a 0.2 SDK lacks the new
credential source. Nothing changes on the wire (see
[Contract version](#contract-version)). Version 0.3:

- adds the [Connector key](#connector-key) credential source, which signs a
  galactic `dck1` token with an Ed25519 key for every attempt;
- retries a Connector key refused with 401 until a propagation deadline, and
  revokes one refused with 403 at once (see
  [Refusals of a Connector key](#refusals-of-a-connector-key)). Every other
  source keeps the refetch-once rule;
- describes 401 as every refusal of a credential the provider didn't accept,
  not only an expired one;
- carries the HTTP status in the transport's `CredentialRefused` outcome, so
  the core can tell 401 from 403;
- adds CRED-07 to CRED-14, bringing the total to 83 scenarios.

## Changes from 0.1

Version 0.2 is not compatible with 0.1 (see
[Contract version](#contract-version)). The contract is still below version
1, so a new version may change any rule. Version 0.2:

- separates Datum Connect from MASQUE. Signing in, the contract version,
  refusals, capsules, the assigned network, network updates and the packet
  rules move into this document, and MASQUE moves to
  [transports/masque.md](transports/masque.md);
- defines the [transport interface](#transport-interface) between the
  client's core and a transport, and what a transport document has to
  define;
- adds the `galactic-client-id` request header, which lets the provider tell
  the client's own new session from another client's;
- adds the `SESSION_END` capsule. The provider says why it ended a session,
  and a replaced session ends the run with `Replaced` instead of
  reconnecting;
- defines [moves](#moves): when a move to a new session is complete, and what
  ends one;
- adds the 64 KiB capsule limit, and accepts every variable-length integer
  encoding;
- adds the Receive rule to the [packet rules](#packets), and counts dropped
  received packets in `dropped`;
- renames MASQUE's `transport` setting to `http`, gives MASQUE's keepalive and
  silence timers, makes an `h3Retry` of 0 turn the move back to HTTP/3 off,
  and gives the time HTTP/3 is skipped after it fails.

Conformance scenarios keep their 0.1 IDs, even where the rule they check moved
to another document.

## Object model

Names below are the contract's. The SDK may spell them to suit its API, but
keeps the meaning each object has here.

| Object | What it is |
|--------|------------|
| **Client** | Keeps one tunnel up. Owns the states, reconnects and credential refetches. |
| **Credential** | What the client authenticates a session with: a bearer token. |
| **Credential source** | Supplies a credential for every connection attempt and every move. |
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
| `transport` | The path within the transport, with values the transport document defines, such as `"h3"` and `"h2"` for MASQUE |
| `fallback` | True when the transport's preferred path failed, or was skipped, and this one was used instead. A client configured for one path only never reports a fallback |

### Stats

| Field | Meaning |
|-------|---------|
| `packetsOut`, `bytesOut` | Packets and bytes sent into the tunnel |
| `packetsIn`, `bytesIn` | Packets and bytes delivered to the device |
| `reconnects` | Tunnels that came up and later went down |
| `dropped` | Packets the client did not forward: device packets from outside the assigned prefix or to destinations outside the routes, and received packets to addresses outside the prefix, and packets a transport's own rules drop, such as MASQUE's hop limit |
| `path` | The path of the current or last tunnel |

Counters MUST NOT reset while the client exists.

### Errors

The SDK MUST let the caller tell these kinds apart, in whatever form is
idiomatic:

| Kind | Meaning | Client behavior |
|------|---------|-----------------|
| `CredentialRefused` | The provider refused the credential, with its HTTP status | Refetch once, then `Revoked` if refused again. A [Connector key](#refusals-of-a-connector-key) retries a 401 until a deadline and revokes on a 403 |
| `Revoked` | The credential stays refused, or a Connector key is refused for its VPC | Terminal |
| `Replaced` | Another client took over this connector | Terminal |
| `IncompatibleContract` | The provider doesn't support the contract version the SDK meets. Carries the versions the provider supports | Terminal |
| `NetworkChanged` | The client ended a tunnel because the host network changed | Reported with a `down` event, never terminal |
| `NoAssignment` | The provider admitted the session but assigned no address | Retried with backoff |
| `ProviderStatus` | The provider refused the session, with its HTTP status | See [Refusals](#refusals) |
| `InvalidConfig` | The configuration is incomplete or malformed | Reported when the client is created, never retried |

Every other failure is transient: the client retries it with backoff.

## Client lifecycle

### Creating a client

A client is created from its configuration (see
[Configuration](#configuration)), a credential source, and optionally a
backoff policy and a logger. Creating it MUST fail with `InvalidConfig` when a
required part is missing or malformed.

### States

| State | Meaning | Terminal |
|-------|---------|----------|
| `connecting` | An attempt is starting | No |
| `up` | Forwarding on the preferred path | No |
| `fallback` | Forwarding on a fallback path, such as MASQUE over HTTP/2 | No |
| `down` | Not forwarding; waiting to reconnect, or idle | No |
| `revoked` | The credential stays refused | Yes |
| `replaced` | Another client took over this connector | Yes |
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
   tunnel comes up, including when it [moves](#moves) to the preferred path
   within the same attempt;
5. when the tunnel ends, decides what follows:

| Outcome | Client action |
|---------|---------------|
| `Revoked`, `Replaced` or `IncompatibleContract` | Report the terminal state and end the run with that error |
| The host network changed | Report `down` with `NetworkChanged`, reset the backoff, reconnect at once |
| `CredentialRefused` before the tunnel came up, first time, from any source but a Connector key | Fetch the credential again. The same credential revokes. A different one is tried at once, without a backoff wait |
| `CredentialRefused` before the tunnel came up, with a refetched credential, from any source but a Connector key | Report `revoked` and end the run with `Revoked` |
| `CredentialRefused` from a Connector-key source: any 401 or 403 before the tunnel came up, or a 403 after it | As [Refusals of a Connector key](#refusals-of-a-connector-key) says |
| The provider ended the session because of its credential, or another session of this client took over | As [Ending a session](#ending-a-session) describes for reasons 2 and 3 |
| Anything else, including `CredentialRefused` after the tunnel came up, other than a Connector key's 403 | Report `down` with the error, wait out the backoff, reconnect |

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
cellular. The client then ends any tunnel that is running or being set up, any
[move](#moves) in progress, or any backoff wait, and reconnects at once,
without ending the run. Telling it never blocks, is safe from any thread, and
has no effect while the client is not running. Several changes reported
before the client acts count as one.

## Credentials

### Bearer token

A session authenticates with a bearer token, whatever its transport. Two
credentials are the same when their tokens are equal; that equality is how
the client tells a rotated credential from the one that was just refused.

### Sources

A credential source is asked for a credential on every attempt and on every
[move](#moves), so it can pick up a rotated one. Each new session a move opens
uses the credential the source returns then, so a short-lived credential that
expired since the attempt began isn't sent. The SDK MUST offer:

| Source | Behavior |
|--------|----------|
| Static | Always returns the same credential |
| File | Reads the file each time it is asked |
| Environment | Reads an environment variable each time it is asked |
| Callback | Asks application code, which may work asynchronously |
| Grant | Reads a [grant](#grant), from a file or an environment variable, each time it is asked |
| Connector key | Signs a new token with an Ed25519 key each time it is asked (see [Connector key](#connector-key)) |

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

### Connector key

A Connector key is an Ed25519 key pair that a platform resource authorizes
for one VPC. The client keeps the private key and, for every attempt and
every move, signs a short-lived token with it, instead of fetching a token that someone else
issued.

Galactic defines the token format, `dck1`, in
[Authorized keys](https://github.com/datum-cloud/galactic/blob/809909c3e84e7486467d13b90c5f3ad22061aad2/docs/edge/masque-authority.md#authorized-keys),
and its code carries a
[test vector](https://github.com/datum-cloud/galactic/blob/809909c3e84e7486467d13b90c5f3ad22061aad2/internal/edge/masque/authority/keytoken_test.go)
for clients. This contract does not restate the format. The SDK builds
tokens as galactic defines them, and a change to the format is galactic's
to make.

The source takes these inputs:

| Input | Meaning |
|-------|---------|
| `seed` | Required. The key's 32-byte Ed25519 private key seed, as in [RFC 8032](https://datatracker.ietf.org/doc/html/rfc8032) |
| `keyId` | Required. The key's ID: the lowercase hex of its 32-byte public key, which the token carries as `key`. The SDK checks it against the seed, so a seed for another key is caught when the client is created |
| `vpc` | Required. The VPC the key is authorized for, as `namespace/name` |
| `propagation` | How long a 401 is retried before the key counts as revoked. Default 30 seconds (see [Refusals of a Connector key](#refusals-of-a-connector-key)) |

Creating a client with a Connector-key source fails with `InvalidConfig`
when the seed is not 32 bytes, `keyId` is not the lowercase hex of the
seed's public key, the source's `vpc` differs from the client's
[`vpc`](#configuration), the host of the client's `authority` is an IP
address, or `propagation` is not positive.

For every attempt and every move, also on a refetch, the source returns a
new token whose members are:

| Member | Value |
|--------|-------|
| `key` | `keyId` |
| `vpc` | The source's `vpc` |
| `aud` | The host of the client's `authority`, lowercase, without a port. Never `endpoint` or `serverName` |
| `iat` | The current time, in Unix seconds |
| `exp` | Later than `iat`, and at most 300 seconds after it |
| `nonce` | At least 16 bytes from a cryptographically secure random generator, new for each token |

Because every token is new, two tokens from this source are never the same
credential (CRED-01). A refetch after a refusal always returns a different
credential, so CORE-09 never applies to this source.

The authority and the VPC come from the client's configuration, as for every
other source. Publishing them on the platform resource that authorizes the
key, so an SDK can be configured from that resource, is an
[open question](#open-questions).

The SDK MUST NOT log the seed, or a token the source signed.

#### Refusals of a Connector key

A Connector-key source does not follow the refetch-once rule of
[Running](#running). Galactic answers 401 for a key it doesn't know yet, and
it learns of a newly authorized key only when it next syncs authorized keys,
which it does every 2 seconds. A 401 can therefore mean "not yet" rather than
"never". The default `propagation`, 30 seconds, is 15 times that interval,
which leaves room for the platform to write the authorization before galactic
syncs it.

| Refusal | Client action |
|---------|---------------|
| 401 before the tunnel came up, before the deadline | Report `down` with `CredentialRefused`, wait as below, and try again with a new token |
| 401 before the tunnel came up, at or after the deadline | Report `revoked` and end the run with `Revoked` |
| 403, on the attempt's session or on a move's new session | Report `revoked` and end the run with `Revoked`, without trying again |

The deadline:

- **Opens** at the first 401 of an attempt's session since the client
  started or since a tunnel last came up, and is `propagation` after that
  401. A 401 on a move's new session doesn't open it. A tunnel that comes up closes
  it, so a later 401 gets a full `propagation` again.
- **Paces the retries.** The wait after the first 401 is 1 second, and it
  doubles after each further 401, up to 8 seconds. No wait ends after the
  deadline: the last one is cut short, so the client always tries once at
  the deadline. With the default, the client tries about 1, 3, 7, 15, 23 and
  30 seconds after the first 401.
- **Stays put** when anything else happens before it. Other failures follow
  their own rules and [backoff](#backoff). A network change cuts a wait
  short, as it does any backoff wait, and reconnects at once. Neither moves
  the deadline.

Galactic answers 403 to a key token when the key is authorized, but for
another VPC. A new token can't fix that, so the client stops at once. The
client can't tell this 403 from others, so it treats every 403 of a key token
as final.

A 401 on a move's new session follows [Moves](#moves) as for every source:
while the old session is up, it only fails the move. When the old session has
already ended, the client reports `down`, waits out the backoff and
reconnects. When the provider ends a session with reason 2, for example
because the key's authorization was disabled or deleted, the client acts as
[Ending a session](#ending-a-session) says. In both cases a 401 on the next
attempt opens the deadline, so a key that stays refused ends in `revoked`
once the deadline passes.

## Session

Every tunnel runs inside a session: one HTTP Extended CONNECT request, using
the Capsule Protocol, that signs in, states the contract version, and stays open for as long as the
tunnel runs. On it the provider assigns the network, updates it, and says why
it ends the session. The tunnel ends when its session ends, except during a
[move](#moves).

The transport document says which protocol the request names, which HTTP
versions it uses, and whether packets travel on the session itself.

### Configuration

| Field | Meaning |
|-------|---------|
| `authority` | Required. The provider's authority, sent exactly as the provider expects it |
| `vpc` | Required. The VPC to join, as `namespace/name` |
| `endpoint` | Where to connect, when it differs from `authority` |
| `serverName` | The TLS server name to verify, when it differs from the authority's host |
| `rootCAs` | Certificates that verify the provider, when not the system's |

Each transport document adds its own fields.

The SDK MAY offer a way to skip certificate verification for testing. It
SHOULD make that hard to enable by accident.

The client uses TLS 1.3 or later and verifies the provider's certificate.

### The request

Every session request carries:

| Field | Value |
|-------|-------|
| `:method` | `CONNECT` |
| `:protocol` | Defined by the transport |
| `:scheme` | `https` |
| `:authority` | `authority` |
| `:path` | Defined by the transport |
| `capsule-protocol` | `?1` |
| `authorization` | `Bearer <token>` |
| `galactic-vpc` | `vpc` |
| `galactic-contract-version` | The contract version the SDK meets, such as `0.4` |
| `galactic-client-id` | A random identifier for this client: 16 random bytes in unpadded base64url, 22 characters. The client generates it when it is created and sends the same one on every session, so a new client gets a new one |
| `galactic-sdk-version` | Optional. The SDK's build version, for diagnostics |

The client fails the attempt when the provider does not support Extended
CONNECT, or anything else the transport requires of it.

### Contract version

The client MUST send `galactic-contract-version` on every request. It is the
same version the SDK reports at run time.

The provider supports a set of contract versions and admits a request whose
version has the same major version as one of them. While the contract is at
version 0, each minor version counts as a major version: `0.1` and `0.2` are
not compatible. A request without a version, or with one the provider doesn't
support, is refused as described in [Refusals](#refusals).

While clients meeting `0.1` remain, the provider SHOULD support both versions,
and sends `SESSION_END` only on sessions whose request carried `0.2` or
later. A
provider that drops `0.1` refuses those clients as described above, and they
stop in `incompatible`. It SHOULD drop `0.1` only once its count of sessions
by contract version shows no `0.1` clients remain.

A `0.1` client sends no `galactic-client-id`, so when a `0.1` and a `0.2`
client share a connector, each takeover ends the other's session with reason
1. The `0.2` client stops as `Replaced`; the `0.1` client, which receives no
`SESSION_END`, reconnects as it did under `0.1`. This is intended: two clients
on one connector is a misconfiguration, and the `0.2` client stops rather than
fight for it.

Versions `0.3` and `0.4` change nothing on the wire: their requests,
capsules and refusals are those of `0.2`. A provider that supports `0.2` can
add `0.3` and `0.4` with no other change, and SHOULD support each version
while clients meeting it remain.

`galactic-sdk-version` names the SDK build, such as a release tag, so the
provider can count and diagnose sessions by build. The SDK SHOULD send it. The
provider MUST NOT refuse a request because it is missing or because of its
value: compatibility is decided by the contract version alone.

### Refusals

| Provider response | Meaning | Client action |
|-------------------|---------|---------------|
| 401 | The provider didn't accept the credential: it is unknown, malformed, badly signed, expired, or meant for another provider. For a [Connector key](#connector-key), it may also be a key the provider doesn't know yet | `CredentialRefused`. End the attempt without trying another path |
| 403 | The credential was rotated, disabled or retired, or the VPC doesn't match | `CredentialRefused`. End the attempt without trying another path |
| 400 with a `galactic-contract-versions` header | The provider doesn't support the request's contract version. The header lists the versions it supports, comma-separated | `IncompatibleContract`, carrying the supported versions, without trying another path |
| 400 without that header, 404, 421 | A configuration problem | `ProviderStatus`. End the attempt without trying another path |
| Any other refusal, or a connection failure | | As the transport document says: try its next path when it has one and is allowed to. Otherwise end the attempt: a refusal as `ProviderStatus`, a connection failure as a transient failure |

A `CredentialRefused` then follows [Running](#running): the client refetches
the credential once for most sources, and follows
[Refusals of a Connector key](#refusals-of-a-connector-key) for a key. A
refusal of a move's new session follows [Moves](#moves) instead.

A transport document may add rows, such as a status that sends the client to
its next path.

### Capsules

Sessions use the Capsule Protocol of
[RFC 9297](https://datatracker.ietf.org/doc/rfc9297/):

- A capsule's type and length are variable-length integers, in any of their
  encodings. The client accepts capsules up to 64 KiB; a longer one is
  malformed.
- The client ignores capsule types it doesn't know.
- A malformed capsule ends the session, and the client reconnects with
  backoff.

Datum's own capsule types are larger than `0x3fffffff`, so they are sent as
8-byte variable-length integers. This version defines one:

| Capsule | Type |
|---------|------|
| `SESSION_END` | `0x67616c02` |

For example, a `SESSION_END` with reason 1 is the bytes
`c0 00 00 00 67 61 6c 02 01 01`: the type, a length of 1, and the reason.

### The assigned network

Once the provider admits the session:

1. It assigns the client a prefix with an `ADDRESS_ASSIGN` capsule
   ([RFC 9484](https://datatracker.ietf.org/doc/rfc9484/)). The client uses
   the first IPv6 prefix and ignores IPv4 ones. No IPv6 prefix within a
   bounded wait is `NoAssignment`.
2. It advertises the reachable destinations with a `ROUTE_ADVERTISEMENT`
   capsule (RFC 9484). The client waits briefly for it; a network without
   routes is valid.
3. The client turns each advertised IPv6 range into the smallest set of
   prefixes that covers it exactly, and ignores IPv4 ranges. It drops the IP
   protocol of each range: a route table can't express it, and the provider
   enforces it.
4. The network's `address` is the first address after the prefix's own, and
   its `mtu` is 1280.

For example, an assignment of `2001:db8:1::/96` gives the address
`2001:db8:1::1`, and a range from `2001:db8:ff::` to
`2001:db8:ff:ffff:ffff:ffff:ffff:ffff` gives the route `2001:db8:ff::/48`.

### Network updates

The provider may send `ADDRESS_ASSIGN` and `ROUTE_ADVERTISEMENT` capsules
again during a session. The client builds the network from them by the same
rules and, when the result differs from the current network:

- reports its current state again, `up` or `fallback`, with the new network,
  without a reconnect;
- updates the network snapshot, and applies the [packet rules](#packets) to
  the new network at once.

An update that assigns no IPv6 prefix ends the session, and the client
reconnects.

### Keeping a session alive

The transport document says how the client keeps an idle session alive and
how long the provider may stay silent before the client ends the session.

### Moves

A transport may move a live tunnel to a new session within the same attempt,
as MASQUE moves from HTTP/2 back to HTTP/3. A move starts when the client
opens the new session, alongside the old one. Because both sessions carry the
same `galactic-client-id`, the provider admits the new one and ends the old
one with reason 3 (see [Ending a session](#ending-a-session)).

A move:

1. **Completes** when the new session has delivered its network: the
   assignment and the brief wait for routes, as on a new attempt. The client
   then forwards on the new session only, closes the old one, and reports
   `up` or `fallback` on the new path. If the new network differs from the
   old one, the event carries the new network and the packet rules switch to
   it at once.
2. **Fails** when the credential source fails to supply a credential for
   it, or when the new session is refused, assigns no IPv6 prefix, or ends
   before it completes other than with reason 1 or 2. The client closes the
   new session and keeps the old one if it is still up. A failed move never
   ends the run by itself: a refused contract version, a refused credential,
   `NoAssignment` or `ProviderStatus` on the new session only fails the move.
   The client keeps forwarding on the old session, and waits before the next
   move as the transport document says. There are two exceptions:
   - When the old session has already ended, a refused credential ends the
     tunnel as `CredentialRefused` after the tunnel came up: the client
     reports `down`, waits out the backoff, and reconnects with the
     credential the source then returns.
   - A Connector key refused with 403 ends the run with `Revoked`, as
     [Refusals of a Connector key](#refusals-of-a-connector-key) says.
3. **Is cancelled** by a network change, which ends both sessions and
   reconnects at once.

Until a move completes, the client forwards on whichever of the two sessions
is up. How the old session ends decides what follows:

| Old session ends with | Client action |
|-----------------------|---------------|
| Reason 1 | `Replaced`, as below |
| Reason 2 | The move is abandoned: the client closes the new session and acts on reason 2 as [Ending a session](#ending-a-session) says |
| Reason 3, reason 0, an unknown reason, no `SESSION_END`, or a reset | The move goes on. When it fails, or doesn't complete within 5 seconds of the old session's end, the client reports `down` and reconnects with backoff |

Reasons 1 and 2 mean the same on either session of a move. A session that
ends with reason 1 ends the run with `Replaced`, during a move or not. A new
session that ends with reason 2 before the move completes abandons the move
as the old session's reason 2 does: the client closes the old session and
acts on reason 2.

### Ending a session

The provider keeps one session per connector. When it admits a new session,
it ends the old one: with reason 3 when both carry the same
`galactic-client-id`, and with reason 1 when they don't.

Before it ends a session on purpose, the provider sends a `SESSION_END`
capsule and then closes the request stream cleanly. It never resets the
stream after sending one. The capsule's value starts with one
variable-length integer, the reason. Bytes after it are ignored, so a later
version can add fields.

| Reason | Meaning | Client action |
|--------|---------|---------------|
| 0, or one the client doesn't know | No reason given | Report `down`, reconnect with backoff |
| 1 | Another client took over this connector | Report `replaced` and end the run with `Replaced` |
| 2 | The credential expired or was retired | Report `down` with `CredentialRefused` and fetch the credential again. When the session had reached `up` and the credential is a different one, reconnect at once; otherwise reconnect after the backoff wait. The [refusal rules](#refusals) then apply to the new attempt |
| 3 | A newer session of this client took over | During a [move](#moves), part of the move. Otherwise report `down` and reconnect with backoff |

A session that ends without a `SESSION_END` capsule, or with an empty one, ends
with no reason given. So does a session whose capsule was lost because the
stream was reset.

## Packets

Every transport applies these rules to the packets it carries:

- **Source.** The client sends only IPv6 packets whose source is inside the
  assigned prefix, and counts the rest as `dropped`.
- **Destination.** The client sends only packets whose destination is inside
  one of the network's routes, and counts the rest as `dropped`.
- **Too big.** A packet larger than the path can carry is not sent. The
  client answers it with an ICMPv6 Packet Too Big, reporting an MTU of 1280,
  delivered back to the device.
- **Receive.** The client delivers to the device only IPv6 packets whose
  destination is inside the assigned prefix, and counts the rest as
  `dropped`.

Dropping a packet never ends the session. A transport document may add rules,
such as MASQUE's hop-limit rule.

## Transports

A transport carries the tunnel for one attempt. The client's core (its
states, events, backoff, credential refetches and terminal states) and a
transport meet at the [transport interface](#transport-interface). Every SDK
separates the two this way, and each transport document says how its
protocol meets the interface.

The interface is part of the contract, not a public API. Applications never
implement or call it, and an SDK need not expose it.

### Transport interface

**Run.** The core starts one run of the transport for each attempt, and gives
it:

| Input | Meaning |
|-------|---------|
| Configuration | The [common fields](#configuration) and the transport's own |
| Credential | The bearer token for this attempt, and whether its source is a [Connector key](#connector-key) |
| Client ID | The client's `galactic-client-id` |
| Device | Where packets come from and go to |

A run lasts until its tunnel ends. The core can stop a run at any time, when
the caller stops the client or the host network changes. A stopped run ends
promptly with `Stopped` and makes no other report.

**Reports.** While it runs, the transport reports to the core:

| Report | When | What the core does |
|--------|------|--------------------|
| `up(network, path)` | Each time the tunnel comes up: the first time, after a [network update](#network-updates), and after a completed [move](#moves) | Reports `up` or `fallback` with the network and path, and updates the snapshot. The first `up` of an attempt starts the stable window |
| `sent(bytes)`, `received(bytes)`, `dropped()` | For each packet | Updates the counters |

A transport reports `up` only once the session has delivered its network.
Reports after the run has ended are ignored.

**Credentials for a move.** Before it opens a [move](#moves)'s new session,
the transport asks the core for a credential. The core asks the source, as
[Sources](#sources) says, and returns the credential or the source's failure.
A failure fails the move.

**Outcome.** A run ends with exactly one outcome:

| Outcome | When |
|---------|------|
| `Stopped` | The core stopped the run |
| `CredentialRefused(status)` | The provider refused the credential with 401 or 403 on the attempt's session. On a move's new session, it refused the credential with 401 or 403 after the old session ended, or a Connector key's with 403 |
| `IncompatibleContract(versions)` | The provider refused the contract version |
| `NoAssignment` | The attempt's session delivered no address, or anything else the transport needs before `up` |
| `ProviderStatus(status)` | Any other refusal that ends the attempt, on its last path |
| `SessionEnded(reason)` | The provider ended the session with a `SESSION_END` that [Moves](#moves) doesn't treat as part of a move |
| `Transient(error)` | Every other failure: a connection that failed or went silent, a malformed capsule, a failed move, a device that failed |

Refusals and failures of a move's new session end the run only as
[Moves](#moves) says: a refused credential ends it with `CredentialRefused`
when the old session has already ended, and a Connector key's 403 always
does. Everything else fails the move and keeps the run going.

The core turns the outcome into the client's next step, as
[Running](#running) and [Ending a session](#ending-a-session) say. A device
failure is transient: the core reports `down` with the device's error, waits
out the backoff, and reconnects. It knows
whether the attempt reached `up`, so the transport doesn't report that.

**What a transport does, and doesn't.** Within a run, a transport tries its
own paths in order, falls back, and moves between them. It may remember what
it learned across runs, such as a path to skip for a while. A transport never
fetches a credential from the source, waits out the backoff, retries a failed run, or decides
a terminal state: those belong to the core.

A transport reads from and writes to the device only during a run. When a run
has ended, so has its device I/O. A packet it read but didn't send SHOULD
reach the next run, as [Devices](#devices) says.

### What a transport document defines

A transport's session is an HTTP Extended CONNECT request that uses the
Capsule Protocol and follows [Session](#session). A transport document
defines, for its protocol:

- its configuration fields, their defaults, and which values are
  `InvalidConfig`;
- the `:protocol` and `:path` of its session request, and the HTTP versions
  it uses;
- how packets travel: on the session, or on a separate channel the session
  sets up;
- its paths, the `Path.transport` value of each, which one is preferred, and
  when the client falls back or [moves](#moves) between them;
- any rows it adds to [Refusals](#refusals), and any capsules it adds;
- how it keeps a session alive and when it treats the provider as silent,
  and how a test shortens those timers;
- any packet rules it adds to [Packets](#packets);
- how it meets the [transport interface](#transport-interface): when it
  reports `up`, and which outcome each way its run can end produces;
- its conformance scenarios.

A transport document MUST NOT change a rule in this document.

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
credentials, grants, Connector-key seeds or authorization headers, at any
level.

## Conformance

The SDK conforms when it passes every scenario in this document and in each
transport document it implements. The Core, Credentials and Devices scenarios
MAY run against a scripted transport that meets the
[transport interface](#transport-interface). The Session scenarios, and each
transport's own, run against the real transport. The move scenarios
(SESSION-01's move clause, SESSION-04 to SESSION-07, SESSION-10 to
SESSION-14 and CRED-11's move clause) apply only to a transport that moves. The test provider can:

- accept a configured token and VPC, and refuse others;
- assign a configured prefix and advertise configured routes, and send a new
  assignment or new routes during a session;
- answer the packets a client sends;
- rotate its token, so open sessions stay and new ones need the new token;
- end the open session, with or without a `SESSION_END` reason, and with a
  clean close or a reset;
- end the old session when a new one for the same connector is admitted;
- report which paths it admitted, in order;
- support a configured set of contract versions, and report the version
  headers each request carried;
- verify Connector-key tokens as galactic does, for a configured public key,
  VPC and host, and refuse a known key with 401 until a configured time, or
  with 403, and report when each attempt arrived.

Each transport document lists what else its test provider can do.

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
| CRED-07 | A Connector-key source signs a token for every attempt that galactic's rules accept, with `aud` from the host of `authority` even when `endpoint` or `serverName` differs, `exp` at most 300 seconds after `iat`, and a new nonce each time; galactic's test vector signs byte for byte |
| CRED-08 | Creating a client with a Connector-key source fails with `InvalidConfig` for a seed that is not 32 bytes, a `keyId` that doesn't match the seed, a source VPC that differs from the client's, an IP-address authority, or a `propagation` that is not positive |
| CRED-09 | A Connector key refused with 401 reports `down` with `CredentialRefused`, retries with a new token after waits of 1, 2, 4 and 8 seconds, and reports `up` when the provider accepts it before the deadline |
| CRED-10 | A Connector key still refused with 401 at the deadline is tried once at the deadline, then reports `revoked` and ends the run with `Revoked`, for the default deadline and a configured one |
| CRED-11 | A Connector key refused with 403, on the attempt's session or on a move's new session, reports `revoked` and ends the run with `Revoked` without another attempt |
| CRED-12 | A network change during a Connector key's retry wait reconnects at once and doesn't move the deadline |
| CRED-13 | A tunnel that comes up closes the deadline: a 401 after a later reconnect gets a full `propagation` again |
| CRED-14 | The SDK never logs a Connector-key seed or a token it signed |

### Session

| ID | Scenario |
|----|----------|
| SESSION-01 | A session ended with reason 1 reports `replaced` and ends the run with `Replaced`, also when it is either session of a move |
| SESSION-02 | A session ended with reason 2 reports `down` with `CredentialRefused` and fetches the credential again: after `up`, a different credential reconnects at once; the same credential, or a session that never reached `up`, waits out the backoff |
| SESSION-03 | A session ended with reason 0, an unknown reason, an empty `SESSION_END`, no `SESSION_END`, or a reset reports `down` and reconnects with backoff, and bytes after the reason are ignored |
| SESSION-04 | During a move, the old session's end with reason 3 neither ends the run nor reconnects when the move completes, including on a tunnel that carries no packets |
| SESSION-05 | A move whose new session fails, or doesn't complete within 5 seconds of the old session's end, reconnects with backoff |
| SESSION-06 | A move that completes with a different network reports it, and the packet rules switch to it at once |
| SESSION-07 | A network change during a move ends both sessions and reconnects at once |
| SESSION-08 | Every session of a client carries the same `galactic-client-id`, and a new client sends a different one |
| SESSION-09 | A session ended with reason 3 outside a move reports `down` and reconnects with backoff |
| SESSION-10 | During a move, the old session ending with reason 0, with no `SESSION_END`, or with a reset doesn't reconnect when the move completes within 5 seconds |
| SESSION-11 | During a move, the old session ending with reason 2 abandons the move and acts as reason 2 |
| SESSION-12 | A move whose new session is refused with a contract version, a 404, a 401, or a 403 of any source but a Connector key, or assigns no IPv6 prefix, or whose source fails to supply a credential, keeps the old session and the run without a reconnect. A move whose new session refuses the credential after the old session ended reports `down` with `CredentialRefused` and reconnects after the backoff |
| SESSION-13 | During a move, the new session ending with reason 2 before the move completes closes the old session and acts as reason 2 |
| SESSION-14 | Every move asks the credential source for a credential, and its new session carries the one the source returns then, not the attempt's |

### Devices

| ID | Scenario |
|----|----------|
| DEV-01 | Packets read during a reconnect reach the next tunnel |
| DEV-02 | A device failure ends the attempt, reports `down` with the device's error, and reconnects with backoff |
| DEV-03 | Stopping the client leaves the device open |

## Open questions

These need a decision before the contract reaches version 1:

1. **Userspace mode.** Server applications usually can't create a virtual
   interface. Reaching the gVPC through connections the SDK opens and accepts
   on the application's behalf needs its own part of the contract.
2. **Configuring a Connector key from the platform.** A
   [Connector key](#connector-key) takes its authority and VPC from the
   client's configuration. The platform resource that authorizes the key
   could publish both, so an SDK can be configured from that resource alone.
   That needs the resource to be defined first.
