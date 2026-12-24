# Bazarish Architecture

Bazarish is a messenger whose architectural root is full resistance to protocol blocking and to deanonymization of servers and users. All communication is end-to-end encrypted. Any possibility of collecting metadata about a user and their contacts is a critical bug requiring architectural rework. Supported features: direct messages, calls, attachments of any type. Server-side implementation principle: minimum code, minimum dependencies, simple deployment on any server.

## Components

| Component | Form | Responsibility |
|---|---|---|
| **Server** | daemon (C++) | Core messaging: pending content storage, delivery, federation over hidden networks |
| **Server service** | separate daemon (C++) | User management: accounts, portal, moderation. Isolated from messaging logic |
| **Facade** | daemon (C++) | "Last mile" between client and server infrastructure. HTTP over its own I2P destination (b33), answered at `/` |
| **Gateway** | optional daemon (C++) | Runs the I2P router for a client that does not run its own. An optional part of an operator's deployment: nothing else in it depends on a gateway, and a gateway needs nothing else from it |
| **Client** | separate repositories | Qt6 desktop app (`client-qt`); the same client core behind a REST API for bots (`bazarish-bot`) |
| **I2P router** | in-process or external | Transport for the client API, federation and calls. How a component hosts its router is an implementation choice, not part of the protocol |
| **Storage** | disk | Pending encrypted content |

## Topology

```
                                   operator-controlled private channel
                        +....................................................................+
[Client] -------I2P------> [Facade] --messaging tunnel--> [Server] --> [Storage: disk]       |
    |                   |      |                            ^ |                              |
    |                   |      |                     pushes | | card lookups                 |
    |                   |      |                            | v                              |
    |                   |      +----account tunnel----> [Server service] --> [its own records] |
    |                   +....................................................................+
    |
    |    [Server] <== its embedded i2pd router ==> correspondents' clients (federation)
    |
    +--clearnet--> portal, reseed
```

The facade has two backends and a sealed tunnel to each: the messaging tunnel
ends at the server, the account tunnel at the server service. Neither backend
forwards a client's call to the other.

- The server has **no public IP interfaces**. Its only public presence is in hidden networks (I2P first).
- Facade <-> Server, Facade <-> Server service and Server <-> Server service communication goes over an **operator-controlled private channel**: TLS in which each side is named by the hash of the key in its certificate, written in the other's configuration, with no certificate authority and no hostname in the question. Splitting the services across hosts therefore needs no tunnel of its own; the operator may still place one there.
- **The facade carries two sealed tunnels and reads neither.** A client's
  requests arrive as opaque frames on one path per backend; each backend opens its
  own frames, authenticates the user itself and runs what was inside through its
  own routes. The facade learns which backend a frame is for and nothing else.
  The server service seals its tunnel under a key of its own, which the server root
  signs in the node card, so a client checks both cards against the one server
  fingerprint. See `api/Facade.md`, `api/ClientApi.md`.

## Key decisions

1. **Repository scope** - the server components live in one repository, `bazarish-server` (`server-core`, `server-service`, `facade-http`, `admin-panel` and the optional `gateway`, a host that runs the I2P router for a client that will not, sharing one build of `common`); separate from it are `client-qt` (client core + Qt6 GUI), `bazarish-bot` (the same core with a REST API and a web UI instead of a window), `common-cpp` (the shared C++ library, checked out as each repository's `common` submodule), `alias-resolver` (the alias registry's master, the only paid component), `alias-relay` (the registry's public relay, whose core the master runs) and `docs-main` (this repository - the canonical protocol specification all components implement). Repositories are developed side by side in a single workspace.
2. **Server service is a separate process** with its own API, keeping messaging logic and user management separated.
3. **Facade <-> server transport** - operator private channel.
4. **Wire format** - JSON for control messages, raw HTTP bodies for binary content (no base64 overhead). E2E-encrypted payloads are opaque blobs to all server-side components.
5. **Destination routing** - delivery routes by the recipient's I2P **destination** (its b33), carried in the user-signed contact card; the sender dials it directly. A server has **no single federation address**: every user is served by their own destination, which admits what arrives and initiates no connections. The sending **client** performs the dialling, from a destination held for that one correspondent; a server that initiates no connections cannot derive a correspondence graph from the addresses it contacted. A contact is shared as a **descriptor** (`fp:b33`); an **alias** resolves in the alias registry. Every routing target is a `.b32.i2p` host. See `Identity.md`, `api/Federation.md`, `api/InviteAnonymity.md`, `api/FederatedResolve.md`.
6. **Single facade entry point** - the client holds a list of facade addresses and uses one at a time; behind each one there are two tunnels, `/t` to the messaging server and `/n` to the server service, and the facade relays each to its backend. Account calls (`/v1/account/*`) go into the second, everything else into the first.
6a. **A changed card is sent to contacts** - an account whose destination or serving sealing key changes, that revokes a device or whose epoch keys run short sends each contact its newest card in an `account.card` message, and the receiver adopts it. See `Messages.md`.
6b. **Tunnel length is a user setting** - three levels: minimal (1 hop each way, no variance), middle (1 hop, variance 1: I2P adds between zero and one hop and never subtracts), maximum (3 hops, no variance, the depth I2P itself defaults to). The client defaults to minimal and states what one hop does and does not conceal; call media remains minimal at every setting, three hops in each direction introducing audible delay in a live call. Server components accept `i2p.privacy` and default to maximum.
7. **Docs language** - English (code comments are English per codestyle).
8. **Shared code** - protocol types, OpenSSL wrappers, and JSON helpers live in the `common` repository, consumed by the other components as a git submodule. No duplicated crypto code.
9. **A client delivers its own outgoing messages.** It dials the recipient's serving destination over I2P from a destination held for that correspondent; single-use destinations are used only for discovery lookups (card fetch, alias resolve), device pairing and call media; a torrent seeds from a destination of its own, kept while it is seeded (`api/FileTransfer.md`). Nothing is spooled on a server: every outgoing message waits in the sending client's outbox, in its encrypted profile, until the recipient's server stores it or refuses it, and a silent attempt is repeated only once a newer lease set of the recipient is found, looked up every 30 seconds, something arrives from the recipient, or the client's own server answers it after its network came back (`api/Federation.md`). Repetition is safe at any time, the delivery id being derived from the message and the recipient mailbox. The recipient's server returns a signed confirmation in the reply on the same stream; a read receipt reports a read. See `api/ClientApi.md`, `api/Federation.md`, `Messages.md`.
10. **Sealed delivery envelopes.** The recipient identity, delivery pass and deliveryId are encrypted by the sending client to the **serving sealing key of the recipient's destination** (per-destination, held by the recipient's server). The sender's own server observes nothing, the envelope not passing through it; the recipient's server does not learn the sender's identity. **Nothing signs live federation traffic**: the answer to a delivery is a MAC under a key the sender sealed into the envelope; the server root identity is reserved for non-federation use (the `https://bazari.sh/#server` configuration link, the server-service binding). See `api/InviteAnonymity.md`, `api/Federation.md`.
11. **Contact admission via delivery passes** - one per correspondent, derived and revocable, so the server enforces "contacts only" without holding a readable social graph (see `Contacts.md`).
12. **Keys of its own for every device** - each device has its own signing and sealing keys, certified by the account's root; a primary device also holds the root, a secondary one does not, and only a primary device adds, revokes or exports. A new device receives the account from a primary one over a one-shot I2P destination, named by a pairing link (shown as a QR code) and unlocked by a four-digit code (see `Identity.md`, `DeviceSync.md`).
13. **The device list lives on the server** - a device registers with its certificate and sealing key; the list's version rides every mail wait, so the account's devices learn of each other at once or at their next connection. A device leaves the registered set by leaving, by being revoked or after 30 days without asking for mail; the delete-when-all-acked rule operates on the registered set, and every mailbox item is deleted 30 days after it arrived.
14. **Device sync via the own mailbox** - E2E self-messages (contacts, settings, an echo of each message sent), sealed once to the account's epoch key, written through a dedicated endpoint of their own and read back by every other device through the standard pending/ack path.
15. **The contact card is what answers** "where and how do I deliver?" - the epoch keys, destination, serving key and revocation, signed by the user's root, published to the serving server and fetched by contacts. It names no server and carries no expiry; the account's lifecycle on that server is clocked by the delegation of its destination alone. Exactly one serving server at a time. The address and its serving key are issued by the account and handed to the server with each delegation, so a move to another server keeps the address, the keys and every pass, and contacts are told nothing; the moving primary device takes the address offline on the old server and leaves there a notice that moves the account's other devices, and mail that reaches the old server's lease set meanwhile fails at the sender, who retries. A client registers itself with the server service (`POST /v1/account/registration`); a server service runs open or admin-approved registration. See `Identity.md`, `api/ServicePortal.md`, `api/InviteAnonymity.md`.
16. **All certificates are one composite CBOR frame over a JSON body** (contact card, device certificate, departure, alias, server card) - both signatures and both public keys in one frame, consistent with the JSON wire format.
17. **Direct alias resolution** - first-contact lookups are read by the client itself from a transient I2P destination; the requester's own server is not on the path and never learns the alias. The client derives the name's slot and record key from the name, reads the slot with its proof from three nodes picked at random among the built-in relays and the master, checks the head against the built-in registry root and the record against the name's owner key, and opens the record to get a descriptor, from which it fetches the contact card. Writes to the master are sealed under its channel key, which the root certifies. See `api/AliasRegistry.md`, `api/FederatedResolve.md`.
18. **The post-quantum hybrid covers sealing as well as signing (mandatory)** - signing is Ed25519 + ML-DSA-65, and every identity statement is dual-signed and valid only when both verify; the fingerprint covers both public keys. Sealing is X25519 + ML-KEM-768 and covers everything encrypted to a public key anywhere in the project, because it all goes through one `hybrid::seal`, whose key is derived from both shared secrets at once (`Identity.md`).
19. **Two spellings of one link** - a link (invite, server, pair, sign, gateway, management) is `https://bazari.sh/#<kind>?<query>` or `bazarish://<kind>?<query>`, the same link with the prefix swapped, and both are accepted alike. The https one is for links handed to a person: the query sits after `#`, so a browser that opens it sends the site nothing of it, and the site's page hands it to the app in the scheme spelling. Sign links are pasted into the app, so sites issue them as `bazarish://`. A signature over a link covers its `bazarish://` spelling and only that one. A gateway is handed out as `https://bazari.sh/#gateway?v=1&url=<the gateway's secret URL>&fp=<the fingerprint of its key>` (`bazarish-server/gateway/PROTOCOL.md`); a client asks before it takes a gateway from a link, since a gateway sees every I2P address the client reaches. A host the app manages hands out its management address as `https://bazari.sh/#<kind>?v=1&dest=<its management address>&key=<the fingerprint of its node key>&invite=<a one-time invite>`, with the kind `serveradmin` for a full server's admin panel, `gatewayadmin` for a gateway no panel manages and `bots` for a bot host; a link with another `v`, without `dest`, without a `key` that is a fingerprint, or naming a field twice is refused; without `invite` the link only names the address, for an account that already administers the host. Everything the app says to the host goes through the sealed node channel (`api/AliasRegistry.md`, 8.2) to the node key the link names, the invite and every signed command inside it and every answer sealed back, so a gateway the app runs I2P through sees neither and can change neither. The kind in the link is a hint: the app asks the host itself with an unsigned `GET /hello`, sealed as above, answered `{kind, version}` with `kind` one of `server`, `gateway`, `bot`, and joins and manages the host by that answer.

## Trust boundaries

- **Facade compromise must not damage server infrastructure.** The facade knows the private-channel address of its backend and the traffic passing through it - and that traffic is sealed end to end, so what it can learn is the flow (a stable source, timing, a padded length), never who or what. It holds no user keys and no content at rest - only its own I2P key and TLS credential.
- **Server sees only ciphertext.** All message content is E2E-encrypted by clients; server-side components store and relay opaque blobs.
- **A user's own server receives; it does not send.** Its functions for its user are: accept deliveries on that user's destination, hold them until the user's devices have collected them, carry a write addressed to those devices, and register delivery passes. It is never given an outgoing message and never dials a correspondent, so the set of a user's correspondents is not available to it.
- **Metadata minimization is a core requirement.** Any new endpoint or stored field must be evaluated for what it reveals about users and their contact graph. Collectable metadata is a critical bug by definition.

## Repositories

The repositories are developed side by side in a single workspace:

```
docs-main/                       # this repository - canonical protocol specification
|-- Architecture.md              # this file
|-- Identity.md                  # keys, UIDs, certificates, contact card
|-- Contacts.md                  # contact admission via delivery passes
|-- DeviceSync.md                # multi-device enrollment and E2E state sync
|-- Presence.md                  # online and typing over client-authorised I2P destinations
|-- Messages.md                  # two-layer message typing, content-type registry
|-- Bots.md                      # bots & interactive messages
|-- Groups.md                    # groups and channels as a relaying bot
|-- Seeder.md                    # an account that keeps and seeds its users' torrents
|-- Errors.md                    # typed error registry
|-- ThreatModel.md               # what each party learns and can do
+-- api/
    |-- ClientApi.md             # client <-> facade <-> {server, server service}
    |-- Facade.md                # last-mile contract
    |-- Federation.md            # client -> serving destination over I2P (destination-routed)
    |-- InviteAnonymity.md       # destination-routed contact cards (invite anonymity)
    |-- FederatedResolve.md      # descriptor + card fetch, alias -> descriptor
    |-- AliasRegistry.md         # alias registry: log, slots, tokens, wallet, relays
    |-- SignInWithKey.md         # authentication by signature
    |-- ServicePortal.md         # sign-in-with-key portal, account onboarding, grants
    |-- CoreService.md     # internal server <-> server service API
    |-- FileTransfer.md          # files over encrypted torrents between clients over I2P
    |-- Calls.md                 # call signaling and media tunnels
    |-- AdminPanel.md            # server status + management web panel
    +-- Storage.md               # storage backend interface

common-cpp/ (dir: common/)      # shared C++ library: protocol types, OpenSSL wrappers, embedded i2pd
bazarish-server/                 # the server components, one build tree:
    server-core/                 #   messaging server daemon (I2P federation, destination-routed)
    server-service/                #   server service daemon (accounts, portal, moderation)
    facade-http/                 #   HTTP facade daemon (I2P last mile)
    admin-panel/                 #   server status + management web panel (sign-in-with-key)
    gateway/                     #   optional: runs the I2P router for a client that will not
client-qt/                       # client core + Qt6 GUI
bazarish-bot/                    # the same core with no interface: a REST API for bots and a web UI
alias-resolver/                  # alias registry master: the one writer (paid)
alias-relay/                     # alias registry relay: checked mirror, public reads
```
