# Alias registry

How a name reaches a descriptor without the registry learning who holds it. A
name is bought with tokens the account cannot be traced by, its record is
sealed under a key derived from the name, and every answer a client takes is
checked against a log whose heads the root certifies. Relays mirror the log and
check it; a client reads from them and the master alike. The grammar of a name
and of its word, and the descriptor a name points at, are in
`FederatedResolve.md`.

## 1. Roles

- **Master**: the only writer. Orders operations, signs heads, issues and
  redeems tokens, keeps account cells. Private repository. Two nodes with
  synchronous replication (section 8.1). Publishes two I2P addresses: the
  public address, the plain b32 of an offline destination whose key the
  operator keeps and delegates to the master, built into the client and the relay as
  the master's address, where reads go among the relays and writes go alone;
  and a sync address of its own, a b33, the same read API on a separate circuit for
  the agreed relays. Both move with the role.
- **Relay**: a full mirror that checks every entry, leaf and cell, serves reads
  and signs what it has seen. Public repository, packages. The relays a
  client reads from are built into the client: trusted community nodes. Holds
  no keys but its own and no money.
- **Client**: derives everything from the name, reads from the built-in relays
  and the master, writes to the master through the sealed channel. It reaches
  each of them through the node channel (section 8.2). The wallet,
  the account cell and every owner's op live on primary devices only
  (section 11).

**Signatures.** An owner key is `{c: Ed25519 SPKI, q: ML-DSA-65 SPKI}`, its id
`keyDigest(c || q)`. A signature `{c, q}` is both halves over the same message
`domain || 0x00 || keyId || body`, where `body` is the deterministic CBOR of the
signed map and `domain` is the string named for it below. Sealing is
`hybrid::seal`.

**Encoding.** CBOR, deterministic (RFC 8949 4.2.1), read strictly: a map key
out of order, a repeated key, an integer or length not in its shortest form, an
indefinite length, a float or a tag is refused everywhere - by the master, a
relay and a client alike. One value has one encoding, so one entry has one hash.

**Time** is seconds since the epoch, uint64. A year is `kYearSeconds`.

## 2. From a name to a slot

A name and its word follow the grammar of `FederatedResolve.md`: `a-z0-9`,
case-folded, `kAliasMinLength` to `kAliasMaxLength`; the word up to
`kAliasWordMaxLength`.

```
L       = length of the name, one byte
s       = Argon2id(pass = name, salt = kNameSalt, kNameArgon2)          32 bytes
slotId  = keyDigest("bazarish registry slot v1" || L || s)
k       = HKDF-SHA256(ikm = s,  salt = slotId, info = "bazarish registry binding v1")
with a word:
s'      = Argon2id(pass = name "-" word, salt = kNameSalt, kNameArgon2)
k       = HKDF-SHA256(ikm = s', salt = slotId, info = "bazarish registry binding v1")
```

- `kNameArgon2` is cheap on purpose: it costs a scan of the log, not a lookup.
- The registry knows a slot as the pair `(L, slotId)` and keys its state by
  `slotKey = keyDigest("bazarish registry state key v1" || L || slotId)`. A grant
  with a wrong `L` takes a slot of its own that no client reads, and the real
  slot stays free.
- `s` and `k` never leave the client.

## 3. Owner keys

```
nameSeed   = HKDF-SHA256(ikm = the account root's raw Ed25519 private key (32 bytes)
                               || its ML-DSA-65 private key sk (FIPS 204 skEncode, 4032 bytes),
                         salt = "", info = "bazarish registry name seed v1"), 32 bytes;
           every primary device has it, since it holds the root
ownerSeed  = HKDF-SHA256(ikm = nameSeed, salt = slotId,
                         info = "bazarish registry owner v1" || n)     n: uint32 BE
Ed25519    private key = HKDF-SHA256(ownerSeed, info = "ed25519")       32 bytes
ML-DSA-65  xi          = HKDF-SHA256(ownerSeed, info = "ml-dsa-65")     FIPS 204 KeyGen seed
ownerKey   = {c: Ed25519 SPKI, q: ML-DSA-65 SPKI}
ownerId    = keyDigest(c || q)
```

- `n` counts the times this account has held this slot. The wallet keeps the
  `n` of its last term of each name in the cell; a new term (a purchase or an
  accepted transfer) takes the next `n`, or the one after the current owner's
  if that key is the account's own. The key of a held name is found by trying
  `n` upward from the kept one and stops after `kOwnerScanGap` misses in a row,
  so a cell written before the last op landed still finds the owner.
- A device that holds `nameSeed` holds every name and the wallet of the account,
  now and later. A stolen primary device is answered by a new account: its names
  are moved there by transfer and its tokens are handed over as a code.

## 4. Log entries

The log is an RFC 9162 Merkle tree with keyDigest as its hash; a leaf is the CBOR of one entry.
Every entry of a head has `prevHead.time < at <= head.time`.

```
grant       {v, t: "grant",       at, L, slot, owner, priceUsd, expiresAt, receiptId}
renew       {v, t: "renew",       at, L, slot, expiresAt, receiptId}
transfer    {v, t: "transfer",    at, L, slot, offer, accept, priceUsd}
denom-key   {v, t: "denom-key",   at, doc: {body, sig}}
denom-stop  {v, t: "denom-stop",  at, doc: {body, sig}}
rules       {v, t: "rules",       at, doc: {body, sig}}

denom-key body   {v, keyId, valueUsd, spki, issueFrom, issueUntil, acceptUntil}
denom-stop body  {v, keyId}
rules body       {v, version, fromHeadSeq, prices}
```

- `offer` = owner frame over `{slot, termIndex, from: ownerId, to: newOwnerKey,
  expiresAt, seq}` under `"bazarish registry offer v1"`. `termIndex` is the log index
  of the entry that began the current owner's term, so an offer never outlives
  the term it was made in. `seq` is the slot's `offerSeq` once the offer is posted.
- `accept` = frame over the same `offer` bytes under
  `"bazarish registry accept v1"`, signed by `newOwnerKey`.
- `denom-key`, `denom-stop` and `rules` are signed by the root; the others are
  the master's, under the head.
- **One issuing key per denomination.** Two keys of one `valueUsd` whose issue
  windows overlap are refused: a key for one user only would tag that user.
  A key signs tokens from `issueFrom` for `kKeyIssueSeconds` and is accepted
  for `kKeyAcceptSeconds` after that; it is in the log at least
  `kKeyNoticeSeconds` before its `issueFrom`.
- **`denom-stop`**: the root stops a key it holds to be compromised - for one,
  when the master has seen more of its tokens spent than it issued. From this
  entry on its tokens are refused; the honest tokens still
  unspent under it are lost with it.
- **`rules`**: the prices by length as a versioned set, in force from head
  `fromHeadSeq`. The constants of section 14 are not part of it: they change
  only with the code. This build knows rules version 1 alone. A relay that meets a rules
  version it does not know stops at the head before it and says so.
- `receiptId` ties an entry to the receipt the master signed for it.

## 5. State

A sparse Merkle tree of depth 256 over `slotKey`. Bits are taken from the most
significant bit of `slotKey` first. Leaf hash `keyDigest(0x00 || slotKey || leaf)`,
node hash `keyDigest(0x01 || left || right)`, the empty leaf hash `keyDigest(0x02)`
and each empty subtree the node hash of two empty subtrees below it. A proof is
`{empty, siblings}`: bit i of the 32-byte `empty` (most significant bit first)
marks the sibling at depth i as an empty subtree, and `siblings` lists the
others from the root down.

```
leaf      = {v, L, slot, lastSeq, offerSeq,
             term:   {owner, priceUsd, expiresAt, logIndex}?,      from the log
             record: {seq, salt, ct, sig}?,                        the owner's
             offer?}                                               the owner's
(key, nonce) = HKDF-SHA256(ikm = k, salt = record.salt,
                           info = "bazarish registry record key v1"), 32 + 12 bytes
record.ct  = AES-256-GCM(key, nonce, aad = slot || seq || ownerId,
                         pad(CBOR {d?}, kRecordPadBytes))     d: the descriptor
record.sig = owner signature over {L, slot, seq, salt, ct} under "bazarish registry record v1"
```

- `salt` is 32 random bytes per record, so every record has its own key and two
  records never share a key and nonce, whatever their `seq`.
- An absent `record`, or one whose descriptor is absent, means the name points
  nowhere. A grant and a transfer clear `record` and `offer`.
- `seq` belongs to the slot: it grows across owners and never resets.
  `lastSeq` keeps the highest `seq` the slot ever had.
- **A leaf is never removed.** A slot whose term ran out keeps its last term
  and `lastSeq` until the next grant, so a new owner continues `seq` and a relay
  built from scratch still knows it. Whether a slot is free is read from its
  term and the head's time.
- The binding is a bare pointer: the target of the descriptor is not asked.

**States, judged at the head's `time`** and never at a reader's own clock:
**active** until `expiresAt`, **frozen** for `kFreezeSeconds` after it (only
`renew` is accepted, and the name resolves to nothing), **free** after that. While no head comes, nothing
expires.

## 6. Head

```
head = frame under "bazarish registry head v1", signed by the master's head key:
  {v, rules, epoch, seq, time, logSize, logRoot, stateRoot, cellRoot}
```

- **The head key** is the master's working key, certified by the root:
  `{key, channel, notBefore, notAfter}`, where `channel` is the master's sealing
  key that writes are sealed to. A head is valid when the certificate covered the
  head's `time`, not the reader's present: a long-silent master leaves its last
  head valid.
- **A new head follows every accepted write.** Nothing changes, no head.
- **`epoch`** is the master's fencing number. It grows by one at every change of
  the node that signs (section 8.1). A head of a lower `epoch` than one already
  seen is refused, and a relay stops on it.
- **A client keeps the newest head it has taken**, its `epoch` and `seq`, in a file
  of the device, and refuses an answer whose newest head is older: a node in the
  middle, such as a gateway, cannot serve it a recorded head to undo a change it
  has already seen. A chain started anew has to begin at an `epoch` above the
  old chain's, or a client that saw the old chain refuses it.
- **Clock bound.** A relay or a client refuses a head whose `time` is more than
  `kClockSkewSeconds` ahead of its own clock.
- A head carries no token counts: a count that moves with each redeem would
  show the sum of every deposit. Only the master sees how many tokens of a key
  were issued and spent.

## 7. What is checked

One implementation of these rules lives in common. A relay runs it on every
head it takes. **The master runs it on every head before publishing**: a head
it would refuse is never signed, and the write that made it is refused.

1. The head: signature by a head key whose root certificate covers `time`;
   `epoch` not below the last; `seq` above the last; `time` above the last
   and not more than `kClockSkewSeconds` ahead of the own clock; `logSize` not below the
   last; `rules` the version in force at `seq`.
2. The log extended by the new entries has the head's `logSize` and `logRoot`.
3. Every new entry, at its `at`:
   - `grant`: the slot is free (or has never been used); `priceUsd` is the price
     of `L` in force; `expiresAt - at` is a whole number of years, at most
     `kMaxPrepaidYears`.
   - `renew`: the slot is active or frozen; the new `expiresAt` is a whole
     number of years after the old one and at most `kMaxPrepaidYears` after `at`.
   - `transfer`: the slot is active; `offer` is signed by the current owner and
     names the current term's `termIndex` and `ownerId`; `accept` is signed by
     `offer.to`; the offer's `expiresAt` is not passed and at most
     `kOfferMaxSeconds` after the head that first carried the offer.
   - `denom-key`, `denom-stop`, `rules`: signed by the root; the one-issuing-key
     rule; `keyId = keyDigest(spki)`; issuing starts no earlier than the entry,
     and `kKeyNoticeSeconds` after it unless the log holds no key of that
     denomination yet.
4. Every changed leaf: `term` is what the log gives; `record.seq` above
   `lastSeq`, `lastSeq` updated; `record.sig` and `offer` by the current owner;
   `record.ct` exactly `kRecordPadBytes` plus the tag. `offerSeq` never goes back
   and grows with every offer posted, revoked or accepted; a held offer's `seq` equals it.
   The master takes one write a head, so `record.seq` and `offerSeq` grow by at
   most the number of heads the update spans, and by exactly one across one head.
5. `stateRoot` equals the tree rebuilt.
6. Every changed cell (section 9): `cellId = keyDigest(cellKey)`; `sig` by
   `cellKey`; `seq` above the previous (the master takes a write only at
   exactly one above, but an update spanning several heads shows the last); `writtenAt` the head's
   `time`; `ct` exactly `kCellBytes`; every cell whose `writtenAt` is
   `kCellIdleSeconds` or more before the head's `time` is gone; `cellRoot` equals the
   tree rebuilt.

A relay that refuses a head keeps the reason, goes on serving its last good
head and reports itself stuck in its view (section 8.3).

## 8. Master

### 8.1 Two nodes

- **A write is done when both nodes have it on disk.** The master answers the
  client and publishes the head only after the second node has stored the
  write together with everything the master keeps privately for it: spent
  serials, the answer under its `opId`, the deposit change.
- **The second node is unreachable: writes are refused, reads go on.** One node
  alone is a mode the operator sets in the configuration, never a state the
  master falls into.
- **A node takes over** when the operator sets it to `master` with a higher
  `epoch` and restarts it; it continues from the state it holds as the second
  node. Nothing switches over by itself.
- **Private state that exists nowhere else** and is never pruned while it can
  matter: spent serials (until their key passes `acceptUntil`), answers under
  `opId`, deposits and their credits, the denomination private keys, the head
  key. Everything else - log, state, cells - can be rebuilt from a relay.

### 8.2 The node channel

A client reaches the master and every relay through one channel, the one
`SealedPeer` in common implements for any node. A node is named
`<host>#<fingerprint>`: its I2P address and the fingerprint of its node key, an
identity (Ed25519 and ML-DSA-65) with a sealing key (X25519 and ML-KEM-768).
The client holds the master's and the built-in relays' names.

```
GET  /peer/card    -> the node's card: {v, kind: "bazarish peer card", sealing}
                      signed by its identity
POST /peer         hybrid_seal(sealing, kid, frame([request, replyKey, padAnswer, sentAt, nonce]))
                   -> 200, hybrid_seal(replyKey, kid, frame(answer))
```

- **The card** is taken once and kept for the run. A card signed by another key
  than the name's fingerprint is refused: the client logs
  `peer <host>: key <signer> is not the pinned <fingerprint>, refused` and asks
  nothing of that node.
- **A request** carries the HTTP request the client means (method, path, query,
  headers, body), the public half of a sealing key the client makes for this
  one request, and whether the answer is padded. The node opens it, answers it
  as the plain request would be answered, and seals the answer, status and body,
  to that key. A body that does not open is `400` in the clear.
- **`sentAt` and `nonce`**: the client's Unix time and 16 random bytes. A node
  refuses, with `400` in the clear, a request whose `sentAt` is more than 300
  seconds from its own clock or whose `nonce` it has taken within that window, so
  a request recorded on the way cannot be run twice.
- **`kid`** is the first 16 bytes of `keyDigest` of the recipient's sealing key.
- **The frame** is a 4-byte big-endian length, the message and zeros. Through a
  gateway, whose operator is the client's router and sees every byte the
  application does not seal, a request and its answer are padded to the
  smallest of 4, 16, 32, 64 and 128 KiB that holds them, past 128 KiB to a
  multiple of it. On a direct I2P path nothing is padded.
- **The master's node key** moves with the role, like the public address.

Relays and the master do not use the channel between themselves: a relay asks
the master on its own I2P path, whose address names the master's key.

### 8.3 Reads (master and every relay)

```
GET /api/head                                  -> signed head
GET /api/log?from=&count=                      -> [entry], count at most kPageEntries
GET /api/consistency?from=&to=                 -> RFC 9162 proof
GET /api/inclusion?index=&size=                -> RFC 9162 proof
GET /api/slot/<L>/<slotId hex>                 -> {head, proof, leaf?}
GET /api/cell/<cellId hex>                     -> {head, proof, cell?}
GET /api/keys                                  -> [{doc, stopped}]: every token key as the root
                                                  signed it
GET /api/update?since=<headSeq>                -> the signed head, the entries, leaves and
                                                  cells added or changed since that head
GET /api/view                                  -> relay frame (relays only)
GET /api/status                                -> the node's own report on itself
```

A relay that starts empty asks for `update?since=0`.

A node that is building as many updates as it allows answers 503, and the
relay asks again at its next poll.

A relay picks a random id at start and adds it as `node=<id>` to every read it
makes to take updates. A node that finds its own id there answers 421, and the
relay leaves that address out: it is the relay itself.

A relay view is a frame under `"bazarish registry view v1"` signed by the
relay's key: `{headSeq, headHash, time, stuck?: {headSeq, reason}}`.

A status is a node's report on itself, unsigned: a monitor checks the head
through `/api/head` and `/api/consistency`, not through it. Every node answers

```
{v, time, startedAt, role,
 head: {seq, time, logSize},
 keys: {known, issuing},
 counts: {aliases, cells}}
```

where `issuing` counts the token keys that issue at `time`, `aliases` the aliases
in force and `cells` the wallet cells; the counts may be a minute old. A master or
standby adds `signing?: {headUntil, denoms}` while it holds a certified head
key: the end of that certificate and how many token keys it signs with. A
relay adds

```
master: {ok, contact?, applied?}
chain:  {ok, stuckAt?, reason?}
peers:  {known, answering?}
```

`master.ok` means its source answered within three polls; `chain.ok` means no
entry was refused.

### 8.4 Writes (master only, sealed)

Every write travels sealed to the registry's channel key, inside the node
channel to the master:

```
POST /api/sealed   hybrid_seal(channel key, kid, pad({op, body, replyKey}))
                   -> 200, hybrid_seal(replyKey, pad(answer))
```

- **The channel key** is the `channel` of the head key's certificate
  (section 6), so a client checks it against the root like the head itself.
- **`kid`** is the first 16 bytes of `keyDigest(channel SPKI)`, carried in the
  seal's frame. The master opens a request with the channel key it names, so a
  request sealed to the channel of a certificate that still runs opens after the
  master certified a new one.
- **A request** is CBOR `{op, body, replyKey}`; `replyKey` is the public half of
  a hybrid sealing key the client makes for this one request.
- **The answer** is CBOR `{v, ok}` or `{v, error, message, detail?}`; `error` is
  a code of the table below. The outer answer is `200` whatever the inner one,
  and a body that does not open or decode is `400` in the clear.
- **Padding**: a sealed message is padded to the smallest of 4 KiB, 16 KiB and
  128 KiB that holds it, with a 4-byte big-endian length in front.
- Every op is made from a fresh transient destination.

**Every write is idempotent.** Its body carries `opId`, 32 random bytes the
client stores before it sends. The same `opId` with the same body gets the same
answer again; with another body, a refusal. An op that spent tokens keeps its
answer as long as its serials are kept; any other op for `kOpMemorySeconds`. A
`slot.record`, `slot.offer` or `cell.put` repeated after that is answered as
done when the leaf or cell already holds exactly what it asked for.

**Every write is atomic.** The tokens it spends, the entry it adds, the deposit
it changes and the answer it stores are one transaction. A refused op spends
nothing.

| op | body | answer |
|---|---|---|
| `deposit.open` | `{opId, claim: keyDigest(claimSecret), nonce}` | `{depositId, address}` signed |
| `deposit.state` | `{depositId, claimSecret}` | `{credits: [receipt], redeemedMicroUsd}` |
| `deposit.quote` | `{depositId, claimSecret}` | `{rate, from, until}` |
| `deposit.redeem` | `{opId, depositId, claimSecret, blinded: [{keyId, msg}], cell?}` | `[blindSig]` |
| `token.exchange` | `{opId, tokens, blinded}` | `[blindSig]` |
| `slot.buy` | `{opId, L, slot, ownerKey, years, tokens}` | receipt |
| `slot.renew` | `{opId, L, slot, years, tokens}` | receipt |
| `slot.record` | `{opId, L, slot, record}` | receipt |
| `slot.offer` | `{opId, L, slot, offer}` or `{opId, L, slot, revoke}` | receipt |
| `slot.accept` | `{opId, L, slot, offer, accept}` | receipt |
| `cell.make` | `{opId, tokens, cell}` | receipt |
| `cell.put` | `{opId, cellId, seq, salt, ct, sig}` | receipt, or `CELL_SEQ` with the current cell |

- **`deposit.open`** costs a puzzle, for an address is a subaddress the wallet
  scans for good: `nonce` is such that
  `Argon2id(pass = nonce as 8 bytes big-endian, salt = claim, 4096 KiB, 1 pass,
  1 lane, 32 bytes)` starts with `kDepositPuzzleBits` zero bits. The claim is
  fresh, and a claim seen before is refused, so a solution is spent once.
- **`revoke`** is an owner frame over `{slot, termIndex, revoke: true}` under
  `"bazarish registry revoke v1"`.
- **`slot.accept`** is refused unless its `offer` is the one the slot's leaf
  holds, so a revoked or replaced offer cannot be accepted.
- **Free writes** (`slot.record`, `slot.offer`, `cell.put`) are limited to
  `kFreeWritesPerHour` per slot and per cell.
- **Token**: `{keyId, prepared, sig}`; `prepared` is the RFC 9474 prefix and a
  32-byte random serial. The master checks the signature under a key that is
  in the log, accepted at that moment and not stopped, and that `(keyId,
  prepared)` was never spent, then records it with the `opId`.
- **Sums**: the tokens of an op add up to exactly the price; change is made
  beforehand with `token.exchange`, whose inputs and outputs are equal in value.
- **Prices**: the price of `L` in force, per year. It is frozen in the slot's
  `term` at `grant` and reset to the price in force at `transfer`; a renewal
  pays the `term` price, whoever brings the tokens.
- **Quote**: `deposit.quote` fixes the master's current XMR rate (micro-USD per
  XMR) for the deposit from now until `until = from + kQuoteSeconds`
  (3600 s). Quotes are kept; a newer one takes over from its `from`. The client
  pays `ceil(((wanted + fee) * 10^6 - leftover) * 10^12 / rate)` piconero, where
  `leftover` is credited minus redeemed micro-USD, and gets exactly `wanted`
  whole dollars.
- **Deposit credit**: XMR at the subaddress of `depositId`. When a transfer is
  first seen, its rate is that of the latest quote whose window holds the
  transfer's wallet timestamp (taken no later than now), or else the rate of
  that moment; credit after `kCreditConfirmations`. A credit
  is keyed by `(depositId, txid)` (one subaddress per deposit, and the wallet
  reports one incoming sum per transaction and subaddress) and the set of credited keys is never
  pruned. A credit receipt is signed:
  `{depositId, txid, piconero, rate, microUsd, at}`. Whole dollars are
  redeemed into tokens; the cents stay on the deposit.
- **Receipt**: a master frame `{receiptId, op hash, includeBeforeSeq}`. For
  `slot.buy` and `slot.renew` the `receiptId` is the one in the `grant` or
  `renew` entry.

**Refusals.** A refused op spends nothing and changes nothing.

| `error` | Meaning |
|---|---|
| `BAD_OP` | not an op, or a body the op does not take |
| `OP_ID` | this `opId` came with another body |
| `PROOF_REQUIRED` | the puzzle of `deposit.open` is not solved; `detail` names `bits` |
| `FUNDS` | the deposit holds less than the redeem asks |
| `KEY` | a blinded message for a key that does not issue now, or a token whose key does not accept now |
| `SPENT` | a token was spent before |
| `LIMIT` | `kFreeWritesPerHour` reached for this slot or cell |
| `CELL_SEQ` | the cell moved on; `detail` carries the current cell |
| `UNAVAILABLE` | the second node is out of reach, the node takes no deposits, or it is checking as many puzzles as it can at once; nothing was written |
| `REFUSED` | any other rule of this section, with the rule in `message` |

## 9. Account cell

```
cellKey   = keys from HKDF-SHA256(nameSeed, info = "bazarish registry cell key v1"),
            as in section 3
cellId    = keyDigest(cellKey.c || cellKey.q)
cellSeed  = HKDF-SHA256(nameSeed, info = "bazarish registry cell seal v1")
(key, nonce) = HKDF-SHA256(ikm = cellSeed, salt = salt, info = "bazarish registry cell box v1"),
               32 + 12 bytes, salt 32 random bytes per write
cell      = {key: cellKey, seq, writtenAt, salt,
             ct = AES-256-GCM(key, nonce, aad = cellId || seq,
                              pad(CBOR {names, tokens, deposits, gifts, journal, removed,
                                        cellWrittenAt})),
             sig = cellKey frame over {cellId, seq, salt, ct} under "bazarish registry cell v1"}
```

- **Read** by `cellId` alone, from the master or any relay; a silent master
  leaves cells readable.
- **Write**: signed by `cellKey`, `seq` exactly one above the stored one. A
  write on a stale cell is refused with the current one, and the client merges
  (section 10). Only the holder of `cellKey` can make a cell at its `cellId`,
  so a deleted cell's place stays its owner's.
- **Created once, for `kCellFeeUsd`**, with a `cell` field `{cellKey, salt, ct,
  sig}`, the `cellId` derived from `cellKey`, `seq` 1. A `cell` whose `cellId` is
  taken is refused.
  - Inside the first `deposit.redeem` of a wallet without a cell: the fee is
    taken from that deposit.
  - By `cell.make`, whose `tokens` add up to exactly `kCellFeeUsd`. The client
    sends it on its own after a token code worth more than `kCellFeeUsd` was
    taken into a wallet without a cell, and otherwise when the user asks. It
    first reads the cell: one made by another device is taken as it is, and
    nothing is paid. The sealed state leaves the paying tokens out.
- **A wallet without a cell** receives and gives tokens, buys, renews, binds and
  takes names. It lives in that device's account database alone and is not
  restored on another device.
- **Size**: `kCellBytes`, every write. An op whose result would not fit is
  refused by the client before it is made; the client consolidates tokens by
  exchange before it gets there.
- **When the client writes**: at once after an op made by hand (opening a
  deposit, redeeming, buying, renewing, binding, accepting a transfer); within
  `kCellWriteDelayMaxSeconds` after a change made in the background, at a random
  moment; and at least once per `kCellKeepaliveSeconds` without one.
  `cellWrittenAt` inside the sealed state is the writer's clock at that write.
- **Other primary devices** learn of a write from a self message
  `device.cell {writtenAt}`, sent after every write. The receiver waits a random
  2 to 5 minutes, then reads the cell from a relay picked at random and merges it
  only if its `cellWrittenAt` is not before `writtenAt`. An older cell sends it
  to the next relay in turn, for two full rounds over the built-in relays; then
  it stops. A second message before the read only moves `writtenAt` to the
  newer one. A client showing the wallet reads the cell at once the same way and
  drops the waiting read. A relay without the cell ends a read that awaits no
  write.
- **Deleted after `kCellIdleSeconds` without a write**, by the master and every
  relay. By then nothing in it is worth anything: its tokens were issued before
  its last write and are past `acceptUntil`, and its names were paid at most
  `kMaxPrepaidYears` ahead and are free. The clock is `writtenAt`, set by the
  master. The deposit claim secrets in it go with it, and any cents left on
  those deposits.

## 10. The wallet

The wallet is on primary devices only: in the account database and in the
cell. Nothing about a token is held only in memory: a killed app loses no token
and repeats no payment.

**Deposits.** A wallet holds at most `kMaxDeposits` deposits, those whose
`deposit.open` is still unanswered included; `deposit.open` is not sent past
that, so deposits alone cannot fill the cell. The master cannot hold a wallet to
it, for it does not know which deposits are one account's. A deposit whose
credited and redeemed sums are equal can be deleted, claim secret included
(see "Nothing past is kept" below). The master keeps the address and credits
it; once deleted, those credits are not seen.

**Nothing past is kept.** The wallet and its cell hold only what is current. An
item leaves its list as soon as it is over, and `removed` gets a notice
`{list, key, at}` naming it:

| List | Key | Leaves when |
|---|---|---|
| `tokens` | `prepared` | the token is `spent` |
| `journal` | `opId` | the entry is closed |
| `gifts` | `giftId` | none of its tokens is `given` |
| `deposits` | `depositId` | deleted by hand |
| `names` | `name` | the name is seen held by another key or free |

Merging a cell drops every item a notice names; a name also carries `at`, the
moment the wallet last took it, and a notice drops it only if the notice is not
older, so a name taken back stays. A notice older than `kRemovalNoticeSeconds`
is left out at the next cell write. A device that reads no cell for that long
can bring an item back: a spent token is refused as spent at its next use, a
name is seen gone again, a deposit is deleted again by hand.

**A token's state** is `held`, `pending(opId)`, `spent` or `given`; a `spent`
token leaves the wallet. Only a
`held` token is chosen for an op.

**Every op is a journal entry first.** Before anything is sent, one transaction
writes `{opId, kind, body, inputs, outputs}`: the inputs move to `pending`, and
for every new token the serial, the prepared message and the blinding inverse
are written. Then:

1. The op is sent from a fresh destination.
2. On an answer, one transaction finalizes the new tokens to `held`, moves the
   inputs to `spent` and closes the entry. The receipt is not kept.
3. A refusal that names an input as spent by another op moves that input to
   `spent`; a refusal because a key no longer issues or accepts closes the
   entry, and the client makes a new op with a new `opId` under the current key;
   any other refusal puts the inputs back to `held`. The entry is closed.
4. No answer - the network broke, the app was killed - leaves the entry open.
   It is sent again with the same `opId` and body at the next start and after
   every reconnect, until it is answered.

The open entries travel in the cell with the tokens, so a primary device
restored from the cell finishes what another started.

**Epochs.** The client reads the token keys from the log. A `held` token whose
key ends `acceptUntil` within `kTokenRefreshLeadSeconds` is exchanged at the
client's next pass over its names and wallet. Blinding uses the one issuing key of the log for
the denomination; a key the log does not hold, or one stopped, is refused. A
token whose key passed `acceptUntil` is spent; the client shows it as lost only
then.

**Several primary devices** share the wallet through the cell. A device writes
the cell with the `seq` it read; on `CELL_SEQ` it merges and writes again. The
merge takes the union of tokens and journal entries by serial and `opId`, each
token at the highest of its states on either side (`held < pending < spent`,
`given` ranks with `spent`),
and drops only what a notice in `removed` names. Two devices that chose one token for
two ops are told by the master: the second op is refused for a spent serial.

**Handing tokens over.** A wallet hands a sum to anyone as a code: the
base64url of the canonical CBOR `{tokens: [{keyId, prepared, sig}]}`, tokens
whose values add up to the sum. The giver picks them as for a payment, making
change with `token.exchange` first when no set adds up exactly, and moves them
to `given`, which no op chooses. The code is a bearer instrument until it is
taken:

1. The taker checks each token against the token keys of the log (the key is
   known, not stopped, accepts now, the signature holds) and adds them as `held`.
2. One `token.exchange` spends them all and issues the taker's own tokens, each
   input's value split into the issuing denominations.
3. A refusal that names an input as spent moves it to `spent` and the exchange
   is made again with the rest; when none is left the code was taken before.

After step 2 the code is worth nothing to anyone, the giver included. The master
sees one exchange and cannot link the tokens to the account that redeemed or
gave them.

The giver's balance drops when the code is made. The wallet keeps a record of
each code, `{giftId, at, until, tokens}`, with `until` the earliest `acceptUntil`
of its keys, and lists it while any of its tokens is `given`; the record travels
in the cell until none of its tokens is `given`. The
giver can show the code again or take it back: taking back is the same exchange
as taking, so it returns whatever the taker has not spent, and an empty result
means the code was used. A `given` token is never moved to a newer key, for that
exchange would void the code; instead the wallet takes back every code within
`kGiftReturnLeadSeconds` of its `until` at its next pass.

## 11. Devices

- `nameSeed` comes from the root, so every primary device has it and a secondary
  device never does. A secondary device buys, renews, binds and transfers
  nothing and holds no wallet.
- The account's names travel in the self-message `device.aliases`
  (`DeviceSync.md`): `aliases: [{alias, word?, notAfter, bound, live}]`. The
  device that changed a name - bought, renewed, bound, unbound, transferred,
  received - sends it to every other device at once, and a device that receives
  it takes the list as the account's names. A primary device that starts
  without a wallet restores it, names included, from the account cell.
- Every primary device keeps the records current: when the account's descriptor
  changes, each bound name gets a new record. The first primary device to see
  the change writes it; the others see the new `seq` and write nothing.

## 12. Client resolution

1. Derive `L`, `s`, `slotId`, `k`.
2. Put the built-in relays and the master in a random order and ask the first
   `kLookupAnswers` of them for `/api/slot/<L>/<slotId>`. A node that is silent,
   whose answer does not check out (step 3) or whose head is older than one the
   client has taken before is replaced by the next in that order, until
   `kLookupAnswers` answers are in or no node is left. The owner of a slot, who
   acts on its newest state, asks every node instead.
3. Check each answer: the head (section 7, rule 1), the state proof against
   `stateRoot`, the leaf's `term`, `record.sig`.
4. Take the answers:
   - none checks out -> the registry is unavailable;
   - only one checks out -> use it;
   - two heads where one extends the other -> use the newer;
   - two heads of one `epoch` that do not extend each other, or two leaves with
     one `seq` and different content -> refuse.
5. The client keeps the `epoch` and `seq` of the newest head it has taken. When
   every answer that checks out is older, the lookup is refused.
6. Open `record.ct` with `k`, the state judged at the head's `time`:
   - no slot, or a free one -> the name is free;
   - a frozen slot -> the name is taken and points nowhere, whatever its
     record holds: the dead link is the owner's last sign that the name
     expired;
   - an active slot whose record is absent, empty or does not open (wrong
     word) -> the name is taken and points nowhere;
   - otherwise -> the descriptor.

## 13. Who sees what

| Party | Sees | Does not see |
|---|---|---|
| Anyone with the log | slots, lengths, terms, transfers, owner keys | descriptors; names longer than a scan of the log can reach |
| Who knows a name | its descriptor, its history of owner keys | other names of the same owner |
| Built-in relay | the above, which slots and cells are read, and which of them one destination reads | names it cannot scan for |
| Master | the above, deposits and their amounts, the timing of ops, which first deposit made which cell, unless `cell.make` did | descriptors, names it cannot scan for |

A scan of the log with the cheap `kNameArgon2` reaches every name up to five
characters in hours and every dictionary word; names beyond that, and any name
with a word, stay out of reach.

What ties an account's slots together is how the client reaches the registry.
Each wallet operation runs on a destination made for it alone: an op with the
head read before it, or a pass that reads the account's slots and its cell. The
relay and the master see what one operation reads side by side, and no
destination serves a second operation. After an op on a slot the client writes its cell at once, so anyone with
the log sees that slot's op and a change of one cell in consecutive heads; a
cell made in the `deposit.redeem` that names the deposit lets the master
follow a deposit to the cell and from the cell to every slot written beside
it. The amount and time of a redeem and of the op that spends its tokens tie a
deposit to a purchase as well.

The timing of ops is the other leak. The client renews a name for one year
`kRenewLeadSeconds` before its expiry plus a random delay below
`kRenewSpreadSeconds`, each name on its own, and never makes two ops from one
destination. Names bought together still expire on one day and are renewed
within one spread of each other.

## 14. Constants

| Name | Value |
|---|---|
| `kNameSalt` | `"bazarish registry name v1"` |
| `kNameArgon2` | 4096 KiB, 1 pass, 1 lane |
| `kYearSeconds` | 365 days |
| `kClockSkewSeconds` | 5 minutes |
| `kRecordPadBytes` | 1024 (the largest descriptor measures 397 bytes) |
| `kCellBytes` | 64 KiB |
| `kCellIdleSeconds` | 3 years (`kKeyIssueSeconds + kKeyAcceptSeconds`) |
| `kCellWriteDelayMaxSeconds` | 6 hours |
| `kCellKeepaliveSeconds` | 90 days |
| `kFreezeSeconds` | 30 days |
| `kMaxPrepaidYears` | 2 |
| `kOfferMaxSeconds` | 7 days |
| `kOwnerScanGap` | 8 |
| `kOpMemorySeconds` | 30 days |
| `kFreeWritesPerHour` | 60 |
| `kPageEntries` | 256 |
| `kDepositPuzzleBits` | 10 |
| `kCreditConfirmations` | 10 |
| `kRenewLeadSeconds` | 30 days |
| `kRenewSpreadSeconds` | 24 hours |
| `kCellFeeUsd` | 10 |
| Token denominations, USD | 1, 2, 5, 10, 20, 50, 100, 200, 500, 1000 |
| Token key | RSA-4096, RFC 9474 RSABSSA-SHA384-PSS-Randomized |
| `kKeyIssueSeconds` | 1 year |
| `kKeyAcceptSeconds` | 3 years |
| `kKeyNoticeSeconds` | 30 days |
| `kTokenRefreshLeadSeconds` | 180 days |
| `kGiftReturnLeadSeconds` | 7 days |
| `kMaxDeposits` | 10 |
| `kRemovalNoticeSeconds` | 7 days |
| `kLookupAnswers` | 3 |

`kYearSeconds` through `kTokenRefreshLeadSeconds` and the prices are the
`rules` set of section 4: they change only by a new version in the log.
