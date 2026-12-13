# Bazarish

Bazarish is a messenger whose architectural root is full resistance to protocol
blocking and to deanonymization of servers and users. All communication is
end-to-end encrypted. Any possibility of collecting metadata about a user and
their contacts is treated as a critical bug requiring architectural rework.
Supported features: direct (1-1) messages, groups and channels, audio calls and attachments of any
type. The server-side principle is minimum code, minimum dependencies, simple
deployment on any server.

This repository is the **canonical protocol specification** that every
component implements.

## Specification

- [Architecture](Architecture.md) - components, topology, trust boundaries, key decisions
- [Identity](Identity.md) - keys, UIDs, certificates, contact card, algorithms
- [Contacts](Contacts.md) - contact admission via delivery passes
- [Messages](Messages.md) - delivery class vs content type; the content-type registry
- [Bots](Bots.md) - bots as ordinary identities; commands, inline keyboards, callbacks
- [Groups](Groups.md) - groups and channels as a relaying bot; the `group` block, names, roles, reactions
- [Catalog](Catalog.md) - search of public bots and groups: signed listings kept whole by every node
- [Seeder](Seeder.md) - an account that keeps and seeds its users' torrents, holding no key
- [Stories](Stories.md) - photos and videos sent to contacts for 1 to 3 days, video through a seeder
- [DeviceSync](DeviceSync.md) - multi-device enrollment and E2E state sync
- [Presence](Presence.md) - online and typing, directly between devices over I2P
- [Errors](Errors.md) - typed error registry
- [ThreatModel](ThreatModel.md) - what is protected, and what each party learns and can do
- API contracts:
  - [ClientApi](api/ClientApi.md) - client <-> facade <-> {server, server service}
  - [Facade](api/Facade.md) - the last-mile contract
  - [Federation](api/Federation.md) - client -> a user's serving destination over I2P (destination-routed)
  - [InviteAnonymity](api/InviteAnonymity.md) - destination-routed contact cards
  - [SignInWithKey](api/SignInWithKey.md) - authentication by signature: the signed request, the login challenge and blob, and who consumes a signature
  - [ServicePortal](api/ServicePortal.md) - sign-in-with-key portal, account onboarding, grants
  - [CoreService](api/CoreService.md) - internal server <-> server service API
  - [FileTransfer](api/FileTransfer.md) - files over encrypted torrents between clients over I2P
  - [Storage](api/Storage.md) - pending-content storage backends
  - [Calls](api/Calls.md) - audio calls
  - [AdminPanel](api/AdminPanel.md) - server status + management web panel (sign-in-with-key)
  - [FederatedResolve](api/FederatedResolve.md) - descriptor + card fetch, and the
    `alias -> descriptor` contract a client is held to
  - [AliasRegistry](api/AliasRegistry.md) - the alias registry: log, slots, blind
    tokens, wallet, relays

## Components

One repository per component, developed side by side:

| Component | Repository |
|---|---|
| Shared C++ library | [common-cpp](https://github.com/bazarish/common-cpp) |
| Server components: messaging server, server service, HTTP facade, admin panel, optional gateway (runs the I2P router for a client that does not run its own) | [bazarish-server](https://github.com/bazarish/bazarish-server) |
| Client (core, Qt6 GUI) | [client-qt](https://github.com/bazarish/client-qt) |
| Client daemon (the same core behind a REST API and a web UI, for bots) | [bazarish-bot](https://github.com/bazarish/bazarish-bot) |
| Alias registry master (the one writer and the one paid component; closed) | [alias-resolver](https://github.com/bazarish/alias-resolver) |
| Alias registry relay (a public mirror that checks the log and serves reads) | alias-relay |
| Specification | this repository |

This repository specifies the protocol: the wire formats, what each party may
learn, and the obligations of an implementation. Decisions left open by the
protocol are documented with the implementation that makes them; the desktop
client's settings and policies are in `client-qt/docs/`.

## Cryptography

The post-quantum hybrid is not limited to the signatures - it applies throughout.
**Signing** is Ed25519 + ML-DSA-65: every identity statement carries both and
is valid only when both verify. **Sealing** is X25519 + ML-KEM-768: everything
in the project encrypted to a public key - a message body end to end, a delivery
envelope's header, a request in the facade tunnel - goes through the same
`hybrid::seal`, whose key is derived from both shared secrets at once, so opening
one needs both private halves. Breaking one scheme alone forges nothing and
reveals nothing. Keys are PEM and DER, the composite frame is CBOR, an
encrypted torrent is AES-256-CTR under a key from HKDF, and the account backup
is AES-256-GCM under an Argon2id key. Every primitive is OpenSSL's; no custom cryptographic
algorithms.

## Implementation

The protocol is implemented across all components: E2EE first contact, destination-routed
federation, the alias registry (purchase with blind tokens -> owner-signed
record -> card fetch -> conversation), direct client-to-client file transfer, bots and interactive
messages, message editing and read receipts, multiple accounts, at-rest
encryption of all local state, and client-to-client audio calls (Opus over I2P
RAW datagrams to b33 destinations, per-call AES-256-GCM, minimal-length media
tunnels; the embedded `libi2pd_bazarish` carries the
datagram-to-b33 routing in-process). The shipped client is built with the alias registry's root and addresses, and the desktop client reads invite and
device-pairing QR codes from a camera.

The `admin-panel` provides one web interface to monitor and manage one server:
every service exposes a signed `GET /healthz` (name, version, uptime, current and
peak RAM) and the panel drives the operator endpoints (per-user quota, per-user
I2P destination). Operator-internal calls are authenticated by hybrid signature -
the caller signs the request with its identity and the service authorises that
fingerprint - so there is no shared operator secret. Panel sign-in is
sign-in-with-key, verified locally against the configured admin identity with no
backend online (`api/AdminPanel.md`).

## Is AI allowed?

Yes, and it is strongly encouraged. Two things are forbidden. Comments in code that explain
the obvious: they are the first thing to fall out of step with the code when it changes.
Naming an AI as an author or co-author of a commit: the project is no place to advertise AI
companies. Pull requests are considered only when agreed on beforehand and with a guarantee
that the result was checked by hand.

## License

CC BY 4.0, see `LICENSE`.
