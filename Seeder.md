# Seeder

A seeder is an account of kind `seeder` (`Identity.md`, Contact card) that keeps
and seeds the torrents its users send, so a file stays available while its sender
is offline. It is added as a contact by its invite and is written to like a bot
(`Bots.md`). It holds no file key: an encrypted torrent stays ciphertext at the
seeder.

## Service

The seeder's operator decides whom it serves. An account is in one of three states:

| `service` | Meaning |
|---|---|
| `pending` | Added as a contact and waiting for the operator. Files are refused. |
| `active` | Files are taken and seeded. |
| `suspended` | Files are refused; the files already held stay and are not seeded. |

The operator sets two limits per account: a quota in bytes and a file limit, the
most files the account may hold. An account may also be removed, with every file it
has at the seeder.

## Sending a file to the seeder

When a client sends a file over a torrent in any chat but a seeder's, it hands the
torrent to every seeder that serves it (`service` `active`). For each seeder it makes
a new destination of that file's own:

- the `file` message to the chat carries the b32 of each such destination in
  `torrent.peers` (`api/FileTransfer.md`);
- each seeder gets `seed`, `{"seed": {"torrent": <base64 .torrent>, "peers": [<b32>],
  "keys": <base64 private keys>}}` - the torrent's metainfo, where its data is, and
  the destination to seed it from. No key and no name.

A seeder that takes the file brings that destination up at once, fetches the data
from it, seeds it from it and announces the torrent from it on the public I2P
trackers, for as long as it holds the file. Keys that are not a destination refuse
the file as `refused`.

A torrent whose `.torrent` is larger than `kMaxMediaBytes` is not handed to a
seeder.

`seed` may carry `until`, a Unix time in milliseconds. Such a file is not evicted
before `until`, and is deleted at `until`. The seeder takes `until` at most 3 days
ahead of its own clock. When the files held until a later time leave no room for a
new one, the new one is refused as `no-room`.

The seeder takes a file into the account's quota, its data and its `.torrent` both
counted, and into its file limit. When either limit is reached, it deletes the
account's least wanted files until the new one fits under both. A file is wanted when
the seeder takes it, when the account sends `seed` for it again, and when the seeder
uploads any of its data to a peer; the least wanted file is the one wanted longest
ago. A lower limit set by the operator deletes the same way. A file larger than the
whole quota is refused, and so is every file while the file limit is 0. It fetches
the data from `peers`. While the data has no peer, it asks again every 30 seconds and
sends the account `file.seed` at most every 10 minutes.

## The account's other devices

Once the seeder's server has signed for `seed`, the device that sent it tells the
account's other devices in `device.message` (`DeviceSync.md`), under the same `id`:

```
{ "type": "seed", "file": {"infohash", "name", "mime", "size", "encrypted"} }
```

Every device shows the file in the seeder's chat and can delete it. The device that
deletes it sends `seed.stop` and, once the seeder's server has signed for it, `delete`
in `device.message`. A `seed` still undelivered is withdrawn instead, and the other
devices never hear of it. The seeder never gets this form of `seed`, and a video
story's torrent has none.

## Stopping

`seed.stop` with `infohash` drops one file; with `{"all": true}` it drops every file
of the account. A client sends it when the user deletes the file's bubble in the
seeder's chat, clears that chat, or removes the seeder from contacts.

The seeder's chat may carry an auto-delete timer (`Messages.md`, *Auto-delete
timer*). The seeder takes `chat.timer` and deletes each file the timer's length
after taking it.

## The seeder's state

`seeder.state` is a silent service message from the seeder:

```
{ "service": "active", "used": <bytes>, "quota": <bytes>,
  "files": [ {"infohash", "state", "percent", "peers"}, ... ] }
```

`files` names only the files whose
state changed since the last `seeder.state`, at most 256 of them:

| `state` | Meaning |
|---|---|
| `connecting` | Waiting for a peer that holds the data. |
| `fetching` | Fetching; `percent` of the data is in. |
| `seeding` | Whole and seeded; `peers` are connected now. |
| `paused` | Held and not seeded while the service is suspended. |
| `too-large` | Refused: larger than the whole quota, or the file limit is 0. |
| `refused` | Refused: the service is not `active`. |
| `evicted` | Deleted to fit a newer file or a lower limit, or at its `until`. |
| `no-room` | Refused: the files held until a later time fill the quota or the file limit. |

The client answers each `seeder.state` with `seeder.ack` (`ref` = its `id`). The
seeder sends its next state only after something comes from the account - the ack
or any other message - so an offline account finds at most one waiting.

## Messages

| `type` | Direction | Payload |
|---|---|---|
| `seed` | account -> seeder | `seed` = `{torrent, peers, until?}` |
| `seed.stop` | account -> seeder | `infohash`, or `all: true` |
| `seeder.state` | seeder -> account | as above |
| `seeder.ack` | account -> seeder | `ref` |
