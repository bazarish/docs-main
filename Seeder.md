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

The operator sets a quota per account. An account may also be removed, with every
file it has at the seeder.

## Sending a file to the seeder

When a client sends a file over a torrent in any chat but a seeder's, it hands the
torrent to every seeder that serves it (`service` `active`):

- the `file` message to the chat carries each such seeder's `host` in
  `torrent.peers` (`api/FileTransfer.md`);
- each seeder gets `seed`, `{"seed": {"torrent": <base64 .torrent>, "peers": [<b32>]}}`
  - the torrent's metainfo and where its data is. No key and no name.

The client shows `seed` in the seeder's chat as an outgoing file bubble marked
"sent automatically", with the original name and size that it knows itself.

The seeder takes a file into the account's quota, its data and its `.torrent` both
counted. When the quota is full, it deletes
the account's oldest files, in the order it took them, until the new one fits. A
file larger than the whole quota is refused. It fetches the data from `peers` and
seeds it from the account's own seeding destination, whose b32 is `host` in its
state. While the data has no peer, it asks again every 30 seconds and sends the
account `file.seed` at most every 10 minutes.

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
{ "service": "active", "host": <b32>, "used": <bytes>, "quota": <bytes>,
  "files": [ {"infohash", "state", "percent", "peers"}, ... ] }
```

`host` is present while `service` is `active`. `files` names only the files whose
state changed since the last `seeder.state`, at most 256 of them:

| `state` | Meaning |
|---|---|
| `connecting` | Waiting for a peer that holds the data. |
| `fetching` | Fetching; `percent` of the data is in. |
| `seeding` | Whole and seeded; `peers` are connected now. |
| `paused` | Held and not seeded while the service is suspended. |
| `too-large` | Refused: larger than the whole quota. |
| `refused` | Refused: the service is not `active`. |
| `evicted` | Deleted to fit a newer file. |

The client answers each `seeder.state` with `seeder.ack` (`ref` = its `id`). The
seeder sends its next state only after something comes from the account - the ack
or any other message - so an offline account finds at most one waiting. A client
shows a notice when `service` changes, and in the chat header the service and
`used` / `quota`.

## Messages

| `type` | Direction | Payload |
|---|---|---|
| `seed` | account -> seeder | `seed` = `{torrent, peers}` |
| `seed.stop` | account -> seeder | `infohash`, or `all: true` |
| `seeder.state` | seeder -> account | as above |
| `seeder.ack` | account -> seeder | `ref` |
