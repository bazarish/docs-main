# Multi-Device Synchronization

A user runs several clients (devices); each has keys of its own, certified by the account's root, and is named by its **device id** (`Identity.md`). Contact bookkeeping, delivery passes, and message history must converge across them without giving servers anything new to read.

## Model

- **Own keys per device.** Every device holds its own signing and sealing pair and the certificate the root issued for them, and signs everything it sends with its own keys. A contact learns a device from its certificate, which the device's letters carry until the contact knows it (`Messages.md`, `auth`). Senders seal to the account's epoch key, which every active device holds, so they never need to know which device will read a message.
- **Primary and secondary.** A primary device holds the root as well; a secondary one does not. Only a primary device adds a device, revokes one, exports the account, makes epoch keys, raises a new address, publishes the contact card, delegates the address, renews the delegation or takes the address offline, signs in to a site with the key, changes an alias or deletes the account. A secondary device reads and writes, keeps contacts, presence and the profile, and holds the epoch keys. The server service checks the role for deleting the account, for publishing the card and for every delegation (`api/ClientApi.md`).
- **The device list lives on the account's server.** A device registers itself there with its certificate and its public sealing key (`api/ClientApi.md`, Device registry). The list has a version, which every answer to a mail wait and every overview carries; a device that sees a version other than the one it holds takes the list again, with the account's published card, and checks every certificate in it against the account's root; the revocation it takes from the card. So a device learns of another one the moment that one registers, or at its first connection after it, however long it was offline. The list is visible to the account's own devices only. The "delete when all devices received" rule operates on its registered devices.
- **Sync channel = own mailbox, one item for all devices.** Sync data travels as ordinary E2E deliveries to the user's own mailbox, written through `POST /v1/messaging/self` and read back through the standard pending/ack path. A self-message is sealed once to the account's current epoch key and stored once; the server counts the device that wrote it as having acknowledged it, lists it to every other registered device, and deletes it once all of them have acknowledged it. A writer needs no list of its account's devices, and a device registered a moment ago receives everything written after its registration. The server sees a delivery class and nothing else about it.
- With a **single device**, the server holds a self-message for nobody and stores nothing.

## What is synchronized

The mechanism is the flat list of `device.*` self-messages below, and the
address-book transfer (`device.contacts-request` / `device.contacts`) is the
full-state handover.

Sync data travels as ordinary E2E deliveries to the user's own mailbox, through
its own endpoint, `POST /v1/messaging/self`, with its own delivery class
(`device`), outside the budget a stranger's contact request is counted against.
A self-message is sealed to the writer's key for the current epoch, chosen as a
sender chooses (`Identity.md`, Epoch keys). A revocation makes new epoch keys at once (`Identity.md`, Revocation) and
hands them to the remaining devices alone, so what the account's devices tell
each other after a revocation is sealed to keys the revoked device never gets.

Two self-messages are written for one device, sealed to that device's own key
and listed to it alone: the address book answering a `device.contacts-request`,
for the device that asked, and the epoch keys a revocation makes, for each device
that stays. The writer takes the device's sealing key from the server's list and
checks it against the device's certificate.

## Enrollment (adding a device)

Only a primary device adds one, and the new device's role - primary or secondary - is chosen before pairing starts.

1. An existing device publishes a one-shot blinded destination and shows two things: a link naming it, `https://bazari.sh/#pair?v=1&dest=<b33>[&reseed=<https url>]&key=<key>`, and a four-digit code. The link is a QR code and a string; the code is only on the screen. The destination is blinded so a floodfill cannot disclose it to anyone who did not receive the link. `key` is 32 random bytes as base64url without padding, made for this one showing and kept in memory until pairing ends; a link without it is refused.
2. The new device makes its own signing and sealing keys, dials that destination and sends `POST /hello` whose body is, sealed under the key, the CBOR `{code, c, pq, s}`: the four digits and the public halves of its Ed25519, ML-DSA-65 and sealing keys. The existing device opens the hello and compares the code in constant time. Only when the code matches does it issue the new device's certificate for those keys, in the role chosen, put it in the account bundle, seal the bundle under the key and stream it in the response body. A request with a wrong code under the right key is refused with `403` and counted; after ten wrong codes the destination is taken down. A request whose body does not open under the key is refused with `400` and not counted: without the key there is no guess to count, so a port scan cannot spend the budget. The code is the second factor - the key alone gets no bundle - so the link may travel over any channel.

   ```
   seal(label, m) = nonce(12, random) || ChaCha20-Poly1305(HKDF-SHA256(key, salt = "", info = label), nonce, m)
   hello:   seal("bazarish pairing hello v1", CBOR {code, c, pq, s})
   bundle:  seal("bazarish pairing bundle v1", <the account bundle>)
   ```

   The key reaches the new device in the link or the QR code, so a gateway that carries either device's streams sees neither the code, the keys nor the bundle, and pairing works through one. The private halves of the new device's keys never leave it: it adds them to the bundle it received.
3. The bundle is the account backup: the account's kind (`user`, `bot` or `chat`), the root's private keys for a primary device and not for a secondary one, the new device's certificate, the certificates of the account's devices the exporting device knew, the ring of epoch keys, the destination key with its serving sealing key and signing key (`Identity.md`), the delivery secret, the server endpoint, the account's name, settings, avatar and status, the address book with avatars and statuses, and the block list; a `user` account's also carries its presence seed (`Presence.md`). It is never written to disk on either device. Message history is not in it. The kind is fixed when the account is made: the client takes in only a `user` bundle and `bazarish-bot` only a `bot` or `chat` one, and a bundle of another kind is refused before anything is written.
4. A reseed address in the link is what a new device uses to start its own router when it has no network database yet. It is the only coordinate a device can be given before it has an account, so it is an `https` URL and nothing else.
5. The new device **registers itself** on the server with its certificate and its public sealing key. That is all the account's other devices need: the list's version changes, and each of them takes the list at once or at its next connection. Contacts are told nothing: each learns the device from its first letter to them (`Messages.md`, `auth`).
6. It asks each of the account's other devices for the address book, on that device's own key (`device.contacts-request`). Every one that has contacts answers on the new device's key, and a primary device also sends it every epoch key it holds (`device.epochs`). Joining takes no epoch key, so a device whose epoch keys are old or missing joins all the same.
7. Content delivered and fully acked *before* registration is gone by design and is not replayed. Prior message history does not arrive either: the address book carries no messages, and the message echo is sent as messages are written, not replayed.

Pairing and a backup file end the same way: the device that imports a bundle registers, and nothing else announces it. The device that issued its certificate records nothing. The certificates a bundle carries are not a device list: the new device writes and reads by the server's list, and uses them only to answer what to revoke after a restore.

**From a file.** An exported backup is the same bundle sealed with a password under Argon2id and AES-256-GCM (`Identity.md`, Algorithms), and only a primary device exports one, for a role chosen the same way. A **primary** backup carries the root; the device that imports it makes its own keys and certifies them as primary itself. A **secondary** backup cannot do that, so the exporting device makes the new device's keys and certificate itself and puts them, private halves included, in the backup. Such a backup is for one device: its id is taken by the first copy that registers, and a second import of it is refused by the server with `409 DEVICE_TAKEN` (`api/ClientApi.md`).

A device restored from a **primary** backup asks which of the account's other devices to revoke: those its backup names and those on the server's list, so a device the server no longer lists can still be revoked. Nothing is chosen in advance: the user picks devices one by one or all of them, and confirms; confirming with none picked keeps them all. The question is kept in the profile until it is answered; one that is put off is asked again. The chosen devices are revoked as below.

## Removing a device

A device leaves an account in one of three ways, and each ends in a revocation.

- **Revocation by a primary device.** Only a primary device revokes. It publishes the next card, whose revocation names the device (`Identity.md`, Revocation): it makes new epoch keys for every epoch from the current one on, hands them to each device that stays, withdraws what its outbox held for the revoked device, publishes the card, and sends the card to every contact (`account.card`, `Messages.md`).
- **Leaving.** A device removed from itself, primary or secondary, signs a **departure** with its own keys and hands it to the server, which unregisters it at once: what was held for it alone is deleted and it stops counting for the rest. The device stays on the server's list with its departure, and the first primary device that sees the departure checks its signature and revokes the device as above. Its keys are erased with its profile, so nothing is lost while the revocation waits for a primary device. The device removes its profile once the server answered the departure; an answer that the server holds nothing for it counts as one. A profile removed without being opened (one locked by a passphrase) signs no departure: the server unregisters that device after its silence, below.
- **Silence.** A device that has asked for no mail for 30 days (`kMailRetentionDays`, the same time a mailbox keeps an item) is unregistered by the server and stays on the list as inactive. A primary device shows it and revokes it on the user's word; the device itself registers again when it next connects.
- **Clearing a queue.** A primary device may unregister another device of the account at once: what was held for that device alone is deleted, and the device stays on the list as inactive, as after silence. It registers again when it next connects; what was deleted with its queue does not reach it.

After a revocation:

- The server reads the revocation from the published card. It refuses the revoked device with `403 DEVICE_REVOKED`, unregisters it, drops it from the list and **re-evaluates ack-completeness** of pending content: blobs that were waiting only on the revoked device, and every self-message for it, are deleted.
- A contact refuses whatever a revoked device signs once it holds the card that revokes it, and shows the device as removed for 30 days. Until then it accepts that device's messages.
- A revoked device keeps the epoch keys it held, and with them it can open mail sealed to those epochs - mail the server refuses to hand it. It does not receive the keys made at the revocation or after it.
- A revoked device is not readmitted. The same hardware joins again as a new device, with new keys.

## Account sync (avatar, status & contact names)

Account state propagates to the user's other devices as dedicated **self-messages** written to their own mailbox (`POST /v1/messaging/self`):

- `device.avatar` - the user's own avatar, re-sent whenever it changes.
- `device.status` - the user's own text status, re-sent whenever it changes.
- `device.contact-name` - a local contact rename, carrying `peer` (fingerprint) and the new `name`.
- `device.message` - what this device has sent to a contact, so the conversation reads the same on all of them.
- `device.delegation-term` - the term this account delegates its destination for; the shortest choice takes precedence.
- `device.saved` - a message the user kept for themselves, carrying it in `message`. The chat it belongs to is the account's own fingerprint, which no contact can hold. A file over the message limit, or a folder, is carried as in a conversation: a torrent ticket naming the device that saved it, from which the account's other devices fetch it while it seeds.
- `device.saved-clear` - that chat, emptied on every device.
- `device.contact-remove` - a contact removed, carrying `peer`. Every device drops the contact and its conversation; the device that sent it is also the one that revoked their pass.
- `device.contact-block` - `peer` and `blocked`: mail and contact requests from them are dropped as they are read, on every device. The conversation is not touched.
- `device.contact-prefs` - `peer`, `notifications` and `allowCalls`: what one contact may do here.
- `device.contact-accepted` - `peer`: a contact request agreed to. Every device holds the same request; on this notice the others stop offering Agree and treat the contact as one that may be written to. Receiving it sends the correspondent nothing: the device that agreed carries the exchange.
- `device.chat-pin` - `peer` and `pinned`: a conversation pinned or unpinned, on every device.
- `device.chat-clear` - `peer`: this account's copy of one conversation, emptied. Distinct from the `chat.clear` sent to a correspondent, which asks *them* to empty theirs.
- `device.read` - `peer` and `ts`: this conversation has been read through the
  message sent at that moment. Reading is the account's act, not the device's, so
  a message read on one device is not offered as new on the next one. The mark is
  the message's own **sent-at**, the sender's stamp, which is the same on every
  device.

  A receiver applies it to its own read high-water **once, on arrival**: it takes
  the newest incoming message it holds at or before that moment and marks through
  it. A message that arrives after the mark is unread regardless of the send time
  it claims, so a correspondent cannot back-date a message into the read state.

  A device sends it while the user reads, coalesced: one
  notice per conversation after reading settles, and one when the conversation is
  left.
- `device.account-name` - `name`: the account renamed itself.
- `device.account-prefs` - `acceptCalls` and `sendReceipts`: the account's own answers, which must be the same wherever it is reached from. A notice carries what it knows about; a field it omits is left as it was.
- `device.aliases` - `aliases: [{alias, word?, notAfter, bound, live, renewAfter}]`: the names this account holds, sent by the device that changed one. A receiver takes the list as it is, except `renewAfter`, which it draws itself (`api/AliasRegistry.md`, Devices).
- `device.cell` - `writtenAt`: a primary device wrote the account's cell at that time. Another primary device of the account rereads the cell after a random delay; other devices ignore it.
- `device.servers` - `servers: [{host, name, kind}]`: the servers this account manages, each a server's management b33, the name the user gave it and its kind (`bot`, `gateway` or `server`), sent by the primary device that added or forgot one. Another primary device takes the newest list as it is; a secondary device ignores it, since a server's management calls are signed with the root, which a secondary device does not hold.
- `device.account-server` - `server: {serverFingerprint, facades, reseeds}`: the server the account is served by, sent by a primary device to the account's own mailbox. Taken only from a primary device, and only the newest. When the fingerprint is the one the device uses, only the facades and reseeds changed, and the device takes them. When it names another server, the account has moved (`Identity.md`, Moving to another server): the device takes in all of its mail here first, then registers itself on the named server as a device of the account and publishes nothing.
- `call.taken` - the device that answered or refused an incoming call, stopping the others ringing (`api/Calls.md`).
- `device.epochs` - `epochs`: the private halves of epoch keys, `[{n, g, by, pem}]`. Sent by a primary device to each of the account's other devices on that device's own key: when it makes a key, in answer to `device.contacts-request`, and after a revocation to each device that stays. Taken only from a primary device, and only keys a primary device made (`Identity.md`, Epoch keys).
- `device.contacts-request` - no fields: the device that signed it wants the address book. Written to each of the account's other devices on its own key. Sent once, automatically, on a device's first sync that reaches the server, and manually from the account window; an account with no other device sends nothing. A primary device answers it with its epoch keys as well (`device.epochs`).
- `device.contacts` - `contacts`: the book, or a part of it, written to the asking device alone, on its own key. Every other device that has contacts answers, so several answers may arrive; each is taken in turn.
- `device.contact` - `contact`: one entry of the book, in the same form, sent by the device that has just added a contact (it sent the contact request), before the request leaves. The others hold no copy of that request; this entry lets them accept the contact's answer and every later message. It is merged as an answer is.

### The address book

A device that has just joined takes the address book from the account's other devices, asking each of them on its own key: a correspondent is reached by destination, and a fingerprint does not lead to one.

One entry carries what a contact **is**: their fingerprint, their newest card, the certificates of their devices this account knows - what every message of theirs is checked against (`Messages.md`) -, their epoch keys and the last epoch this account sent them its own, their destination, serving key and card key, the local display name, the per-contact switches, whether this account has issued a delivery pass to them, whether they are blocked, their avatar and status, and for a `user` contact their presence schedule and the last day of the schedule sent to them (`Presence.md`).

It carries the contact's **delivery pass** along with everything else about them: a pass is not spent, so every device holds the same one and a device that learns a contact can write to them at once. It still carries nothing that belongs to one device or to one exchange in flight.

Answers are **chunked**: one contact is never split across two messages, and an entry whose avatar would not fit is sent without it (the correspondent sends their avatar again the next time they write; the address they are reached at is what cannot be re-derived). The chunks carry no sequence number and no end marker: the merge is per message and fills gaps, so the order they arrive in does not matter and there is nothing for the asker to wait for. An empty chunk is not sent. A chunk is at most 128 KiB, and the book has no bound of its own: it is stored against the account's one quota like any other self-message, and a chunk refused for quota ends that answer - the asking device keeps what arrived and can ask again from the account window.

Merging **fills gaps only**. A contact this device already has is not overwritten: routing learned from the correspondent themselves is fresher than a copy of it, and a second answer from another device must not undo a rename or a move. For a contact it already has, a device fills only what is empty - routing, name, avatar and status; the switches, the pass and the block state come only with a contact new to it. Keys follow their own rules: epoch keys of both copies are kept while their epochs last, the later of the two last epochs sent is kept, the newer card is kept, and the certificates of both copies are kept unless that card revokes them. So is the presence schedule: the copy that starts no earlier wins, and the later of the two last days sent is kept.

`device.message` is sent **after** the recipient's server has signed for the delivery it echoes, not when the message is written, so what every device shows is what at least one server holds. `device.message` carries what this device did in a conversation, so every device shows the same one: a message sent, a picture, a voice message, an edit, a deletion (including one on this account's side only, which no correspondent receives), a reaction, a pin, a request to a correspondent to clear the chat, and a conversation's auto-delete timer. The record of a call (`call.record`, `api/Calls.md`) travels in `device.message` too; it is sent when the call ends on this device, since no correspondent receives it. What a device does *not* echo is its own service messages - read receipts, call signalling and the file-transfer handshake - which are between it and the correspondent. The read state is not among them: it is the account's, not the device's, and it travels as `device.read` above. `device.message` carries the message whole: a picture or a voice message is echoed with its bytes, and no echo but a seeder's file is partial. A file carried inside its message is echoed the same way, with its bytes. A file announced as a torrent is echoed with its torrent: another device of the account saves it as a recipient does, from the device that sent it, and then seeds it as the sender does (`api/FileTransfer.md`, Seeding). Its ask to seed, `file.seed`, goes in `device.message` to the account's own devices, since only they hold the file. A video torrent is not echoed. A file handed to a seeder is echoed as what its chat shows, without the torrent and its keys (`Seeder.md`, The account's other devices). Which device a message was read on is not disclosed, but *that* it has been read is the same fact on every device the account is open on.

All are local-only facts that must never reach a contact, so they travel the self-channel exclusively. The routing-key sibling `device.i2p-master` (`{i2pMaster, addressSealing}`: the destination's master key and the private PEM of the serving sealing key the account issued with it, `Identity.md`) uses the same mechanism. A device sends it after publishing its routing - on raising a new address and on every publication - so the account's other devices hold the address and the exact keys the server operates. A device takes it only when its `sentAt` is newer than that of the address it already holds, so an older one replayed by the server is dropped. The fields of each type are listed above; `device.message` carries `peer` and `message`, and the device that sent it is its author.

**`device.i2p-master-request` (`{host}`)** is the other half of that pair. An account has **one** address, and it is the address every contact holds; a device that finds its server serving an address it has no keys for asks for them here, naming the address it needs (`host`). A device answers with `device.i2p-master` only when it holds the address that was named (an unnamed `host` asks for whatever the answerer has), and the asker takes the one whose address matches what the server serves. A device never answers its own request, and a device that already holds the served address has nothing to ask.

A `device.i2p-master` with the **same** master the device holds brings that address's keys as last published, and the device takes them. One that carries a **different** master than the receiving device holds means the account's address has moved, and a device still announcing the old one in its outgoing routing keeps its contacts writing to an address nobody serves. It is adopted with its keys - replacing the stale master, its keys and the delegation signed by it - **only when the server confirms that address is the one it serves**, so a stale or replayed copy cannot take a working address away from a device.

Until that question is settled a device **publishes nothing**: creating an address of its own and delegating it would take the account's address away from every contact holding it, and none of them would learn a replacement until the user wrote to them again. What a client does when no device answers is its own choice (this implementation asks the user); what the protocol requires is that it not publish silently.

**Every `device.*` type is a message from one of the account's own devices, and only that.** The channel is the account's own mailbox, but a mailbox is where correspondents write too: admission (a delivery pass) is not authorship, so a receiver checks that a device message is signed by a device of its own account that the account has not revoked, and drops it otherwise - before any field of it is read. A message signed by a device the receiver does not hold yet sends it to the server's list in the same pass: the writer registered before it wrote, so the list names it, and the receiver checks the message against the certificate there. Without that check an admitted contact could change an account setting or write into its address book, both of which these types do.

A self-message leaves through the same outbox as a message to a contact (`Messages.md`): while the account's own server does not answer it waits, and it goes when that server answers a request again.

A self-message is named by a **delivery id of its own**, unrelated to the one the same message carries to its recipient (`Messages.md`): the copy kept for the account's devices and the copy the contact receives share no name, so the two servers holding them cannot be matched against each other.

## Quota interplay

An echoed picture or voice message is stored once in the account's own mailbox and held until every other registered device has fetched it, so for devices that are normally online the occupancy is brief. A device that stays offline keeps the account's echoes there for up to 30 days (`api/Storage.md`), and enough of them fill the quota (50 MB unless the operator sets another); after 30 days without asking for mail it is unregistered and no longer holds anything. Every device holding a queue is on the server's list, so the account's devices see what each one holds and a primary device can clear any one's queue or revoke it.
