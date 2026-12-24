# Federated resolution & contact discovery

Specifies how a client discovers a contact it knows only by a small scannable identifier or by
name, over I2P, with the home server learning nothing about it - it is not on the
path - and nothing between the two ends able to forge the result: on the
descriptor path the fingerprint anchors it outright, and on the name path the
registry's log leaves only which owner key holds a name to be trusted
(*Residual trust*, below). The identity/certificate formats are in `../Identity.md`, the I2P transport
in `Federation.md` and the alias registry in `AliasRegistry.md`.

## Two artifacts

- **Descriptor** - a small, single-QR pointer:
  ```
  https://bazari.sh/#invite?v=1&fp=<52-char base32 fingerprint>&dest=<b33>.b32.i2p&key=<card key>[&name=<percent-encoded>]
  ```
  identity (`fp`) + the user's **own** destination (`dest`, a b33 `.b32.i2p` host)
  + the card key that seals the card fetch (`key`, 32 bytes as unpadded base64url;
  a link without it, or with any other length, is refused),
  plus an optional `name` the
  inviter advertises (percent-encoded). The recipient adopts `name` as the
  contact's local display name at add time - a one-time static label, never
  re-fetched or transmitted afterwards (`Messages.md`).
  Rendered for humans as `fp:b33` (the `:` distinguishes it from an alias). It
  points at the contact card.
- **Contact card** - signed by the user's root (`t`, `issuedAt`, `kind`, `dest`, `epochs`, `servingKey`, `revocation`, the owner taken from the root's keys in the signature frame; it names no device), fetched live and
  verified against `fp` (`../Identity.md`). It names **no server**: a card that
  did would tell every contact who hosts its owner, and let two cards be compared
  for co-location.

An invite carries the descriptor; the card is fetched live. The user's server
must be reachable at add-time; the invite fits one QR, the card is always fresh,
and the home server never sees who is being added (below).

## Two lookups, different trust

1. **Card fetch - `fp` is known** (from a descriptor/QR). Fetch the contact card
   for `fp` at `dest`. `fp` is the integrity anchor: the card is user-signed and
   verified against `fp`, so the serving server can only withhold, never forge.

   The fetch is **direct over I2P**: the client dials `dest` from a fresh
   transient destination, so the requester's own server is not on the path and
   learns nothing of the identity being added. Without a router the client
   reports that the fetch is unavailable.

   Query and answer are sealed under the descriptor's card key (*Card-fetch
   protocol*, below) inside an I2P stream that is encrypted and authenticated to
   the destination.

   The **destination is the capability**. A b33 (blinded `.b32.i2p`) address cannot be
   guessed and cannot be recovered from the network - a floodfill holds only the
   day's blinded key - so the only way to reach the card is to have received
   the descriptor. The destination answers for its own user alone, so the fetch
   cannot be used to ask a server whether it hosts some other fingerprint. A
   caller whose descriptor is out of date reaches nothing and knows to ask for a
   fresh one. Raising a new destination retires every descriptor already shared,
   and generates a new serving key with it.
2. **Alias resolve - `fp` is unknown.** `alias` -> descriptor. This is the only
   step without an `fp` anchor, so it is the step where MITM and the trusted
   alias->identity binding apply. Served by the alias registry.

## Address / contact forms

| Form | Meaning | Trust |
|---|---|---|
| `<fp>:<b33>` (descriptor) | identity + direct route; primary QR/link | strongest - `fp` anchor, no substitution, and nothing in between to learn `fp` |
| `<alias>`, `<alias>-<word>` | name in the alias registry, with the owner's word when one is set | trusted alias->`fp` binding; UI must show the resolved `fp` for out-of-band verification |

Aliases are global: there is one registry.

## Transport: direct dialling

The client dials `srv` (card fetch) or the registry's relays and master (alias resolve) itself,
over a **fresh transient I2P destination**. I2P encrypts the stream end to end to
the destination, and the `.b32.i2p` address is itself a commitment to the
destination key; the target observes only an unlinkable transient. A `.b32.i2p`
host is therefore the unit of cross-server reachability (`Facade.md`).

## Card-fetch protocol (`fp` -> contact card)

```
client has descriptor {fp, dest, key}
  seal(k, m) = nonce(12, random) || ChaCha20-Poly1305(HKDF-SHA256(key, salt = "", info = k), nonce, m)
  query   = seal("bazarish card request v1", { v, fp })
  -> dial srv (direct dial over a transient I2P destination)
  srv opens the query with its user's card key; answers only for its own user's fp:
  response = seal("bazarish card reply v1", <card DER>)
  client: open, verify card signature; assert signer fingerprint == fp, card.dest is a b33 .b32.i2p host
```

`key` is the account's **card key**: 32 random bytes the account makes once, keeps
with its profile (so it survives a backup and travels with device pairing) and hands
to its server service with every card it publishes; the server service gives it to the messaging server
with the card. It reaches a contact only inside the descriptor - an invite link, a
QR, an alias record - or inside the `bootstrap` block of a contact request and its
acceptance, so a contact who came in by request can share the descriptor onward.
The stream is already confidential to `srv`; the seal is against whatever relays it
before that - a gateway is the client's router and reads everything the application
does not seal, and without the key it learns neither whose card was asked for nor
the card. A query sealed under another key is answered `CARD_UNKNOWN`, the same as
a fingerprint the destination does not serve. Integrity is still the `fp` anchor.

## Alias resolve (`alias` -> descriptor)

A name is looked up in the alias registry (`AliasRegistry.md`). The client
derives the name's slot and the key of its record from the name itself, reads
the slot with its proof from three nodes picked at random among the built-in
relays and the master, checks every
answer against the built-in root, and opens the record to get the descriptor.
It then runs the card fetch above with it.

- **Integrity**: a head is signed by a key the root certifies, the leaf is proven
  against it, and the record is signed by the name's owner key. A relay or the
  path can withhold an answer and nothing more.
- **Confidentiality** of which name is looked up: the slot id is a hash of a
  slow derivation of the name, read from a one-time destination, so a relay
  learns which slot was read and the name only by guessing it.
- **Residual trust**: which owner key holds a name is the log's to say. The
  defence left is **surfacing the resolved `fp`** (safety-number style) - the
  fingerprint the client adds is returned to whatever asked for the add, so it
  can be compared out of band afterwards.

### The alias grammar

`a-z` and `0-9` only, case-insensitive: a name is folded to lowercase as the
single canonical form (`Alice` == `alice`), so case-variant duplicates cannot
exist. No separators and no non-ASCII - a separator would let two names differ by
a character nobody reads. The length bounds are `kAliasMinLength` and
`kAliasMaxLength` in the core (1-16), and **both sides are built with the same
constants**: a client normalizes what was typed against them before it derives
the slot, and the registry sells no name outside them. The cap also keeps an alias
structurally distinct from the 52-character base32 fingerprint, so the two can
never be confused.

A client reads whatever is typed into its add field that is not an invite link
(`https://bazari.sh/#invite?...`) as an alias, with or without the `!` sigil; a
fingerprint is never a way to add a contact. In message text the sigil stays
required, or every word would be a name.

### The owner's word

An owner may give a name a **word**: the same grammar as a name (`a-z`, `0-9`,
case-folded, 1 to `kAliasWordMaxLength` = 16), written after a dash -
`!alice-secret`. The record of a name with a word is sealed under a key derived
from the name and the word together, so the bare name and any other word find
the name taken and pointing nowhere, the same as a name whose owner binds it to
nothing. The word is meant to be published along with the name wherever the
owner shares it, and changed when it leaks into a spammer's list: the owner
seals the record again under the new word, and nothing else about the name
changes. A transfer leaves the new owner to choose its own.

### What a name can answer

A name is free, taken and pointing nowhere, or pointing at a descriptor. A taken
name points nowhere when its owner bound it to nothing, when the word asked
with is not its word, or when it has expired and is frozen
(`AliasRegistry.md`, section 12). A client cannot tell those apart.

A name that stops resolving is not a contact lost: resolve is an **onboarding**
step, and whoever already holds a descriptor keeps messaging over dest-routing
without ever consulting the registry again. Only new lookups stop.

## What is hidden from whom

| Party | Card fetch | Alias resolve |
|---|---|---|
| The requester's own server | Nothing: it is not on the path | Nothing: it is not on the path |
| I2P network | nothing: the stream is encrypted and authenticated to the destination | the same |
| Target (the serving server / a relay or the master) | the `fp` (it serves that card) and that someone holding the descriptor asked | the slot read, and the name only by guessing it; requester unlinkable on direct path |
| Client | the verified card | the verified descriptor -> card |

Telling a taken name from a free one is open to anyone who guesses the name, at the cost of the name derivation (`AliasRegistry.md`). The **card fetch** is protected: it answers only on the account's own destination, which has to have been shared, and never through a facade, so a contact cannot try the descriptor it holds against other servers to learn which one hosts its owner.
