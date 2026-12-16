# Stories

A story is a photo or a video with an optional caption that an account sends to its
contacts for a chosen life: 1, 2 or 3 days. It is not a message in any chat. A
reply and a reaction to it go to the author's chat.

## Limits

| Constant | Value | |
|---|---|---|
| `kStoryLifeDays` | 1, 2 or 3 | the life the author chooses |
| `kMaxActiveStories` | 24 | active stories of one account |
| `kMaxStoriesPerDay` | 24 | stories a reader takes from one author in a sliding 24 hours |
| `kMaxStoryVideoBytes` | 20 MiB | a video story's file |
| `kMaxStoryVideoSeconds` | 60 | a video story's length |

An account with 24 active stories publishes no other until one ends.

## Audience

The author picks the audience of each story: every contact except the ones named,
or only the ones named. Only `user` contacts are an audience; bots, groups and
seeders never are, and neither is a blocked contact. The account's other devices
learn the choice with the story (`device.story`) and offer it for the next one.

A contact that becomes mutual while a story is active gets it then, if the
audience takes it in.

## The `story` message

`story` is a silent `content` message (`Messages.md`):

```
{ "expiresAt": <Unix ms>, "text": <caption, may be empty>,
  "image": <the image block of an image message> }
```

or, for a video, `"video"` in place of `"image"`: the `file` body of a `video`
message carrying a torrent (`api/FileTransfer.md`), with its `poster`. A photo
always travels inside the message; a video always travels as an encrypted torrent.
The message's `id` is the story's id.

## A video story and the seeder

A video story is sent only through a seeder (`Seeder.md`), so its seeding does not
fall to the author:

1. The author's client builds the encrypted torrent and seeds it.
2. It sends `seed` with `until` = `expiresAt` to every seeder that serves it.
3. When a seeder reports the torrent `seeding`, the client sends `story` to the
   audience. `torrent.peers` names only the destinations of the seeders that hold
   the whole data. The torrent is announced on no tracker by its author; each seeder
   announces it from its own destination for the story.
4. The author's client then stops seeding it.

An account with no seeder serving it publishes photo stories only. A seeder that
refuses the torrent ends the publication with that refusal.

## Reading

A reader takes a `story` from a contact and keeps it until `expiresAt`, and at most
3 days after the message's time; then it deletes the story. It drops:

- a story that would be the author's 25th in the last 24 hours;
- a video whose `size` exceeds `kMaxStoryVideoBytes`.

When an author has `kMaxActiveStories` active stories, a new one deletes the oldest.

A video story is fetched like any torrent and seeded for 5 minutes after it is
whole (`api/FileTransfer.md`, Seeding).

## Seen, reactions, replies, deleting

- `story.seen` `{ref}` tells the author a story was opened. A reader sends it once
  per story; its other devices learn it from `device.story-seen` `{ref, author}`.
- A reaction is the ordinary `reaction` with `ref` = the story's id and no other
  text. The author's client keeps it on the story and also shows it in the chat
  with the reader, as the reaction drawn large under its own copy of the story,
  a reaction of words as large as one of an emoji. Taking a reaction back changes
  only the story.
- A reply is a `text` to the author with `story` = the story's id; the author shows
  it with its own copy of the story.
- The author deletes a story with the ordinary `delete` (`ref` = its id) to its
  audience and `seed.stop` to its seeders.

## The author's devices

`device.story` carries the `story` body, its `id` and the audience
`{ "mode": "except" | "only", "contacts": [<fingerprint>] }`. Each device keeps the
story and the audience as the default for the next one, and fetches a video from
the seeders.

## Messages

| `type` | Class | Payload |
|---|---|---|
| `story` | content | as above |
| `story.seen` | content | `ref` |
| `device.story` | device | `id`, the `story` body, `audience` |
| `device.story-seen` | device | `ref`, `author` |
