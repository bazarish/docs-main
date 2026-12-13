# Catalog

Hosts: `bazarish-bot` (an account that publishes, and a node), `bazarish-catalog`
(a node alone); reader: `client-qt`.

The catalog lets anyone find public bots and groups by name and description. A
public account publishes a signed listing; every node keeps the whole catalog and
reconciles it with other nodes; a client asks a few nodes and checks every listing
it gets. No node is trusted: a listing that does not check out is dropped by
whoever holds it.

A channel is a group (`Groups.md`): the catalog knows two kinds, `bot` and `group`.

## 1. Listing

A listing is canonical CBOR (`api/AliasRegistry.md`, the same encoding):

```
listing = {v: 1, body, key, sig, pow, heads, proofs}
body    = CBOR {v: 1, kind: "bot" | "group", name, about, invite,
                aliases: [{name, word?}], seq, issuedAt, removed?: true}
key     = {classical, pq}            the account root's two public keys, SPKI DER
sig     = the root's hybrid signature over body under "bazarish catalog listing v1"
pow     = nonce, an unsigned integer
heads   = [signed registry head]     the heads the alias proofs lead to
proofs  = [{head, proof, leaf?}]     one per alias, in the order of aliases
```

- The account is `fingerprint = base32(keyDigest(classical || pq))`
  (`Identity.md`); `fpRaw` is the 32-byte digest behind it.
- `name`: 1 to `kNameMaxChars` characters, `about`: up to `kStatusMaxChars`
  characters and `kStatusMaxBytes` bytes, both plain text: no control,
  separator or bidi characters (`api/SignInWithKey.md`, "The consumer").
- `invite`: the account's descriptor link (`api/FederatedResolve.md`); its `fp` is
  the account.
- `aliases`: at most `kMaxAliases`, each name once, in canonical form.
- `seq` starts at 1 and grows with each listing of the account. `issuedAt` is Unix
  seconds.
- `removed`: the account leaves the catalog. Such a listing carries no name, about,
  invite, aliases, heads or proofs.
- The whole listing is at most `kListingMaxBytes`.

### Work

```
powDigest = keyDigest("bazarish catalog pow v1" || fpRaw || nonce as 8 bytes big-endian)
```

`powDigest` starts with at least `kPowMinZeroBytes` zero bytes. The work belongs
to the account, not to a listing: every listing of the account carries the same
nonce until the account mines a stronger one.

### Alias proofs

Each alias is proven the way a client resolves it (`api/AliasRegistry.md`, section
12): from the name and word, derive the slot and its binding key; the answer
`{head: heads[proof.head], proof, leaf}` checks against the registry root; the
name is active at the head's time and its record opens to a descriptor with the
listing's `fp`, `dest` and `key`. Every head serves at least one proof, and every
head's time lies within `kAliasProofMaxAgeSeconds` before `issuedAt` and
`kClockSkewSeconds` after it.

A listing whose alias does not check out is refused whole.

### Life

A listing lives `kListingLifetimeSeconds` from `issuedAt`, a removal
`kRemovalKeepSeconds`. A node takes no listing from more than `kClockSkewSeconds`
ahead of its own clock and drops one past its life by its own clock.

Of two listings of one account the one with the higher `seq` holds; of one `seq`,
the one with the smaller SHA-256 of its bytes. A higher `seq` is taken only
`kMinReissueSeconds` after the held listing's `issuedAt`; a removal is taken at
once.

## 2. Order

**Weight** of a listing: the sum, over its aliases, of the yearly price of a name
of that length in the registry's first price table (`kFirstPrices`).

**Kept order**, for a full catalog: higher weight first, then the smaller
`powDigest`, then the smaller `fpRaw`. Every input is in the listing, so every node
keeps the same listings.

**Shown order**, for search results: higher weight first, then the older age
(section 5), then the smaller `powDigest`, then at random.

## 3. Node

A node has an I2P destination with a plain b32 and a node key (`api/AliasRegistry.md`,
section 8.2). Its address is `<b32>#<fingerprint>`. All requests go through the
node channel: the card at `/peer/card`, sealed requests to `/peer`, padded only on
a client's gateway path.

| Request | Body | Answer |
|---|---|---|
| `GET /catalog/v1/summary` | | `{count, buckets: [256 x 32 bytes], floor?}` |
| `POST /catalog/v1/ids` | `{buckets: [index]}` | `{items: [[fpRaw, seq, hash]]}` |
| `POST /catalog/v1/fetch` | `{accounts: [fpRaw]}`, at most `kFetchBatch` | `{listings: [listing]}` |
| `POST /catalog/v1/publish` | listing | `{taken}` or a refusal |
| `POST /catalog/v1/search` | `{q, limit?}` | `{results: [{listing, age}], nodes: [address]}` |
| `POST /catalog/v1/hello` | `{address, dht?: {host, port}}` | `{nodes: [address], dht?: {host, port}}` |

Bodies and answers are canonical CBOR.

- `buckets[i]` is the XOR of SHA-256 over the bytes of every listing whose
  `fpRaw` starts with byte `i`; an empty bucket is 32 zero bytes.
- `floor`, when the catalog is full: `{weight, pow}` of the last listing in kept
  order.
- `publish` refuses `bad` (any rule of section 1), `stale` (an older listing of
  the account), `soon` (before `kMinReissueSeconds`) and `full` with the floor.
- `search`: `q` is up to `kQueryMaxTerms` words; each word matches as a prefix of a
  word of the name or of the about text, at least `kQueryMinChars` characters
  long, every word must match. At most `kSearchResults` results in shown order;
  removals are never results. `age` is the node's own first-seen time of the
  listing (section 5). `nodes` names up to `kNodesInAnswer` other nodes.
- A node checks at most `kMaxPublishChecks` listings and runs at most
  `kMaxSearches` searches at once and refuses the rest at once.

## 4. Reconciliation

Every `kSyncSeconds` a node takes one known node at random and:

1. asks `summary` and compares the buckets with its own;
2. asks `ids` for the buckets that differ;
3. fetches, `kFetchBatch` at a time, every listing it holds no newer one of
   (section 1, Life), and takes each as if published.

A listing the node refuses is not asked again within that round. A node that
serves a listing that does not check out is dropped from the known nodes for
`kBadNodeSeconds`.

**Full catalog.** A catalog holds at most `kCatalogMaxRecords` listings. A new
account's listing that comes before the last in kept order takes the last one's
place; one that comes after it is refused `full`. Since the kept order reads only
the listings, every full node keeps the same set.

## 5. Age

A node notes when it first took each pair (account, skeleton of the name), the
skeleton by UTS #39. A listing renamed to another skeleton starts again; a
listing the node drops (past its life, removed or pushed out) takes its notes
with it. A node never takes another node's notes: `age` in a search answer is its
own. A client takes the median of the ages the nodes it asked give for a
listing.

## 6. Finding nodes

All nodes and clients meet under one info hash:

```
catalogHash = the first 20 bytes of SHA-256("bazarish catalog v1")
```

The built-in trackers are the same list the clients and seeders use for torrents.

- **A node** announces its destination under `catalogHash` to the built-in
  trackers every `kAnnounceSeconds`, naming itself by its full base64 destination
  in `ip=<base64>.i2p` (an I2P tracker hears only its local tunnel, so a peer
  that names no destination joins no swarm), and in the I2P torrent DHT, which it runs on
  its own destination. The hosts a tracker or the DHT names are taken only once
  they show a node card and answer `hello`.
- **A client** asks the built-in trackers for `catalogHash` from a throwaway
  destination of its warm pool without `ip=`: it reads the swarm and never joins it.
  It keeps up to `kKnownNodes` node addresses, taken from trackers and from the
  `nodes` of answers, and drops a node after `kNodeFailures` failures in a row.

A node that runs over SAM has no DHT and meets others through trackers and
`hello` alone.

## 7. Publishing

A bot or group account is not public until its operator makes it public. The host:

- mines the account's nonce once in the background, stronger than the floor when
  the catalog is full, and keeps publishing with the nonce it has meanwhile;
- issues a listing with the account's display name, its status text as `about`,
  its invite and up to `kMaxAliases` of its live aliases with their proofs; every
  live alias goes in unless the operator leaves it out;
- sends it to `kPublishNodes` known nodes at random, never its own, from a
  throwaway destination, each account at its own random time;
- issues a new listing within `kListingLifetimeSeconds`, when the listed content
  changes, or when the operator asks for it, never sooner than
  `kMinReissueSeconds` after the last one;
- issues a removal at once when the account stops being public, is switched off
  or is deleted, and sends it until a node takes it.

A host that has at least one public account runs a node. The node's destination
is its own, not any account's.

## 8. Search

A client asks `kSearchNodes` known nodes at once, checks every listing (section 1),
drops removals and the listings of accounts it holds a newer listing of, and
shows the results in shown order with the median age. Each result shows the name,
the kind, the about text, the aliases and the account's fingerprint shortened.

## 9. Who sees what

| Party | Sees |
|---|---|
| Anyone | every listing: names, about texts, invites, aliases of public accounts |
| A node | the searches it answers, from the client's throwaway destination |
| A tracker | the destinations of nodes, and that a throwaway destination asked |

A listing never names the host or any other account of it, and accounts of one
host publish at unrelated times from throwaway destinations.

## 10. Constants

| Name | Value |
|---|---|
| `kListingMaxBytes` | 64 KiB |
| `kNameMaxChars` | 64 |
| `kMaxAliases` | 5 |
| `kPowMinZeroBytes` | 3 |
| `kListingLifetimeSeconds` | 3 days |
| `kRemovalKeepSeconds` | 7 days |
| `kMinReissueSeconds` | 1 hour |
| `kClockSkewSeconds` | 5 minutes |
| `kAliasProofMaxAgeSeconds` | 2 days |
| `kCatalogMaxRecords` | 210 000 |
| `kFetchBatch` | 64 |
| `kSearchResults` | 50 |
| `kQueryMaxTerms` | 8 |
| `kQueryMinChars` | 2 |
| `kNodesInAnswer` | 8 |
| `kMaxPublishChecks` | 2 |
| `kMaxSearches` | 4 |
| `kSyncSeconds` | 10 minutes |
| `kBadNodeSeconds` | 1 day |
| `kAnnounceSeconds` | 30 minutes |
| `kKnownNodes` | 32 |
| `kNodeFailures` | 3 |
| `kPublishNodes` | 3 |
| `kSearchNodes` | 3 |
