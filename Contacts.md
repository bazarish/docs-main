# Contact Admission: Delivery Passes

## Problem

A server stores incoming content only if the sender is an approved contact of the recipient. Holding that approval as a list of identities on the server would constitute a readable social graph, which the threat model does not permit. The server must therefore be able to *enforce* contact admission without being able to *read* the relationship.

## Scheme

A **delivery pass** is a 256-bit value the recipient's client derives for one correspondent and delivers to them over the E2E channel. It does not expire, it is not spent, and every device that correspondent writes from presents the same one.

- The value is derived: `HMAC-SHA256(the account's static delivery secret, "bazarish delivery pass v1" || that correspondent's fingerprint)`. The secret is drawn once with the account, travels with its backup, and never leaves it. So an account keeps no list of what it issued, every device of it arrives at the same value for the same correspondent, and a restored device can write from its first sync.
- The recipient's client registers the **hash** of the pass with its own server (`POST /v1/messaging/passes`). The sender presents the pass itself, so what is on a server's disk recognises a delivery and cannot produce one.
- A sender attaches the pass to each message, inside the sealed envelope (see `api/Federation.md`) - readable by the recipient's server only.
- The recipient's server hashes the presented pass and looks it up in the mailbox's registered set. Absence of a match is a rejected delivery. Nothing is consumed: the same value admits the next message.
- No signatures involved; plain hashing only (standard primitives).

Properties:

- **No social graph at rest.** The server holds a flat set of opaque hashes per mailbox; nothing maps a hash to a contact.
- **One record per correspondent.** A mailbox holds as many passes as the account has contacts, and that number does not grow with traffic.
- **Replay protection.** A pass is reusable, so what stops an envelope being offered twice is the server's retained **seen-deliveryId set**: every admitted `deliveryId` is remembered for 30 days after its arrival (`kMaxDelegationDays`), independently of the stored blob's lifecycle, so within that time an already-delivered envelope cannot be re-admitted even after it has been fetched, acked and swept from the mailbox (see `api/Federation.md`). Contact requests, which carry no pass, are guarded by the same set.
- **What is deliberately not bounded.** A pass does not limit how much a correspondent may write within it. The ceiling on a mailbox is its storage quota. A correspondent may deliver at most 120 messages a minute on its pass (`kMailPerPassPerMinute`); the server counts them per pass in a one-minute window and refuses the excess with `CONTACT_RATE_LIMITED`. Nothing divides the quota between correspondents: one of them can fill a mailbox to the quota and leave nothing for the others, and the remedy is blocking them, which is exact and immediate.

## Pass lifecycle

1. **Issuance** - the recipient's client derives the pass for a contact, registers its hash with its own server (`POST /v1/messaging/passes`, see `api/ClientApi.md`) and delivers the pass inside an E2E message, in the same `bootstrap` block that carries routing. Registration must precede or accompany delivery. Registering one already held is not an error - see *Revocation*. A mailbox holds at most 4096 passes (`kMaxPassesPerMailbox`) and one registration carries at most 256 (`kMaxPassesPerRequest`); both are protocol constants, and a request over either is refused with `400`.
2. **Presentation** - the sender puts the pass in the envelope (`pass`); the recipient's server hashes it and looks it up. The pass does not depend on size: a line of text and the largest payload the protocol allows are admitted alike, and what bounds the large one is `kMaxMessagePayloadBytes` and the mailbox quota. Processing order on the recipient's server: deliveryId dedup first (a retried message must succeed idempotently, checked against both the pending blob and the retained seen-deliveryId set), then the pass, then size, then the store.
3. **Revocation** - per correspondent, and asked for by the account that issued the pass. Its client sends the hash (`POST /v1/messaging/passes/revoke`); the server drops exactly that record and answers how many were there. Removing or blocking a contact revokes what they hold; deleting the account discards all of them.

   Revocation is the only thing that stops a correspondent writing, so an answer the client did not receive is recorded and requested again on the next sync rather than assumed. It is kept per account, because removing a contact, one of the two things that revokes, deletes the contact's record.
4. **Lifting a block** - the correspondent still holds the pass, so the account registers the same hash again. Nothing is sent to them, nothing waits for a message to carry it, and they can answer at once.
5. **One value per correspondent** - a correspondent's pass is the same value for as long as the account lives: the derivation takes the account's secret and their fingerprint, so removing and re-adding them yields the value they already hold. The only remedy for a pass in the wrong hands - for example, a correspondent's stolen device - is to revoke it, which means parting with that correspondent.
6. **Connecting to a server** - each time a client connects the account to a server, it registers there the hash of every pass the account has issued, to every contact it has not blocked, at most `kMaxPassesPerRequest` per request. Nothing has to be kept for this: each pass is derived again from the secret. This is what lets an account move to another server without its contacts noticing (`Identity.md`); on the server it already uses, the repeat changes nothing.

Which pass an account holds for each correspondent is private client state, carried between the user's devices in the address book (`DeviceSync.md`). It is not spent, so every device holds the same one and there is nothing for two devices to race for.

## Contact request bootstrap

A is not B's contact and B is not A's - the first exchange must bootstrap both directions:

1. A's client derives its pass *for B* and registers its hash on A's own server.
2. A sends a **contact request** to B: a delivery admitted by nothing, flagged as a request, payload capped (33966 bytes, `kMaxContactRequestBytes`, the measured worst case; a protocol constant). The cap is on the delivered, sealed bytes and must not fall below a real contact request: the E2E payload carries A's identity, the introduction message, A's self-chosen **display name** (`dn`, so B can seed a named friend - see "Display names" below), **the pass B will write back with**, plus A's routing **bootstrap** - `{ kind, epochs, dest, servingKey, cardKey, pass }` - without which B would not know where to send the acceptance or what to seal it to, so a sealed request is 33966 bytes in the worst case (the longest display name and
the longest greeting), the authorship block that introduces the sending device's
certificate (`Messages.md`) being 11794 of them. A test holds the cap within 64
bytes of that number: room above the worst case is room for a stranger to fill a
mailbox with. Routing is by destination.
3. B accepts, and B's client sends a **`contact.accept`** (`Messages.md`), presenting the pass A delivered. As B's first reply it carries B's own pass and the same routing bootstrap in the E2E payload. A's client applies that bootstrap without user action and reports the acceptance. Both directions are then established. Between two `user` accounts each side then sends its presence schedule (`Presence.md`). Acceptance is an explicit action; declining is not signalled.
   Until B accepts, **nothing whatsoever travels from B to A**, on any device of B's. The pass the request offers is B's to hold from the moment it arrives - holding it is local - and it is presented no earlier than the acceptance itself. This is the same rule the avatar follows below.

   Acceptance is B's pass **arriving**: B's client marks the contact accepted only once A's server confirms it stored the `contact.accept`, because until it is in A's mailbox A cannot answer, and a contact marked accepted on the strength of a send that never arrived is a dialog that exists on one side. Until A's server confirms it, the acceptance waits in B's outbox and is delivered with no further action and no new request (`Messages.md`); a refusal leaves the request exactly as it was. A second acceptance while the first waits does nothing.

   Acceptance belongs to the account: the device that agrees tells the others over `device.contact-accepted` (`DeviceSync.md`), so none of them continues to offer an Agree that has been given.

4. B declines by taking no action: nothing is transmitted. The hash A pre-registered stays until A removes the pending contact, which revokes it.

Contact requests are the only path into a mailbox that presents nothing; they are bounded by rate and by depth, and are stored against the mailbox's one quota like every other class. **3 per minute** per serving destination (`kContactRequestsPerMinute`) says how fast they may arrive, and **30 waiting at once** (`kMaxPendingContactRequests`, counted over what the mailbox is still holding) says how many may accumulate. Beyond either, and when the mailbox has no room left for the request, the answer is the same transient refusal a rate-limited sender receives - retry later - which says nothing about who is served at that destination. A server also takes **one request per sending I2P destination a day**: it remembers the hash of the address a request came from for 24 hours (`api/Federation.md`, Message delivery flow). Every one of these limits answers `CONTACT_RATE_LIMITED`. A client whose request is refused this way does not send it again by itself: the conversation notes that the contact's server is busy and offers to send the request again, which only the user does.

## Display names and avatars

A contact's **display name** is a local label, captured once at add time - from the invite descriptor's optional `name` or from the alias used - and never refreshed from the peer afterwards. A later rename is local, mirrored only to the user's own devices (`DeviceSync.md`).

The label is symmetric across the first exchange. The requester A names B from the descriptor/alias it added by. So B is not left with a bare fingerprint, A's **contact request carries A's own display name** (`dn`); B adopts it as the initial local label for A, exactly once, **only when B holds no name yet** (it never overwrites a name B already set). This is a one-time seed: a later rename on either side is never pushed to the other.

A user's **avatar** (square, compressed client-side to <= 500 KB) is exchanged only **after the dialog is mutually established**: the accepting reply carries the accepter's avatar, and the requester sends theirs on receiving that acceptance. A bare contact request neither carries an avatar nor triggers an automatic avatar reply, so nothing of a user's picture leaks to a party who has not yet been accepted. An account's text **status** (<= 250 characters, <= 500 bytes) follows the same rule. Both travel as the silent `avatar` and `status` (and self-channel `device.*`) content types in `Messages.md`.

## First-contact discovery and co-location

Before A can send the contact request above it must learn B's routing and keys (`{ kind, epochs, dest, servingKey, revocation }`), which B's card carries; B's devices it learns from B's letters (`Messages.md`, `auth`). One discovery path exists:

- **Invite / alias** - A holds a self-verifying descriptor (fingerprint + serving destination + serving key) and fetches B's user-signed card **over I2P federation**, dialing B's serving destination directly. The card is verified against the fingerprint, so no server is trusted (see `api/FederatedResolve.md`).


**Co-location rule (mandatory).** Two clients of the same server always have *different* I2P destinations - every account owns one - so first-contact discovery goes over I2P and never as a by-fingerprint lookup through a facade: a lookup that told a shared server "client A is asking for client B" would disclose that A and B are **co-located on it**.

The same rule binds the answering end. A card fetch arrives on a destination, and that destination answers for **its own user only**. Answering for any fingerprint the server serves would turn every published address into an oracle: dial A's destination, ask for B, and a returned card would prove the two are served by the same server. The attack requires only a fingerprint and a destination, and every contact holds both.

For the same reason the contact request **delivery** is routed by destination over federation (I2P) in every case, including one in which the same server operates both destinations. The sending client performs the delivery, so no server can short-circuit it locally. See `api/Federation.md`.

## Residual disclosure to the server

- **Set size** is the number of contacts, which is the degree of the contact graph.
- **Registration timing**: a pass registered immediately after an outgoing contact request indicates that it belongs to that pending contact.
- **Traffic volume per mailbox** is inherent to any store-and-forward server.

## Anti-enumeration

A destination belongs to one user, and only that user's mail is stored in it. A
contact request naming any other mailbox receives the same response as a
delivered one and is discarded; refusing it would disclose which user the
destination serves. Such a request does not enter the seen-set, so it cannot be
used to suppress the genuine delivery of the same id. A pass-bearing delivery for another mailbox is
refused like any other bad admission.

Unknown pass, unknown mailbox, and a recipient not served here must be externally indistinguishable (single `DELIVERY_REJECTED` error). A pass is not spent, so no refusal says a pass was already used. Detailed typed errors (`STORAGE_FULL` and `MESSAGE_TOO_LARGE`, which the sender must see explicitly) are returned only after a valid pass has been presented - so only actual contacts can learn mailbox state. The order that makes this true is in `api/Federation.md`.
