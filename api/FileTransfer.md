# File transfer

A file of at most `kMaxMediaBytes` travels inside its message (`Messages.md`,
*Files*). A larger file or a folder travels as a **torrent** between the clients
over I2P: the message names the torrent, and the bytes go from peer to peer.
Nothing is stored on the messaging server.

```
 sender                                                     recipient
 ------                                                     ---------
 build an encrypted torrent of the file
 seed it from a one-time destination
 file {name,size,sha256,mime,torrent} ----------------->    file bubble, "Save"
                                                                  |
              <------------- file.seed {infohash} ----------------+
              <============ BitTorrent over I2P ====================
                                                            verify pieces, then sha256
```

## What the message carries

```
"file": {
  "name": ..., "size": <plaintext bytes>, "sha256": <plaintext digest>, "mime": ...,
  "torrent": { "infohash": <hex>, "key": <hex>, "peers": [<b32>, ...], "dht": {"host", "port"} },
  "files": [ {"path", "size"}, ... ],
  "poster": <JPEG bytes>
}
```

- `infohash` - the torrent's BEP 3 info hash.
- `key` - 32 random bytes, the file key of an encrypted torrent. A plain torrent has
  no `key`.
- `peers` - up to 8 b32 addresses that hold the data: the sender's seeding
  destination and the destinations of the seeders serving the sender (`Seeder.md`).
- `dht` - a group host's DHT node, where the peers of a file posted in a group are
  found (`Groups.md`). A file in a one-to-one chat has none.
- `files` - a folder's files in order, each path `/`-separated UTF-8. A single file
  has none; a folder's `mime` is `inode/directory`.
- `poster` - a frame of a video sent as a torrent, a JPEG of at most
  `kMaxPosterBytes` (32 KiB). It counts against the room beside a caption. A
  forwarded or re-shared file keeps it. The receiver drops a larger one and keeps the
  message.

`sha256` is over the plaintext, the files' bytes one after another for a folder. A
plain torrent taken from elsewhere carries no `sha256`; its pieces are its only
check.

## Encrypted torrent

Every file sent in a chat travels as an encrypted torrent:

- Content: AES-256-CTR under `HKDF-SHA256(key, info "bazarish torrent content v1")`,
  the counter at byte offset / 16, so any piece encrypts and decrypts on its own.
  Pieces are hashed over the ciphertext, and the plaintext `sha256` is checked
  when the fetch is whole.
- Name: `bazarish-encrypted-` followed by base64url of the UTF-8 name sealed with
  ChaCha20-Poly1305 under `HKDF-SHA256(key, label "bazarish torrent name v1")` and a
  random nonce. A client holding the key shows the original name.
- Length: one single-file torrent over all the files one after another, padded to
  the Padme length (Nikitin et al., PURBs, 2019). A peer sees neither names, count nor
  sizes of a folder's files; the `files` list in the message lays the stream out on
  disk.
- Announced like any torrent: on the public DHT and the public I2P trackers, from
  its own one-time destination. Peers also come from `peers` and `dht` in the
  message.

Each torrent is seeded from its own one-time destination, so torrents are not
linked by address. A received file passed on to another chat is the same torrent
with the same key: its message names only the destination of the device passing it,
and everyone who holds it seeds one swarm.

The receiver of an encrypted single file keeps it in the account's file store as
the torrent's ciphertext, encrypted again under the account's own key
(`ThreatModel.md`, A device in other hands); it is written out as plaintext only
where the user saves it. A folder, and a plain torrent, is saved where the user
chooses before it is fetched.

## Seeding

- The sender seeds a file for one hour after sending it. A peer taking data in the
  last 5 minutes of that hour moves its end an hour on.
- A torrent made or added in Downloads is seeded with no term. The user switches any
  seeded torrent between the one-hour term and no term.
- The user stops seeding a file by hand, from the message or from Downloads.
- `file.seed` (`infohash`) is a silent service message to the chat the file came
  from. A client sends it when the user saves the file, and again at most every
  10 minutes while the fetch has no peer. The sender seeds the file again for an
  hour if its data is still there and says nothing back. A group host passes it to
  the author of the newest post with that file. For the account's own file, sent
  from another of its devices, the ask goes to the account's own devices instead
  (`DeviceSync.md`).
- A fetched file is seeded for 5 minutes after it is whole. The account's own file
  fetched by another of its devices is seeded as the sender seeds it: an hour, on
  every `file.seed` again, and until the user stops it.
- Seeded data is checked every 10 seconds. A file that is gone ends its seeding as
  *moved or deleted*; a file of another size or written after it was shared ends it
  as *changed or damaged*. Seeding resumes only when the user names a new place for
  the data and its bytes there match the file's `sha256`.
- A seeder holds the ciphertext for as long as its quota and the user's timer allow
  (`Seeder.md`).

## Video

A `video` message carries the same `file` body as a `file` message
(`Messages.md`). The client plays it itself and asks for no place to save it:

- Small ones travel inside the message, as a file does.
- A larger one is an encrypted torrent kept in the account's file store, beside the
  account's database, as the torrent's ciphertext under the account's own key and a
  name keyed from the message's `id`. The key stays in the message. The client
  decrypts as it reads.
- The receiver fetches it with the pieces in order from the first, and plays while it
  comes.
- A video in an ISO base media file (MP4, MOV) is sent with its `moov` box before
  `mdat`, so playing can start before the end has arrived. The frames are not
  re-encoded.
- A stored file goes when its message goes. The file store counts in the size of the
  account's database.

## Files that play

A `file` whose name ends in a sound or video extension the client plays is still a
file, kept and seeded as any file. The receiver fetches it with the pieces in order
from the first, so it plays while it comes. A video whose index comes last does not
play until the whole file is in.

## Plain torrents

A torrent added by a magnet link or a `.torrent` file, or made in Downloads from an
own file or folder with the plain kind chosen, is a standard BitTorrent torrent. It is
announced the same way as an encrypted one. Passed to a chat, it travels as it is,
with no `key`.

## Responsibilities

| Component | Role |
|---|---|
| `client-qt` | build, seed, fetch, verify and decrypt torrents; Downloads |
| `bazarish-bot` | a group host keeps a DHT node; a seeder keeps and seeds the ciphertext |
| `server-core` | carries only the `file` message and `file.seed` |
| `facade-http` | nothing streams through a facade |
