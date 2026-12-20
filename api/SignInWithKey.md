# Sign-in-with-key (login blob)

A Bazarish key is a login. A site issues a **challenge**, the user signs it in
their client, and pastes the **login blob** back, or the client hands it to the
site over I2P; the site recovers the signer's fingerprint and starts a session. The private key never enters the browser.

This document is the whole of authentication by signature: the signed request
(section 1), the challenge and the blob built on it (sections 2 and 3), how a
verifier checks a login (section 4), what a client must do before it signs
(section 5) and how it may hand the blob over itself (section 6).

Every verifier in the project speaks this one contract: the server-service portal
(`ServicePortal.md`) and the admin panel
(`AdminPanel.md`). A site outside the project verifies logins with
[auth-sdk](https://github.com/bazarish/auth-sdk), which implements the verifier
side in Go, Rust, Python and JavaScript.

## 1. The signed request

A signed request is five values that say who made it, when, and that nothing in
it was changed. It is the project's one signature scheme for authentication, and
four things carry it:

- a **login blob** (section 3);
- the client API's **first contact**: the tunnel hello, which carries the five
  values inside its sealed frame and signs method `BZ-TUNNEL`, path `/hello`,
  body the CBOR map `{"secret": <the hello's fresh secret>, "server": <the
  fingerprint of the server it is for>}` (`ClientApi.md`). The hello is signed by a
  device's own keys, not the root, and names its signer by the device's
  certificate (`X-Bazarish-Device`, below) instead of `X-Bazarish-Keys`;
- every **operator call** - from the admin panel to a service, and between the
  messaging server and the server service - where the callee then requires the
  signer's fingerprint to be in its configured operator set (`AdminPanel.md`);
- every **management call** from the app to a host it manages - a server's admin
  panel, a gateway, a bot host (`Architecture.md`, 19) - which names the host it
  is for (*Naming the host*, below).

### Encodings

- base64 is the standard alphabet with padding (RFC 4648 section 4);
- hex is lowercase;
- a time is whole seconds since the Unix epoch, in decimal.

### The canonical string

The **base string** names the request:

```
"v2\n" + t + "\n" + METHOD + "\n" + target + "\n" + hex(keyDigest(body)) + "\n"
```

`keyDigest(x)` is `SHA-256(x) XOR SHA3-256(x)`, the protocol's one hash.

`target` is the request target exactly as sent: the path, and `?` and the query
when there is one - a verifier that acts on a query parameter acts on what was
signed.
`body` is the request body's bytes, empty when there is none. The **signed
string** is the base string followed by `n + "\n"`, with `n` exactly as it
travels.

### The values

| Header | Holds |
|---|---|
| `X-Bazarish-Keys` | base64 of the JSON `{"c": base64(Ed25519 SPKI DER), "pq": base64(ML-DSA-65 SPKI DER)}`: the signer's two public keys |
| `X-Bazarish-Device` | in a device's request, in place of `X-Bazarish-Keys`: base64 of the device's certificate (`Identity.md`), whose keys are the signer's |
| `X-Bazarish-Timestamp` | `t`, when it was signed |
| `X-Bazarish-Nonce` | `n`, 16 random bytes, base64, fresh for every request |
| `X-Bazarish-Sig-Classical` | base64 of the Ed25519 signature (RFC 8032, pure) over the signed string |
| `X-Bazarish-Sig-Pq` | base64 of the ML-DSA-65 signature (FIPS 204, empty context) over the signed string |

Both halves sign the same bytes, and both must verify - one alone proves
nothing.

### Naming the host

One account administers several hosts, and the same key is an administrator on
each. A management call therefore names the host it is for: its signed string is

```
"v3\n" + fingerprint + "\n" + the signed string above
```

where `fingerprint` is the fingerprint of the host's node key, the one its
management link names. The host rebuilds the string with its own fingerprint, so
a call one host received does not verify at another.

### Verifying one

1. `t` is within 300 s of the verifier's clock, either side.
2. The `c` key is Ed25519 and the `pq` key is ML-DSA-65. A key of any other type
   in either slot fails: a classical key in the pq slot is a downgrade.
3. Both signatures verify over the signed string, rebuilt from the request as it
   arrived.
4. The signer's **fingerprint** is derived from the keys: the identity
   fingerprint of `Identity.md`, 52 characters. This is *who signed*, with no
   prior key exchange.

A device's request is verified the same way with its certificate in place of
the keys: the certificate must verify under the root it names, its keys are the
ones steps 2 and 3 check, and the signer is that root's account, acting as the
device the certificate names, in the role it states.

Where a request must be accepted once, the verifier also remembers every
accepted `n` for the window and refuses it a second time. A legitimate resend
carries a fresh nonce and passes; a captured request replayed verbatim does not,
and editing its nonce breaks both signatures. The client API keeps such a
cache, and so does every operator endpoint: there the nonce is remembered only
after the caller is found among the operators, so a stranger cannot fill the
cache. A login does not need one: its challenge is single-use (section 4).

## 2. The challenge

Minted by the site as a link: `bazarish://sign?c=` followed by the base64url
(RFC 4648 section 5, no padding) of this JSON. The link is the challenge: the site
shows it as text, a link or a QR code, the client signs it in this spelling even
when it arrived as `https://bazari.sh/#sign?c=` (`Architecture.md`), and it comes
back with the blob. A site may also show a link that leads to a challenge (*A link
to a challenge*).

```json
{
  "v": 1,
  "nonce": "5f3c...",
  "ts": 1756600000,
  "consumer": {
    "name": "Bazarish admin panel",
    "place": ["https://panel.example", "http://panel.b32.i2p"],
    "role": "Administrator"
  },
  "tag": "9ab1...",
  "callback": "http://api.b32.i2p/login/callback"
}
```

| Field | Meaning |
|---|---|
| `v` | Envelope version, the number `1`. A client refuses any other version. |
| `nonce` | 16 random bytes, hex. Single use. Not the blob's `n`: this one belongs to the challenge. |
| `ts` | When the challenge was minted, seconds, a number. Verified within a freshness window (300 s, either side). |
| `consumer` | Who consumes the signature. Shown to the user before signing. |
| `tag` | `hex(HMAC-SHA256(secret, nonce + "\n" + ts + "\n" + canonical(consumer) + "\n" + callback))` under a portal-local secret, with `callback` the empty string when the challenge has none. The portal recognises its own challenge without keeping state, and **neither the label nor the callback can be changed after minting**. |
| `callback` | Optional. A `.b32.i2p` address where the client may send the blob itself (section 6). Covered by the tag. |

`canonical(consumer)` is the compact JSON object with keys in lexicographic
order - `{"name":...,"place":...,"role":...}` - which is what the tag covers and
what a verifier compares. Strings are UTF-8 with no `\u` escapes: a non-ASCII
name is written as itself. Only the verifier that minted a challenge ever computes
its tag; the client does not check it.

The site gives the challenge to the user and receives it back together with the
blob. Because of the tag it does not have to remember what it issued, only which
nonces have been consumed.

### A link to a challenge

A challenge with several places and a callback makes a dense QR code. A site may
show a short link to its challenge instead:

```
bazarish://sign?at=<host><path>&key=<key>
bazarish://sign?at=panel.b32.i2p/login/c/5f3c...&key=Qm9i...
```

The host and path follow the callback's rules (section 6): a `.b32.i2p` host, no
port, a path that starts with `/`, at most 256 bytes with `http://` in front. The
`key` (section 6, *The key*) is required; a link without it is refused. The client
fetches the path from a one-off I2P address with `GET <path>`. A `200` answer's
body is the challenge sealed under the key and nothing else, the challenge at most
4096 bytes; any other status is shown as the site's refusal. The client
keeps the key with the challenge it fetched, so it can seal the answer as well.

The challenge behind a link must carry a callback on the host the link named.
The client refuses one without a callback or with a callback elsewhere: a link
cannot pass on another place's challenge. A challenge that passes this check is
handled like one given in a `sign?c=` link.

### The consumer

| Field | What it holds | Limit, UTF-8 bytes |
|---|---|---|
| `name` | The resource as it calls itself, in the words on its own pages | 96 |
| `place` | **A list** of every address it answers at - URL, b32, host:port - in a stable order, because the tag covers the list. At most 4 | 256 each |
| `role` | What is being signed into: `Administrator`, `Account owner` | 48 |

All three are required and non-empty, and `place` holds at least one address.
Each field is well-formed UTF-8, and none may carry a code point that breaks a
line or reorders the text around it:

| Code points | What they are |
|---|---|
| U+0000-U+001F, U+007F-U+009F | C0 controls, DEL, C1 controls (NEL among them) |
| U+2028, U+2029 | Line and paragraph separators |
| U+061C, U+200E, U+200F | Arabic letter mark, left-to-right and right-to-left marks |
| U+202A-U+202E, U+2066-U+2069 | Bidi embeddings, overrides and isolates |

A `name` with a newline in it could render a `place` line of its own in the
client's window, and a bidi override could show an address in an order other
than the one it has - which is also why `place` is a list. The set is closed and
written out here, so every implementation refuses exactly the same strings. Joiners (U+200C, U+200D) stay allowed: they are part of the spelling in
Persian, Indic scripts and emoji, and break nothing. A challenge that breaks any
of these rules is not signed.

`place` is a list because a site is often reachable two ways at once, over
clearnet and over I2P, and a user compares the address they arrived at with the
list. The cap of 4 keeps that comparison short. With more than one place the
client says **"If the address you came to is not in the list, do not sign."**

What each of the project's verifiers puts there:

| Verifier | name | place | role |
|---|---|---|---|
| Server service portal | `portal.name`, else "Bazarish server" | `portal.address`, else all of `portal.links` | `portal.role`, else Account owner |
| Admin panel | `consumer.name`, else "Bazarish admin panel" | `consumer.place`, else where it listens | `consumer.role`, else Administrator |

`name` and `role` are strings in the configuration file; `address`, `links` and `place` are lists.

A verifier with no address to name does not start. `place` is what the user
has in their address bar, so a verifier fronted under a name of its own says so
in its config.

The server service's consumer and the admin panel's are **live**: an operator
edits them in the panel (the server service's as `loginConsumer` on
`/v1/account/settings`, the panel's own in its settings), a change takes effect
on the next challenge, and it is written back to the config file (`portal.*`,
`consumer.*`). A challenge issued before the change names the old consumer and
stops verifying; the user loads a fresh one.

## 3. The blob

Produced by the client, `base64(JSON)`:

```json
{"k": "...", "t": "1756600004", "n": "...", "c": "...", "p": "...", "c2": "...", "p2": "..."}
```

It is a signed request (section 1) whose five values travel as the blob's fields,
over method `BZ-LOGIN`, path `/portal/login` and body =
the challenge exactly as issued, the whole link. A login is signed by
the account's root, so only a primary device signs one (`Identity.md`). The string signed is therefore

```
"v2\n" + t + "\nBZ-LOGIN\n/portal/login\n" + hex(keyDigest(challenge)) + "\n" + n + "\n"
```

| Field | Value of | Meaning |
|---|---|---|
| `k` | `X-Bazarish-Keys` | The signer's public keys, Ed25519 + ML-DSA. The verifier derives the fingerprint from them: this is *who signed*. |
| `t` | `X-Bazarish-Timestamp` | When it was signed, a decimal string. Outside the freshness window the blob is invalid. |
| `n` | `X-Bazarish-Nonce` | The per-request nonce, signed along with the rest. |
| `c` | `X-Bazarish-Sig-Classical` | Ed25519 signature. |
| `p` | `X-Bazarish-Sig-Pq` | ML-DSA-65 signature. |

The fixed method and path are a domain separator: a login blob is not a signature
over any real API call, and no API signature is a login.

## 4. Verification, in order

1. The challenge decodes and `v` is the version this verifier speaks.
2. `consumer` equals this deployment's own consumer, compared canonically.
3. `ts` is within the freshness window.
4. `tag` matches over the consumer and the callback, the empty string when there
   is none - the challenge was minted here and its callback is the one minted
   with it. The comparison is constant-time. A verifier that skips this step
   accepts a blob sent to an address it never named.
5. The blob verifies as a signed request (section 1) over the login's method,
   path and challenge: `t` fresh, both key types correct, both signatures valid.
   The fingerprint is derived from `k`.
6. The challenge's `nonce` is consumed: remembered for the window and refused a
   second time. It is consumed **after** the signature check, so an invalid blob
   cannot consume a valid challenge.

What the fingerprint is then allowed to open is for the verifier to decide: an
account at the portal, a configured administrator at the panel.

Steps 2 and 4 are what bind a signature to one place: a blob captured at one
verifier carries a challenge no other verifier minted, and re-labelling that
challenge or changing its callback breaks the tag.

## 5. What the client must do

Before signing, the client **reads the consumer out of the challenge and shows
all three fields**, and it **refuses to sign** a challenge that is not a
sign link in either spelling, does not decode, is of another version, does not name a
complete consumer, or names a callback that breaks section 6. A challenge fetched
by a link is also refused when its callback does not go back to the link's host
(section 2).

The client shows the consumer as what the challenge states about itself and asks
the user to compare it with the site in front of them.

## 6. Handing the blob over

A challenge may carry a `callback`, and then the client can deliver the blob
itself instead of the user pasting it.

The callback is `http://` + host + path, at most 256 bytes:

- the host is a `.b32.i2p` address, b32 or b33. It does not have to be one of
  the consumer's places: a place is where the user opens the site, and the
  callback may be any I2P address of the verifier, its API for one;
- no port, no user, no fragment; the path starts with `/` and holds only letters,
  digits and `-._~!$&'()*+,;=:@/?%`.

The client refuses a challenge whose callback breaks this, so the signature goes
only over I2P. The tag covers the callback, and the verifier must check it
(section 4, step 4). A challenge whose callback was edited no longer matches its
tag, so a blob sent to an edited callback opens nothing.

With a callback the client offers Send beside Copy and does not show where it
sends: what the user compares is the consumer. Send becomes available **5 seconds** after the challenge is shown, and
only a press sends: not scanning a code, not opening a link.

The client sends from a one-off I2P address, never from the account's own, so
the site learns nothing it would not learn from a pasted blob:

```
POST <path> HTTP/1.1
Host: <host>
Content-Type: application/json

{"nonce": "<the challenge's nonce>", "sealed": base64(seal("bazarish sign-in answer v1",
    {"challenge": "bazarish://sign?c=...", "blob": "..."}))}
```

The site finds the key by the nonce, opens the answer and checks that the
challenge inside carries that nonce; an answer that does not open, or opens to
another challenge, is refused (`403`). An answer it took gets `200` with a
receipt, the nonce sealed under the same key:

```
{"receipt": base64(seal("bazarish sign-in receipt v1", <the challenge's nonce>))}
```

### The key

A link that hands a challenge over I2P - a `sign?at=` link, or a `sign?c=` link
whose challenge carries a callback - ends in `&key=`: 32 random bytes as base64url
without padding, which the site makes for that one challenge and keeps beside its
nonce until the sign-in ends. Both exchanges over I2P are sealed under it:

```
seal(label, m) = nonce(12, random) || ChaCha20-Poly1305(HKDF-SHA256(key, salt = "", info = label), nonce, m)
challenge fetched by at=:   seal("bazarish sign-in challenge v1", <the challenge link>)
answer to the callback:     seal("bazarish sign-in answer v1", {"challenge", "blob"})
receipt from the site:      seal("bazarish sign-in receipt v1", <the challenge's nonce>)
```

The client's router may be a gateway, which reads whatever the application does
not seal; the key reaches the client in the link or the QR code, past the gateway,
so the gateway sees neither the challenge nor the blob. The key is not part of the
challenge: the tag does not cover it, the client signs and sends the challenge
without it, and a verifier never sees it in a blob. A `sign?c=` link with a
callback and no key can still be signed and its blob copied, but not sent. A
challenge without a callback - pasted into a browser form - needs no key.

A 2xx status with a receipt that opens to the challenge's nonce means accepted;
a 2xx without one is shown as a wrong answer, since only the site holds the key a
receipt is sealed under and a gateway could otherwise claim the blob arrived.
Any other status is shown as the site's refusal. The client follows no redirect
and shows nothing of the answer's body. What the
site does next is its own: it verifies (section 4) and lets in the browser that
showed the challenge, which it finds by the challenge's nonce.

## 7. What the consumer binds

A challenge names the place where its session opens, and only that place's
verifier accepts the blob (section 4, steps 2 and 4). A site that relays a genuine
challenge of another service shows the user a consumer that differs from the
address they are at; the user's comparison in the client's window is the check
against it.
