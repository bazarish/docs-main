# Threat model

This document names what Bazarish protects, who can act against it, and what each
of them learns and can do. The mechanisms are specified in the documents it
links. The parties come in order of what they can take: first those the user does
not choose, from a device in other hands to the parties that see only traffic, then
those the user chooses to trust, ending with a gateway.

## Assets

- **Content**: message bodies, pictures, voice notes, files and call audio.
- **The contact graph**: who corresponds with whom.
- **Co-location**: which users one server hosts.
- **Network location**: the IP address of a user's device.
- **Keys and local state**: the account's root key, each device's own keys, the epoch keys and the account database on a device.

## Assumptions

- The primitives in `README.md`, Cryptography, are secure as OpenSSL implements
  them.
- A device runs an unmodified client and is under its user's control.
- I2P hides which router operates a destination from anyone who cannot observe
  enough of the network to correlate traffic at both ends of a tunnel.
- A server operator is relied on to store mail and hand it over. The operator is
  not trusted with content, the contact graph or co-location.

## A device in other hands

Every device has keys of its own, certified by the account's root
(`Identity.md`). A **primary** device also holds the root, in its account
database and under no passphrase of its own; a **secondary** one does not. The
account database is SQLCipher, opened with a key sealed under the user's
passphrase by Argon2id (`client-qt/docs/AccountStorage.md`); the passphrase is
optional, and without it the database opens for whoever holds its files.

Whoever opens the database of a **secondary** device reads and writes as the
account, keeps its contacts and sees its presence. It cannot add, revoke or
export a device, raise a new address, sign in to a site with the key or change an
alias, because the root is not on it, and the server service refuses it deleting
the account or moving it to a new address (`DeviceSync.md`).

Whoever opens the database of a **primary** device holds the root and is the
owner: it can do everything the owner can, the owner's other devices revoked
included. There is no recovery code.

A primary device that remains revokes a lost one (`DeviceSync.md`, Revocation).
From then on the server refuses the revoked device, the account's other devices
ignore it, and new epoch keys go only to the devices that stay. The revocation
reaches each contact when that contact next comes online and takes in its mail
or the card; until then the contact accepts what the revoked device signs.

**What a stolen key reads.** Mail is sealed to an epoch key that lasts 30 days.
A device erases an epoch key's private half 30 days after its epoch ends, and a
server deletes every mailbox item 30 days after it arrived (`api/Storage.md`).
Keys taken from a device therefore open what was sealed to the epochs that device
held - at most the current one, the next one and those that ended within the last
30 days - and nothing sealed to an epoch whose key it had already erased. A backup
or a pairing bundle carries only the keys the device still keeps: keys due for
erasure are erased before any bundle is made, and an import drops any it finds.
A backup written earlier holds the keys that were kept when it was written, so
whoever takes it with its password opens what those keys open.

The files a client keeps beside the account database - a file kept in the app as
its torrent's ciphertext, and the notes on a file that plays while it comes - are in
the account's file store. With `key = HMAC-SHA256(secret, "bz-filestorage")`, where
the secret is a random value in the account database, every byte there goes through
AES-256-CTR under `HMAC(key, "cipher")`, each file under a stream of its own that
starts at `HMAC(key, "iv" || its name)`, a note rewritten whole with a fresh nonce added
after the name; a file whose name is never read back is named
`HMAC(key, "name" || the message id)`. A torrent's metainfo, magnet link and record
of the pieces in are kept in the account database. A disk taken from a device whose
database is under a passphrase therefore shows neither which message a stored file
belongs to nor which torrent it holds, to anyone who knows the message id or holds
the torrent's public ciphertext. Without a passphrase the secret opens with the
database. A file saved to a place the user chose, a folder or plain torrent fetched
into one, and the part of it still coming are plain files there.

The history already on a device is not under any of these keys: the transcript is
kept decrypted inside the account database, which only its passphrase protects.
A deleted message, and the old text of an edited one, is overwritten in the
database and taken out of its write-ahead log in the same step. The secrets the
code holds as raw key bytes - session and epoch keys, the plaintext it opens -
are wiped after use. A private key while it is PEM or DER text (as it is read,
saved or packed into a backup), a passphrase as it comes from the input field,
and copies of a message's text elsewhere in the app's memory are dropped, not
guaranteed to be wiped.

Pairing a device takes a one-shot destination, a key in the link and a four-digit
code. Without the key no guess is counted, and ten wrong codes under it take the
destination down; the code and the account travel sealed under the key, so a
gateway on either side reads neither (`DeviceSync.md`, Enrollment).

## The user's own server

The messaging server and the server service serve the account. They learn:

- the account's fingerprint, its contact card, and when it registered and
  delegated its destination;
- the destination they operate for it, with that destination's serving sealing
  key and signing key;
- the number of the account's devices and of the delivery passes it holds, which
  is its number of contacts;
- the arrival time, size and delivery class of every item in its mailbox;
- which of those items a device holds without acknowledging them, at most 32,
  because its held wait for mail names them (`Messages.md`, Encoding);
- that a pass registered right after a contact request belongs to that request
  (`Contacts.md`, Residual disclosure to the server).

They do not learn content. A delivery envelope names a mailbox and a pass and
never the sender (`api/Federation.md`). The server initiates no connections and
carries no outgoing mail, so it does not learn whom the user writes to
(`Architecture.md`, Trust boundaries).

The server can refuse service, delay or drop mail, and confirm a delivery it then
discards. A read receipt is the only end-to-end proof of arrival (`Messages.md`).
The server cannot publish anything in the user's name: the contact card is
signed by the account's root, which only the user's primary devices hold.

A user opens the server service's portal in a browser to finish registration on a
moderated server. The portal sees what the browser's connection shows
(`api/ServicePortal.md`).

## A correspondent's server

When the user writes to a contact, the contact's server learns that an item
arrived from a destination the sending client holds for that one correspondent,
with that correspondent's pass. It can link the items that present one pass. It
does not learn who sent them (`api/Federation.md`). A contact request arrives from
an address that has carried nothing before it.

## Several servers together

Nothing a contact receives is shared by two users of one server, so cards and
invites collected from several users do not show that one server hosts them
(`api/InviteAnonymity.md`). Two cases are known:

- A group host delivers to all its members from one address. A server that holds
  several members learns that they share a group, not which group (`Groups.md`).
- A gateway linked to its operator's server lets its users tell from latency
  which recipients that server hosts (`api/InviteAnonymity.md`, No local
  delivery).

## A network observer

An observer of a device's link sees I2P transport traffic. A device without a
network database also fetches a reseed over https (`api/Facade.md`). The observer
does not see which destinations the device talks to or what it carries.

Through a gateway the observer sees TLS to the gateway's host instead
(`bazarish-server/gateway/PROTOCOL.md`, Cover). While the user is active it
sees bursts of page and resource requests over up to six connections, with
read pauses between them, the shape of browsing one host; real traffic takes
the place of a burst and is not added to one. While the user is idle it sees
one WebSocket that stays open, with a ping of a drawn length after a silence
drawn afresh each time: between 30 and 70 s while the app is in front, between
120 and 240 s in the background. Every
message inside the WebSocket is padded: for messages up to
1.5 KB the length of a record tells nothing, above that only a lower bound. A
call's media goes in records sent in random slots whose spacing drifts over the
call, each carrying one or two voice frames padded to a small random size, with
fillers of widely spread sizes in empty slots between them; over a simulated
ten-minute call that is about 11 to 21 KB/s, per second between p5 and p95,
varying over the call (`bazarish-server/gateway/PROTOCOL.md`, Media pacing).
What still shows is when traffic flows and how much of it (a call is a stream
of small records for as long as it lasts; a file transfer is volume), and when
the device changes network. The
client's TLS handshake is Chrome's (its ClientHello, a WebSocket offering
`http/1.1` and a page offering `h2,http/1.1`, session resumption), pinned to one
Chrome release: a client that falls behind Chrome's releases shows an older
Chrome. On Windows the handshake is still OpenSSL's, not a browser's.

An observer can block I2P or the reseed. The router can reach I2P through a SOCKS5
proxy, and a device can start from any https reseed it is given
(`client-qt/docs/I2pRouter.md`).

An observer on the path of the reseed fetch (the device's ISP, its Wi-Fi, the
SOCKS5 proxy) can answer it with an archive of its own. The router checks neither
the https host's certificate nor the archive's signature, and each router in the
archive carries only its own signature, which the observer makes for routers it
runs as easily as anyone. A router that loads such an archive knows only the
observer's routers and builds its tunnels through them, so the observer can link
the device to the destinations it uses. This is open whenever the router starts
knowing too few routers, the first start included. It is a minor risk,
accepted: it is how the stock i2pd router reseeds by default (`api/Facade.md`).

A reseed host sees the IP address of each device that fetches from it, and
when. The reseed a descriptor names is chosen by the server's operator, so
whoever runs it learns the IP address of each device that starts from that
descriptor, at the moment it is about to register. When the descriptor names
none, or none of those it names produced a network database, the router turns
to the public hosts built into i2pd. Each of them sees the IP address and the
time, as for any i2pd router, and nothing that marks the device as Bazarish:
the request is the stock router's (`client-qt/docs/I2pRouter.md`).

## I2P routers

A router that carries a tunnel sees encrypted traffic between its neighbours.
Every published destination is a b33, so a floodfill holds only encrypted lease
sets and cannot list the destinations behind them (`Identity.md`). Tunnel length
is the user's setting; call media always uses one hop (`Architecture.md`, decision
6b), so the router next to a caller sees the caller's IP address and the call's
stream, and routers next to both callers can tell by timing who is calling whom
(`api/Calls.md`, Tunnels).

## The facade

The facade relays two sealed tunnels, one to each backend. It learns the flow of
each device: a stable source address, the time of each request, its padded size
and which backend it is for. It does not learn whose flow it is or what it carries (`api/Facade.md`, What the facade still
knows). It holds no key of the server or of a user.

## Anyone with a descriptor

A descriptor is enough to fetch the card and send a contact request. Neither
names a presence address, so it tells nothing about when the user is online. The
card shows the ids of the devices the account has revoked, how many revocations
there were, and the id of the primary device that made its epoch keys
(`Identity.md`, Contact card). Requests are
bounded per destination: 3 a minute, 30 waiting, and one a day from each sending
address (`api/Federation.md`, Limits). A destination answers a card fetch for its
own user only (`Contacts.md`).

## The alias registry

The registry binds names to owner keys, and an owner key points its name at a
descriptor in a sealed record (`api/AliasRegistry.md`). Anyone with the log sees
slots, terms, transfers and owner keys, and learns a name only by guessing it; a
relay also sees which slots and cells are read, from one-time destinations. The
master sees deposits and their amounts and the timing of every op. Names are
paid for with blind tokens, so the master cannot tell which deposit paid for
which name, nor which names are one account's; what is left to it is the timing
of ops.

The registry cannot point a name at a descriptor its owner did not sign. A name
with a word resolves only with that word. The registry is not on the delivery
path: a contact added once is reached without it.

## A torrent swarm

An encrypted torrent is announced on the public I2P trackers
(`api/FileTransfer.md`). Anyone there sees its info hash, its Padme length, its
sealed name and the b32 of every destination that seeds or fetches it, and can fetch
its ciphertext. The key travels only in the message. A seeder knows the accounts it
serves and, per account, the info hash and length of each torrent and when it came;
it holds neither key nor name (`Seeder.md`).

## A group host

The host of a group knows every member's fingerprint and name and every post with
its author. Authorship inside a group is the host's statement. Members see the
member count and each other's names in the chat (`Groups.md`).

## A site that accepts sign-in with the key

A site the user signs in to with the account key learns the account's fingerprint
(`api/SignInWithKey.md`). Two such sites can link their visitors by it.

## A contact

A contact holds the user's descriptor and card. It may write within its pass, at
most 120 messages a minute (`Contacts.md`). The user stops a contact by revoking
its pass. A contact listed as a presence reader sees the user's status and typing
while it watches. A contact holds the presence schedule it was last sent, up to 14
days ahead: one removed, blocked or past the 100 readers stops being a reader at
once, and until that schedule runs out can still tell from the network database
when the user is online (`Presence.md`, What anyone learns). The card names no server, so
a contact cannot tell which server hosts the user, nor how many devices the user
has. A letter that does not open, or that is signed by a device the user's card
revokes, is let go and leaves a note in that contact's conversation; at most 32
entries wait unacknowledged for a key or a device's certificate, and those beyond
are let go the same way (`Messages.md`, Encoding).

## A gateway

A gateway is optional and chosen by its user, and it is a trusted node: the
user's own or a friend's, as the client says when it offers one. It carries the
client's I2P traffic and sees the client's IP address and every destination the
client dials and publishes (`bazarish-server/gateway/PROTOCOL.md`, Trust). A
client that runs its own router uses no gateway. A gateway link can come from
anyone, so a client asks before it takes one and checks the gateway before keeping
it.

For presence it holds, for each day it serves, that day's presence address as a
delegation, the day's reader keys of up to 100 contacts and the account's reader
secret for the day (`Presence.md`, Through a gateway). It sees when the account and
the contacts it watches are online on those days. The seed they come from never
reaches it, so a gateway the user has left learns nothing about the days after.

A device watches every contact on its screen from one watching address
(`Presence.md`, Watching). A gateway that carries the traffic of two of those
contacts sees watches from one address reach both, and so learns that the two
share a contact, without learning who it is. Their gateways are their own choice,
so this is part of the trust a user places in a gateway.

## Outside this model

- An adversary that observes enough of I2P to correlate a device's traffic with
  the destinations it uses.
- A modified client, or a device controlled by someone other than its user.
