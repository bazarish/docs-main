# Messages & Content Types

## Types

A message declares its type, and the type alone determines the recipient's
handling of it:

| `type` | What it carries | What the recipient does |
|---|---|---|
| `text` | the text | shows it |
| `file` | name, size, sha256, mime - and the bytes too when the file fits one message; a text | keeps carried bytes in the account; otherwise offers to fetch them client to client |
| `image` | the picture itself, bytes in the envelope; a text | decodes it, keeps it in the account, draws it below the text |
| `audio` | Opus audio, bytes in the envelope | keeps it in the account, plays it on a press |
| `contact.request`, `reaction`, `receipt`, `call.*`, `account.*`, `device.*` | as their names say | as documented elsewhere |

`image` carries the picture **inside the message**: it arrives once, with the
message, and it arrives even if the sender goes offline the moment after sending - the mailbox holds it like any
other message. The sender shrinks it first (long edge 1600, re-encoded, at most
`kMaxMediaBytes`, *Size*) so that it and the envelope around it stay inside the
512 KiB message limit.

Before it is rendered it must decode as an image; a rejection by the decoder is
final. Such a message is reported as broken. The bytes are held in the account database, encrypted with the remainder of its contents,
and are exported by an explicit save action.

A `file` of at most `kMaxMediaBytes` travels like a picture, its bytes in `data`
inside the message; a larger one is sent as a torrent: the message names it and
the bytes go between clients over I2P (`api/FileTransfer.md`).

The message that names a torrent is a small message like any other: the
progress bar belongs to the transfer that follows it, not to the message.

## Albums

A picture or a file may carry a `text`. The text and the media share the room a
message leaves for media (*Size*): the text takes at most `kMaxMediaBytes` minus
the bytes the message carries, and a file sent as a torrent carries none.

An `image` or a `file` may join an album: `partOf` holds the `id` of the message
that heads it, a message of the same sender in the same conversation. The head is
any message with a bubble of its own (a `text`, an `image`, a `file`); it carries
no `partOf` itself. A post is sent as its head - the first attachment, with the
text - followed by the rest, each naming the head. An album holds at most 10
messages (`kMaxAlbumItems`); a sender with more starts the next album.

The reader draws an album as one bubble: the head's text on top, then every
picture of the album as a mosaic, then every file as a column. Members join the
album by its id whether the head has arrived yet or not. A reaction, a reply and
an edit name the head; deleting or forwarding the bubble acts on every message
of the album, and a forwarded album gets new ids with its new head.

An `audio` joins no album and heads none: a reader logs an `audio` carrying
`partOf`, or a message that is part of an `audio`, as an error and draws that
message on its own.

A message that joins an album already shown is announced as an addition to it,
named by the head's text, or by the head's attachment when it has no text.

## Encoding

The body inside the seal is **CBOR**: binary values travel as themselves, which
lets a picture or a voice message travel inside the message.

That body is always a **CBOR array** of layer-2 messages, oldest first, and one
envelope carries the whole array. A client writing to a contact sends an array of
one. A group host packs consecutive posts into one array, as many as fit the
512 KiB envelope (`Groups.md`), so a newcomer's history or a returning member's
backlog arrives in a few deliveries. A reader takes every body as an array. The
array is padded and sealed once;
every message in it keeps its own `auth`, and a receiver checks each on its own.
A message that fails the checks is dropped alone and the rest are kept. The
mailbox entry is acknowledged once, after the last message in the array is kept,
so an envelope is never let go with part of it unkept, and a redelivery is
recognised message by message through each `id`. A reader that fails to write
what it took in to its own storage ends the pass with that error and acknowledges
nothing of the entry, which it takes in again on a later pass.

Two kinds of mailbox entry wait instead of being let go. An entry sealed to an
epoch key the reader does not hold, whose key id names an active primary device
of its own account other than the reader, before that key has ended its 30 days
of keeping, waits for the key (`device.epochs`). An envelope whose first message
is signed by a device of a contact that the reader holds no certificate for, and
that carries none, when the contact is not blocked, waits for that device's
certificate: the reader sends the contact a `contact.knows` (*`auth`*, below),
and the device's next letter carries it.
A waiting entry is not acknowledged; it is opened again when what it waits for
arrives, and when the account is opened. At most 32 entries wait
(`kMaxDeferredMailItems`); the held `events` request names them, so they alone do
not end it (`api/ClientApi.md`). An entry beyond that bound, an entry sealed to a
key no active primary device of the account made or that has been erased, and an
entry that does not open are let go: an entry whose sender can be named leaves a
note in that contact's conversation, any other leaves a notice on the account.

A voice message is a bare sequence of Opus frames in the call format - 48 kHz
mono, 20 ms frames, each length-prefixed.

## Size

One message carries at most **512 KiB** of payload (`kMaxMessagePayloadBytes`).
The server checks it before storing anything - on a delivery, only after the
pass has been accepted - and answers `MESSAGE_TOO_LARGE`, a final refusal. The
client checks the same number on the same bytes before sending: the payload as
it leaves, signed and sealed. A message over it is refused locally, with a
request to send it as a file, and nothing is delivered.

What a message may carry besides its media is fixed, so the room left for the
media is too. Of the 512 KiB, sealing takes 1200 bytes (`kHybridSealOverheadBytes`,
the hybrid frame around a body of 64 KiB or more), and the heaviest picture, voice
or file message spends 18412 more on everything that is not its bytes or its text
(`kMediaMessageReserveBytes`: the first reply's `bootstrap` block with its two
epoch keys, the `auth` block with both signatures and the device certificate,
`knows` with 32 device ids, a reply to a message id of 64 bytes, a `partOf` of
64 bytes, the forwarded mark, a name and a type of 255 bytes each). That leaves
**504732 bytes** for a picture, a voice note or a file carried inside one message
together with its text
(`kMaxMediaBytes`). A test holds the heaviest such message, with one device id in
`knows`, within 64 bytes of the limit plus the 31 ids it leaves out. A name, a type or a reply id longer
than those bounds is refused before sending.

A larger file is sent as a torrent: the message carries its metadata (name, size,
sha256, mime) and the torrent's ticket, and the bytes travel between clients over
I2P (`api/FileTransfer.md`), so it never enters a mailbox and its size has no limit
other than the time the transfer takes. Pictures sent from the composer are
scaled and re-encoded to fit.

## Principle: two independent layers

A message has **two** type discriminators that must never be conflated:

1. **Delivery class** - visible to the destination server: inside the sealed
   delivery envelope, or given by the endpoint a self-delivery is posted to. A
   closed set of exactly three values. It selects the server's *admission
   policy*, nothing else.
2. **Content type** - visible only to the recipient, inside the end-to-end
   encrypted payload. An **open** registry. The server, facades and federation
   relays never see it.

The resulting invariant:

> Adding a new kind of content (a file, a picture, a voice note, a call signal,
> a read receipt) touches **only the client protocol and the content-type
> registry below**. The server, the storage backend and the federation relay
> require **no change** and never learn what kind of content they carried.

To the server a picture is a `content` delivery whose encrypted payload has
`type: "image"`. The server stores and relays the
identical opaque envelope it would for a text line or a call invite.

## Layer 1 - delivery class (server-visible)

Carried as the `class` field of the sealed delivery envelope (see
`api/Federation.md`) for `contact` and `content`; `device` never travels in an
envelope - the server assigns it to what an account stores through
`POST /v1/messaging/self`. Three values, and this set is frozen - content types
never appear here:

| `class` | Admitted by | Server policy |
|---|---|---|
| `contact` | nothing | Bootstrap. Size-capped (`kMaxContactRequestBytes`), rate-limited per serving destination. The only path into a mailbox that presents nothing. |
| `content` | the recipient's delivery pass (required) | Looked up, not consumed (see `Contacts.md`). The path for every established-contact message, whatever its content type. |
| `device` | an authenticated request from one of the account's registered devices | An account writing to its own other devices, through `POST /v1/messaging/self`. Outside the budget a stranger's request is counted against; stored once and counted as acknowledged by the writer, or stored for the one device it names; deleted once the registered devices have acknowledged it (`DeviceSync.md`). |

A mailbox has one quota, and every class is stored against it.

The server branches on `class` and nothing else: it validates the mailbox,
deduplicates by `deliveryId` (below), enforces the pass (for
`content`) or the size
cap (for `contact`), and stores the opaque payload. The pending list returns
the `class` back to the recipient - an admission-class hint the server already
knew, never the content type.

Sealed envelope as the server sees it:

```
{ "class": "content" | "contact",
  "mailbox": <recipient fingerprint>,
  "deliveryId": <delivery id>,
  "pass": "<base64 delivery pass>"      // present iff class == "content"
}
```

`pass` is the one value the recipient issued to this correspondent, whatever the
message's size (`Contacts.md`, pass lifecycle). The recipient's server hashes it
and looks it up; it never derives anything from the payload, whose only visible
property is its length - and that is padded to a step of the ladder before the
seal, so what a mailbox's server measures is the step.

### Two identifiers, and which is which

![How a message is wrapped, what travels on each hop, and where each identifier is created and read](img/identifiers.svg)

A message and an envelope are named separately, and the two names are known to
different sides. The **e2e id** is what the two *ends* call the message; the
**delivery id** is what the sending *client* and the recipient's *server* call one
envelope carrying it:

| | **e2e id** (`id` in the layer-2 envelope) | **delivery id** (`deliveryId` everywhere) |
|---|---|---|
| Names | the message | one envelope delivered to a server, whatever number of messages it carries |
| Who knows it | the two clients, and the sender's other devices - it is sealed | the sending client and the recipient's server - it is in the clear |
| Used for | replies, reactions, edits, read receipts, deletes; the recipient's client recognising a redelivery | the mailbox blob name, the recipient server's dedup and seen-set, and what its confirmation is signed over |
| Chosen by | the sending client, at random, once per message | derived by the sending client: `HMAC(account secret, e2e id + mailbox)`, where for an envelope of several messages the e2e id is all their ids in order, joined by commas |

The delivery id being **derived** is what makes sending the same message again
idempotent: the envelope keeps its name, so a recipient's server that already
stored it recognises it and stores nothing twice. Naming an envelope by every
message in it keeps that true for an array: the same array again is the same
envelope, while an array that starts with posts already delivered and adds a new
one is a different envelope, so the new post is not discarded as a repeat. Binding
it to the mailbox is what keeps it from linking anything: the copy a sender keeps
for their own devices and the copy the recipient gets are the same message under
two unrelated names, so the two servers holding them have nothing to match on.
Keying it with a secret held only by the sender means no other party can determine what
a message of theirs will be called - and so cannot poison a recipient's seen-set
with that name before the real envelope arrives.

## Layer 2 - content type (end-to-end only)

The encrypted payload is an array of versioned envelopes (*Encoding*), sealed to
the recipient's epoch key current at the attempt (`Identity.md`, Epoch keys) - for
the `device` class the account's own, or the own key of the one device a
self-message names (`DeviceSync.md`) - each of this shape:

```
{ "v": 1,
  "type": <content-type string>,
  "id":   <e2e id: what this message is called between the two ends>,
  "from": <sender fingerprint>,
  "to":   <recipient fingerprint: the account the letter is for; the sender's own for a self-message>,
  "sentAt": <unix milliseconds>,   // client send clock; drives ordering and the displayed time
  "replyTo": <id>,            // optional
  "after": <id>,              // optional: the message the sender's chat held last; see Ordering
  "knows": [<device id>, ...],   // to a contact: the recipient's devices the sender holds
  "auth": { "d": <the author device's id>,
            "c": <Ed25519 signature, CBOR bytes>,
            "p": <ML-DSA-65 signature, CBOR bytes>,
            "cert": <the author device's certificate, CBOR bytes - until the
                     recipient knows the device> },
  ... type-specific fields ...
}
```

**`auth` - who wrote it.** Nothing else in the path answers that question. A
delivery pass is *admission*: it says somebody the recipient issued a pass to
put this in their mailbox, not which of their correspondents it was. The seal
says only who may read. `from` on its own is a claim by the sender, so every
envelope carries the author's own proof: the id of the device that wrote it and
that device's two signatures over the ASCII bytes `bazarish-letter-v1` followed
by the CBOR of the envelope with the `auth` key removed. Hybrid, like every
identity statement here - both signatures must verify.

A receiver determines the author from the signature, not from `from`: the
signatures must verify under the keys of the named device's certificate
(`Identity.md`), that certificate's root is the author, it must be what `from`
claims, the account's card must not revoke the device, and `to` must be the
receiving account's own fingerprint. An envelope
that fails any test is consumed before it reaches a chat, a contact entry or the
user. Without this an admitted contact could put another contact's name on a
message and have it filed in that other conversation, and a revoked device could
go on writing in its account's name. Without `to` a contact could pass a
letter signed for it, a `chat.clear` among them, on to a third account, where it
would read as genuine.

**The certificate travels until the recipient knows the device.** Every message to
a contact carries `knows`: the ids of the recipient's devices whose certificates
the sender holds, at most the 32 newest (`kMaxKnownDevices`). A device attaches its certificate to its messages for a contact
until a message from that contact lists it in `knows`, and again whenever one
stops listing it - a contact that restored an older copy of its account forgets
devices, and says so in the next thing it writes. The first message of an exchange,
a contact request, always carries it. A reader takes a certificate from any
message once it verifies against the root `from` claims and the account's card
does not revoke the device; it reads `knows` only from a message it has
authenticated, so nobody but the contact can stop a certificate travelling.

A message from a device the reader holds no certificate for, carrying none, waits
(*Encoding*, above), and the reader sends that contact a `contact.knows`: a message
with nothing but `knows`, at most one per contact in a pass. The device that wrote
the waiting message sees itself missing from it and answers with its own
`contact.knows`, certificate attached; the waiting message is read when that
arrives. A reader never fetches a card to learn a device. The account's own
devices take each other's certificates from the server's list instead (`DeviceSync.md`).

Measured: **3401 bytes** for the device id and the two signatures, **11794** when
the certificate is included. Every message pays the first figure - a reaction and
a read receipt as much as a letter. The second is what the contact-request cap is
measured against (`api/ClientApi.md`): a request carries no pass and no card, so
its signature is the only thing that names the sender.

**The card - sent when it changes and after a long silence.**
What a contact needs to reach and trust an account is its card (`Identity.md`):
the destination and serving key, the epoch keys and the revocation. A destination
is not permanent: raising a new I2P key changes the address, and the account
issues a new serving sealing key with it. Whenever the account raises a new
destination or revokes a device, it sends every contact one `account.card`
message carrying the newest card, and a receiver takes it when it verifies
against the contact's fingerprint and is newer than the card it holds: it adopts
the routing, the epoch keys and the revocation together and persists them. The
card is signed by the root, so it does not matter which of the account's devices
carried it. The sender's queue keeps retrying a contact it could not reach, so the
update is not lost to one offline device. New epoch keys reach contacts the same
way, on the schedule of `Identity.md`, Epoch keys.

The resulting rule is: **after changing an address, tell everyone.** This message
is the only mechanism that restores a pair whose stored routing is stale: the only
path to a contact is the destination currently held for them. Sending outward
does not depend on one's own destination, so a moved account can always reach its
contacts; what it must not do is lose the obligation, which is why the fan-out is
a queue in the profile database that survives a restart and is cleared one
contact at a time, on success.

The queue is written once the server has taken the new address and keys and
the card naming them is published (`api/ClientApi.md`) - and it holds every
contact, plus the alias registry when
this account holds a name that resolves. Each contact on it is sent an
`account.card` letter that goes by the delivery rule of every outgoing message
(Delivery status, below): it waits in the outbox until the contact's server stores
it, and the contact leaves the queue when it does. The two kinds of entry report
differently, because the remedy differs:

- a **contact** whose server refused the update leaves a notice in that contact's
  own chat, saying the new details did not arrive, with a **Try again** beside it.
  One notice per contact, removed when the update is delivered;
- the **alias registry** is asked at once, again whenever the device connects to
  or registers with its server, and otherwise at most once an hour, silently,
  until it takes the new descriptor.

A client with no chat window (the daemon) lists the pending entries on its own
face, with the same retry.

A contact that missed the fan-out learns the card from ordinary mail. When more
than 30 days (`kMailRetentionDays`) have passed since the last exchange with a
contact, the next content letter to it carries an `account.card` message,
appended to the letter's array. An exchange is a letter received from the
contact, or a letter of ours that carries the card or the routing - the
fan-out's, a first reply's bootstrap, or this one - stored by the contact's
server. Whether a letter carries it is decided at each attempt, when the letter
is sealed, and only when the letter still fits the envelope with it; once a
letter carrying it is stored, the next ones go without it. An account with no
address of its own adds nothing.

### Content-type registry (v1)

| `type` | Delivery class | Purpose / payload |
|---|---|---|
| `text` | content | `text` - a plain text line. |
| `device.chat-pin` | device | One conversation pinned or unpinned, on every device of the account. |
| `contact.request` | contact | Carries a `bootstrap` block (`kind`, `epochs` - the account's current and next epoch keys, as the card publishes them -, `dest`, `servingKey`, `cardKey`, `pass`) plus `text`, and the author device's certificate in `auth`. The reader takes the `epochs` of a bootstrap only when a primary device wrote the message; otherwise it fetches the card (`Identity.md`, Epoch keys). The `dest` must be a b33. The first message; see `Contacts.md`. |
| `contact.accept` | content | Agreeing to a received `contact.request`: an empty-bodied message whose first-reply `bootstrap` delivers our descriptor + our pass to the requester, making the pair mutual contacts. The requester's client completes adding the contact automatically and surfaces a note. See `Contacts.md`. |
| `file` | content | `name`, `size`, `sha256` and `mime`, plus `data` - the bytes - when the file is at most `kMaxMediaBytes`. Without `data` it names a torrent in `torrent`, a folder's files in `files` and a video's frame in `poster`. Optional `text` and `partOf` (*Albums*). See `api/FileTransfer.md`. |
| `video` | content | A video the client plays: the `file` body of a `file` message, never a folder. Optional `text` and `partOf`. See `api/FileTransfer.md`, *Video*. |
| `file.seed` | content | `infohash`: asks the chat a torrent came from to seed it. A silent service message. See `api/FileTransfer.md`, *Seeding*. |
| `seed` | content | To a seeder: a torrent to keep and seed, `seed` = `{torrent, peers}`. See `Seeder.md`. |
| `seed.stop` | content | To a seeder: `infohash`, or `all: true`. See `Seeder.md`. |
| `seeder.state` | content | From a seeder: its service, quota and the files whose state changed. A silent service message. See `Seeder.md`. |
| `seeder.ack` | content | To a seeder: `ref`, the `seeder.state` taken. See `Seeder.md`. |
| `image` | content | A picture, carried inline: the bytes travel in the envelope. Its body block is named `image`. Optional `text` and `partOf` (*Albums*). |
| `audio` | content | A voice note, carried inline like `image`. Its body block is named `audio` and holds `durationMs`, `size` and the Opus bytes in `data`; the receiver draws the waveform from the audio. |
| `receipt` | content | `ref` (the read message's `id`). A **read** receipt - the recipient's client sends it only on a genuine read (the chat is open, the app window focused, and the message scrolled into the visible area), confirming the "green" delivery state below. `ref` is the newest read incoming id, so it acknowledges that message and every earlier one **the sender got as far as the recipient's server** (a read high-water); one that never arrived is not carried up by it. While a device is taking in the backlog it found on coming online, it sends no receipt and no `device.read`; once the backlog is in, it sends at most one receipt per conversation, and only for a read newer than what the account's other devices reported (`device.read`), since those devices have answered for theirs. Optional/toggleable. **Never sent about a contact request**: reading a request is not answering it, and a requester who learns that a stranger's client is running and has opened their message has been told something they never agreed to be told. Until the request is accepted, the requester's own plate stops at *delivered*. |
| `reaction` | content | A reaction to a message: `ref` (the target message's `id`), `text` (**at most 4 characters and 20 bytes** - enough for an emoji with a modifier or a joined pair; **empty removes** the reactor's reaction). Both limits are checked when sending and again on receipt, where an oversized one is dropped. One reaction per user per message - a new one overwrites the old at every recipient. A single sealed delivery to the peer. Clients render it as a chip on the target message. See *Reactions*. |
| `pin` | content | Pins or unpins a message in the conversation: `ref` (the message's `id`), `pinned` (bool), `incoming` (optional, true when `ref` names a message the sender received). See *Pinned messages*. |
| `bot.command` | content | A command invocation aimed at a bot: `command` (name, no leading slash), `args` (raw argument string). See *Bots & interactive messages*. |
| `bot.callback` | content | An inline-keyboard button press: `data` (the button's payload), `ref` (the `id` of the keyboard message). See *Bots & interactive messages*. |
| `bot.menu` | content | The commands a bot offers a contact: `menuId` (a random unsigned 32-bit integer) and `items` of `{ title, command }`. A client names the menu it holds in the `menuId` of what it sends back. A silent service message. See `Bots.md`. |
| `edit` | content | An in-place edit of a message the sender previously sent: `ref` (the target message's `id`), `text` (new text), `keyboard` (new inline keyboard, `[]` to clear). The recipient replaces its copy. Applied only to a message sent by `from`. See *Editing and deleting messages*. |
| `delete` | content | A delete-for-everyone of a message the sender previously sent: `ref` (the target message's `id`). The recipient removes its copy with **no tombstone** left behind. Scoped, like `edit`, to a message sent by `from`. Inside `device.message`, `incoming: true` names a message the account received. See *Editing and deleting messages*. |
| `chat.clear` | content | Asks the peer to clear the **whole** one-to-one conversation with the sender (no `ref`). The recipient's client wipes its transcript with `from` and leaves a single "cleared the chat" notice. The chat itself remains. The "clear for everyone" choice in the chat-info panel. |
| `chat.timer` | content | Sets the one-to-one conversation's auto-delete timer for both sides: `seconds` is one of 0 (off), 3600, 86400, 604800 or 2592000, and any other value is ignored. The recipient's client takes the same timer and leaves a "set the auto-delete timer" notice. See *Auto-delete timer*. |
| `avatar` | content | The sender's avatar pushed to a contact: `avatar` = `{ mime, data }`, `data` being the bytes of a square PNG/JPEG (a CBOR byte string, as in an `image`) compressed client-side to at most **500 KB**; an empty `data` removes it, and is sent only to contacts that were sent an avatar before. A silent service message - stored as that contact's picture, never shown as a chat bubble. Sent once the dialog is mutually established and re-sent to every contact when the avatar changes. See *Avatars and display names* and `Contacts.md`. |
| `status` | content | The sender's text status pushed to a contact: `status` = a UTF-8 string of at most **250 characters** and **500 bytes**, line breaks (U+000A) allowed and no other character of the set `api/SignInWithKey.md` forbids a consumer; an empty string removes it. A status outside these limits is ignored. A silent service message - stored as that contact's status, never shown as a chat bubble. Sent when and to whom an `avatar` is. See *Avatars and display names*. |
| `story` | content | A story: `expiresAt`, `text`, and `image` or `video`. A silent service message, never a chat bubble. See `Stories.md`. |
| `story.seen` | content | `ref`: the story a reader opened. A silent service message. See `Stories.md`. |
| `presence.schedule` | content | A `user` account's presence addresses and reader keys for the days ahead: `days` = a list of `{ d, dest, reader }`. A silent service message, sent between `user` contacts only. See `Presence.md`, The schedule. |
| `device.avatar` | device | Self-sync of the user's own avatar to their other devices: the same `avatar` block, stored through `POST /v1/messaging/self`. See `DeviceSync.md`. |
| `device.status` | device | Self-sync of the user's own status to their other devices: the same `status` field, stored through `POST /v1/messaging/self`. See `DeviceSync.md`. |
| `device.story` | device | The author's own story to its other devices: `id`, the `story` body and `audience`. See `Stories.md`. |
| `device.story-seen` | device | `ref` and `author`: a story this account opened. See `Stories.md`. |
| `device.contact-name` | device | Self-sync of a local contact rename to the user's other devices: `peer` (fingerprint), `name`. A purely local label, never sent to the contact. See `DeviceSync.md`. |
| `device.i2p-master` | device | Self-sync of the user's own I2P master key to their other devices: `i2pMaster` (base64), stored through `POST /v1/messaging/self`, so every device keeps the same personal address. Applied only when `from` is the user themselves. See `DeviceSync.md`, `Identity.md`. |
| `call.invite` | content | Places an audio call: `callId`, `media` (`audio`), `codec` (`opus`), `dest` (the caller's media b33), `key` (base64 per-call media key). See `api/Calls.md`. |
| `call.accept` | content | Accepts a call: `callId`, `dest` (the callee's media b33). See `api/Calls.md`. |
| `call.decline` | content | Rejects a call: `callId`, `reason`. See `api/Calls.md`. |
| `call.end` | content | Hangs up / cancels a call: `callId`. See `api/Calls.md`. |
| `call.ring` | content | A device of the callee's is showing the call: `callId`. What turns the caller's "invitation delivered" into "their device is ringing". See `api/Calls.md`. |
| `group.state` | content | From a group host only: no body, only the `group` block, sent when the recipient's `write` or `admin` changes and the host has nothing else to send. See `Groups.md`. |
| `group.reactions` | content | From a group host only: `reactions` = `[{ref, counts: {emoji: n}}]`, the reaction counts of relayed posts, batched, leaving out the recipient's own reaction. See `Groups.md`. |
| `group.members` | content | From a group host only: the member list of a `group` - `op` (`full`, `added`, `removed`, `none`), `names`, `total`, and `part` / `parts` on a full list, `you` naming the recipient. A silent service message. See `Groups.md`, *Member list*. |
| `group.members.ask` | content | To a group host: asks for the full member list. No body. See `Groups.md`, *Member list*. |
| `call.taken` | device | Self-sync: the device that answered or refused an incoming call, so the account's other devices stop ringing - `callId`; the device is the author. See `api/Calls.md`, `DeviceSync.md`. |
| `call.record` | device | Self-sync inside `device.message`: how a call ended on the device that owned it - `callId`, `incoming` (true when the account was called), `outcome` (`answered` / `declined` / `missed`); `sentAt` is the invitation's. Shown as a notice in the conversation; taken only from the account's own devices. See `api/Calls.md`, *Call record*. |
| `account.card` | content | The sender's card (`card`, CBOR bytes), signed by its root: new routing, new epoch keys, a revocation. Taken when it verifies against the sender's fingerprint and is newer than the card held. A silent service message, sent to every contact the account has agreed to. See *The card*, above, and `Identity.md`, Contact card. |
| `contact.knows` | content | Nothing but `knows`: sent by a reader holding a message from a device of the sender it has no certificate for. See *`auth`*, above. A silent service message. |
| `device.epochs` | device | The private halves of epoch keys, to the account's own devices: `epochs` = `[{n, g, by, pem}]`. Taken only from a primary device, and only keys a primary device made. See `DeviceSync.md`. |

### Forwarding

A message can be passed on to another chat. The forward is a **new message of the
forwarder's own**: their id, their signature, their delivery - carrying the same
content and one additive field:

```
"forwarded": true
```

Nothing else is added. The forward names no original sender, carries no chain of
who passed it on before, and proves nothing about who wrote the content: a
client can set the field on anything it sends. Recipients render it as a
"Forwarded" mark on the message, which is the whole of its meaning: the content
was passed on rather than typed here.

What travels is what the forwarding device holds: text always; a voice message and
a picture, which travel inside the message; a file sent as a torrent goes as the
same torrent with the same key, fetched or not (`api/FileTransfer.md`).

Two further fields are additive and may be carried by any content message:

- **`replyTo`** - the `id` of the message this one replies to. The recipient
  renders a quote of that message and, when it holds the original locally, a
  click jumps to it. A dead reference (the original was never received or was
  deleted) renders as a non-clickable quote. See *Replies*.
- **`after`** - the `id` of the newest message the sender's conversation held,
  in its own order, when this one was written. It places the message; see
  *Ordering and timestamps*.

A group host (`Groups.md`) adds three more, honoured only from it:

- **`group`** - the block every envelope of a group host carries: `kind`,
  `members`, `write`, `admin`, `at`.
- **`author`** - on a relayed post, the author's name in the chat. Ignored on a
  message without a `group` block.
- **`contactable`** - on a relayed post, whether its author accepts contact
  requests.

The registry is **open**: new rows are added here and implemented in clients.
No server, facade, federation or storage change accompanies a new row.

### Bots & interactive messages

A bot is an **ordinary identity** that
registers on a server like any client, accepts contacts and exchanges the same
`content`/`contact` envelopes. "Botness" lives entirely in Layer 2 - four
client-only pieces, all forward-compatible:

**Inline keyboard.** Any content message (typically `text`) may carry an
optional `keyboard` field: rows of buttons rendered under the message. A client
that does not understand it still renders the message body, so the field is
additive.

```
"keyboard": [
  [ { "text": "Ping", "data": "ping" }, { "text": "Time", "data": "time" } ],
  [ { "text": "Help", "command": "help" } ]
]
```

A button carries a label (`text`) and exactly one action:

| Field | Tap result |
|---|---|
| `data` | Sends a `bot.callback` to the message's sender with this `data` and `ref` = the keyboard message's `id`. |
| `command` | Sends a `bot.command` to the sender with this command name. |

**Commands.** A `bot.command` is the structured form of a `/name args` line;
clients dispatch both the same way. It lets a bot expose a command interface
without parsing free text (though a bot may do either).

**Callbacks.** A `bot.callback` reports a button press back to the bot, which
acts on the `data` and may reply (e.g. with a new message or a fresh keyboard).

**Menu.** A `bot.menu` lists the commands a bot offers, shown beside the
conversation, and every message a client answers it with names the menu it
holds.

Because all four are `content`-class deliveries, the server, facades,
federation and storage handle them like any other and never learn that a
conversation involved a bot. The full model is in `Bots.md`.

### Editing and deleting messages

A sender can revise a message it already sent with an `edit` (above): the
recipient finds the message whose `id` equals `ref` and replaces its `text` and
`keyboard` in place, marking it edited. It is the same primitive for two cases:

- **Bots** edit their own keyboard message on a callback - the behaviour in which
  a message changes in response to a button press - by sending an `edit` whose
  `ref` is the callback's `ref`.
- **Users** edit their own line, or the text of their own picture or file (its
  media stays): the client updates its local copy and sends an
  `edit` so the peer updates theirs. A message that never left - still in the
  outbox in a letter of its own and not on its way - is rewritten there with the
  new text and sent as the message itself, and no `edit` is sent.

A `delete` is the sibling primitive: the recipient removes the message whose `id`
equals `ref` outright, leaving **no tombstone** (a true delete-for-everyone). The client always removes its own copy; for a one-to-one message
it sends the `delete` so the peer removes theirs too. A message that never left -
still in the outbox in a letter of its own and not on its way - is withdrawn from
the outbox instead, and no `delete` is sent.

A delete on the user's own side reaches only the account's devices: the client
removes its copy and sends the `delete` in `device.message` (`DeviceSync.md`),
not to the peer. `incoming: true` there makes `ref` name a message the account
received from the peer; without it, `ref` names one the account sent.

A client applies an `edit` or a `delete` **only** to a message sent by the `from`
party (for a recipient, an incoming message from that peer); it must not
let a peer rewrite or remove messages it did not author. History of prior
revisions is not retained by the protocol (a client may keep its own).

### Replies

Any content message may carry a `replyTo` field naming the `id` of the message it
answers. It is a soft reference: the body is not duplicated. The recipient
resolves `replyTo` against its own transcript for that conversation and, if the
original is present, renders a clickable quote (author + a one-line preview) that
jumps to it; if absent, a static "(original message unavailable)" quote.
`replyTo` is protected only by the
end-to-end seal of the message that carries it - it is not separately signed,
because each recipient receives its own sealed copy.

### Reactions

A `reaction` sets the sender's emoji on a target message (`ref`).
Each user has at most one reaction per message: a new emoji replaces the previous
one, and an **empty** emoji removes it (a client may implement selecting the
current emoji again as removal). Reactions are state rather than history:
recipients store them keyed by `(conversation, target, reactor)` and render them
on the target message, never as a separate entry in the conversation. A reaction is a single
sealed delivery to the peer.

### Pinned messages

Both sides of a one-to-one conversation pin and unpin any of its messages with
`pin`; several messages may be pinned at once. A pin is state, like a reaction: the
recipient marks the message and shows nothing in the conversation. `incoming`
says whose message `ref` names, as in `delete`: true for one the sender received,
which is the recipient's own. A `pin` naming a message the recipient does not hold
is ignored. In a group only admins pin, and the host passes the pin on
(`Groups.md`, *Pinned posts*).

### Clearing a conversation

A user may clear a one-to-one conversation in two ways. **Only for me** wipes the
local transcript and leaves the chat row in place. **For everyone** additionally
sends a `chat.clear` to the peer; the peer's client honours it, wiping its own
transcript and leaving a single "cleared the chat" notice. This is a cooperative
request (the peer's client chooses to honour it), distinct from `delete`, which
removes a single message. A group chat is cleared only for me: see `Groups.md`, Edits and deletes.
Deleting a **contact** is a separate, local-only,
irreversible action: it removes the contact and the whole conversation from the
deleting device (the peer is not told).

### Auto-delete timer

A one-to-one conversation may carry an auto-delete timer. Either side sets it with
`chat.timer`, the other side takes the same value, and both show a notice of who set
it. Each device deletes **its own copy only**: nothing is sent when a message goes.
A message is counted from when it was sent on the sender's devices and from when it
was read on the recipient's, under the timer in force at that moment, so turning the
timer on does not touch what was already sent or read. Text, pictures, voice messages
and files expire; service notices do not. A client deletes a message when its time
comes, and checks for expired messages when a conversation is opened. In a group
the host sets the timer and every block carries it (`Groups.md`, *The `group`
block*); a member cannot set it, and a client ignores `chat.timer` from a group
host.

### Avatars and display names

A contact's **display name** and **avatar** are local, recipient-side facts.
Neither is part of the message stream, and a peer is never an authority on the
label or picture a recipient assigns to it.

**Display name.** A name is captured **once, at add time** and kept as a local
label:

- From an **invite**, the descriptor carries an optional `name` (percent-encoded,
  `api/FederatedResolve.md`) the inviter advertises; the adder adopts it.
- From an **alias**, the alias the user typed becomes the name.

Thereafter the name is **static**: it is never re-fetched and never transmitted to
the peer. The user may rename a contact
at any time, but that rename is **local only**, mirrored to the user's *own* other
devices via a `device.contact-name` self-message (`DeviceSync.md`) and to no one
else.

**Avatar.** A user's own avatar is chosen locally, cropped **square** and
compressed (PNG/JPEG) to at most **500 KB** before it leaves the device (the
protocol rejects a larger one). Its bytes are a CBOR byte string, as a picture's
and a voice message's are, so an avatar at that limit fits the 512 KiB message
limit signed and sealed. It travels as a silent `avatar` service message -
stored as the sender's picture, never rendered as a chat bubble:

- **On establishing a dialog** - exchanged symmetrically the moment the dialog is
  mutually established: the reply that accepts a contact request carries the
  accepter's avatar, and the original requester sends theirs on receiving that
  acceptance. A bare `contact.request` never carries an avatar and never triggers
  an automatic avatar reply, so nothing of a user's picture reaches a party who
  has not yet been accepted (`Contacts.md`).
- **On change** - re-sent to every established contact, best-effort, with no
  user-visible send error.
- **To the user's own devices** - via a `device.avatar` self-message
  (`DeviceSync.md`).

**Status.** An account's status - a user's, a bot's or a group's - is a short
text, empty until its owner sets one, limited to **250 characters** and
**500 bytes** of UTF-8, with line breaks allowed. It travels as a silent
`status` service message on the same three occasions as the avatar - on
establishing a dialog, on change and, as `device.status`, to the account's own
devices. An empty `status` removes it, and is
sent only to contacts that were sent a status before.

### Forward compatibility

A client that receives a `type` it does not know **must not** crash or drop the
message. It acknowledges receipt and surfaces a placeholder that names the type
and says this version does not support it, keeping the message body so that a
later client version can render it. `v` gates breaking changes to the envelope shape
itself; unknown `type` within a known `v` is a soft, recoverable condition.

Namespacing is dotted (`call.invite`) so related signals
group and a client can pattern-match a family (`call.*`) it partially supports.

### Ordering and timestamps

Every content envelope carries `sentAt` as a **unix millisecond** timestamp,
stamped by the sending client from its own clock at send time. It sits inside the
sealed body, under the authorship signature, and it is the single source of truth
for both the message's displayed time and its position in the conversation.

Clocks on two devices disagree, so `sentAt` alone can put a reply above the
message it answers. Every message therefore gets an **order key**, and the time it
shows stays its `sentAt`:

- **A message written here** gets the later of its `sentAt` and one millisecond
  after the newest message of the conversation, and carries that message's `id`
  as `after`.
- **A message that arrives with `after`** naming a message the conversation holds
  gets the later of its `sentAt` and one millisecond after that message.
- **A message that arrives without a usable `after`** gets the later of its
  `sentAt` and one millisecond after the newest message from the other side as
  seen from it: after the recipient's own newest message for one from the
  contact or the group, after the newest message from the contact or the group
  for one the account wrote on another device.

The local arrival clock stands in only for an envelope that carries no `sentAt`
at all.

Two things disturb the order before the reader sees it, and each is repaired
where it happens:

- **In flight.** The duration of a send is set by I2P, and each message travels
  its own way, so two messages written half a second apart can reach the
  recipient's mailbox seconds apart and in either order. The recipient repairs
  this by sorting on `sentAt`.
- **In the mailbox.** A mailbox returns its waiting items in the order it received
  them (`api/ClientApi.md`), so a burst is fetched in the order it arrived.

The order key is stable and the conversation is kept sorted by it, so a message
written long ago and delivered only now appears right under the message it was
written after. Such a message can therefore appear above the visible part of
the conversation, and noticing it is not left to the reader: the unread mark is
kept as a high-water over *stored* rows, in the order they were received, so a
late arrival is unread whatever its timestamp says.

The bound exists because two clocks are compared. A reply written a second after
a question, by a clock a second and a half behind the asker's, would otherwise
land above the question it answers. Ordering by the sender's clock has one more
consequence: a correspondent whose clock is wrong (or who lies about it) places
their own messages wrongly among themselves, and nothing but their own signature
backs the time.

## Delivery status

An outgoing message passes through four states. Each is asserted by a different
party, so a state reports exactly how far the message has travelled and on whose
authority.

| State | Definition | Asserted by |
|---|---|---|
| **queued** | The message waits in the sending client's outbox for its turn: an earlier message to the same recipient is under way, the way to the recipient is closed, or the sending device has no network. | The sending client (local knowledge). |
| **in flight** | An attempt is under way: the sending client makes ready the address the message leaves from, transfers it to the recipient's serving destination and waits for it to answer. | The sending client (local knowledge). |
| **stored** | The envelope is held in the recipient's mailbox. | The recipient's server, in a confirmation signed over the delivery id and returned in the reply on the same stream (`api/Federation.md`). The client dials from an address that accepts no inbound connections, so the reply is the only path available to a confirmation. |
| **read** | The recipient has read the message. | The recipient's client, in a read `receipt` content message. Optional: a client may be configured not to send receipts. |

The presentation of these states is a matter for each implementation; what is
common is the states and their sources.

The first three states are established by the sender without cooperation from the
recipient's client. **stored** is an authenticated statement by the recipient's
*server*, not by the recipient. Only **read** requires the recipient's client to
participate, and it denotes a read rather than an arrival. A read receipt carries
the `id` of the newest message read; the sender applies it to that message and to
every earlier message it sent that peer **which reached the recipient's server**.
A message that never reached it retains its state: a later message being read is
not evidence about an earlier one that was never delivered.

The sending client delivers each message itself. Everything it sends - to a
contact's server or to its own account's mailbox, a message the user sees or a
control message such as an acceptance, a schedule, a receipt or an avatar - goes
through one outbox, which keeps it until the recipient's server has answered,
across a restart included. The protocol fixes the following:

- A refusal of the pass or of the size is final; repeating the delivery does not
  change the outcome. A full mailbox or a rate limit is transient: the same
  delivery is accepted later.
- A `delivered` response that carries no verifiable signature over the delivery id
  that was sent is not a delivery. The attempt is treated as unanswered.
- An unanswered attempt does not end a delivery. The next attempt is made on a
  leaseset of the recipient's that is newer than the one the unanswered attempt
  used (`api/Federation.md`), so a recipient that restarted is not dialled again
  on the leaseset its previous process left in the netDb.
- The outbox keeps a message unsealed, inside the profile database, and seals it
  anew at every attempt: to the recipient's epoch key current at that attempt, or
  to the own key of the device a self-message names. A message for a recipient
  whose current epoch key the sender does not hold waits until it arrives
  (`Identity.md`, Epoch keys), and a self-message for a device that is revoked is
  withdrawn.
- A call signal is worth sending only for a while (`api/Calls.md`); one that
  waits longer is dropped from the outbox and reported as out of date.
- Repeating a delivery is idempotent. The delivery id is derived from the message
  and the recipient mailbox, so a server that has already stored the envelope
  recognises the repetition and stores no second copy. A delivery whose answer
  was lost is therefore simply sent again.

## Files: carried when small, otherwise sent as a torrent

A file of at most `kMaxMediaBytes` (*Size*) is **carried**: the `file` message
holds `{name, size, sha256, mime, data}`, the bytes travel and are kept like a
picture's, and nothing is requested or served. The receiver checks `size` and `sha256`
against `data`; a message where they differ is refused. A carried file is
echoed to the sender's other devices with its bytes and may be kept in Saved
messages. A file sent as a torrent is echoed to them with its torrent
(`DeviceSync.md`).

A larger file or a folder never enters a mailbox envelope or any storage on a
server. The message names an encrypted torrent - `{name, size, sha256, mime,
torrent}` - and the bytes go between the clients over I2P (`api/FileTransfer.md`).
A seeder the sender uses keeps the ciphertext available while the sender is
offline (`Seeder.md`).

For a picture or a voice note the path is fixed: always inline. For a file the
sender chooses by size alone, once, when it sends: carried up to
`kMaxMediaBytes`, a torrent above it. A message over the limit is refused by the
client before sending (*Size*), and the server's `MESSAGE_TOO_LARGE` is a final
refusal.

## Calls

Call signaling (`api/Calls.md`) is exactly Layer 2 content: `call.invite`,
`call.accept`, `call.decline`, `call.end` are `content`-class deliveries the
server relays as ordinary opaque envelopes. Media itself flows peer-to-peer
over a one-time hidden-network tunnel and never touches a server. A call is a
family of content types.
