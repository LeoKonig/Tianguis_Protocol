# Tianguis Core v0.3 (draft)

> This is the English translation. The Spanish version in [../es/core.md](../es/core.md) is normative until the project decides otherwise.

## Status, scope and principles

**Tianguis** is a protocol that lets independent studios and stores publish, sell and verify games and apps without a central server. As in a *tianguis* (a Mexican open-air market), nobody owns the square: each instance is a **stall** (*puesto*) with its own rules, and all of them share the same space. Each store keeps its own brand, for example "Zimapanio Games, a stall of the Tianguis". The specification is split into three parts, one per file:

| Part | Covers | Who implements it |
| --- | --- | --- |
| Tianguis Core (this file) | Identities, objects, signatures, manifests, receipts, grants and seals | Every client, stall or tool |
| Tianguis Federation | ActivityPub transport, policies between stalls, migration and discovery | Servers that federate |
| Tianguis Extensions | Mobile, external channels and future extensions | Only those who need them |

The reference client app is also called Tianguis. A CLI tool can implement Core alone: verifying signatures, manifests and receipts without speaking ActivityPub. Payments, network governance and advanced provenance are out of scope for v0.3.

The key words MUST, MUST NOT, SHOULD and MAY are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

**Principles**

1. **The game belongs to the studio, not to the store.** Its identity and its releases are signed with the studio's key. Any store can list it, and none can alter it.
2. **Verifiable without trusting the server.** Every important object is signed. A client MUST be able to verify it even when it comes from an unknown mirror.
3. **DRM-free by default.** A purchased game MUST keep installing and running even if the store where it was bought disappears.
4. **Federation without automatic trust.** Each instance decides whom it federates with, what it shows and what it blocks.
5. **Protocol before implementation.** Anyone MAY implement a compatible store or launcher in any language.
6. **Reuse standards.** Strict JSON with JCS, Ed25519, ActivityPub as transport, HTTP Message Signatures and BitTorrent. No cryptocurrency or blockchain is created.
7. **The user is not the product.** Nothing in the protocol tracks, profiles or remotely controls the player. See User freedom and privacy.
8. **No channel is mandatory.** A studio or store MAY also distribute through Google Play, F-Droid, Uptodown or any other channel, without depending on any of them.

## Terminology

| Term | Definition |
| --- | --- |
| Instance | A server that implements the protocol. It can host studios, a store or both. |
| Studio | An identity that creates games and signs their releases. It can be a person or an organization. |
| Store | An instance that lists games, processes payments and issues receipts. |
| Game | A game or app with a permanent identity, independent of any store. The `kind` field tells them apart. |
| Release | A specific version of a game for one platform, with its files. |
| Listing | A store's offer for a game: price, currency, regions. |
| Receipt | Proof, signed by a store, that an account bought a game. |
| Player | An account on an instance that buys, installs and reviews. |
| Client | Desktop launcher, mobile app, web or CLI that verifies and installs games and apps. |

A single instance MAY play several roles. For example, `zimapanio.games` can host the studio and its own store.

A store MAY sell titles from many studios, hosted on the same instance or on others. Each studio keeps its keys and authorizes each store with a `Grant` with the `sell` capability (see Grants).

## Actors

Players, studios and stores share the same base type: an actor with Ed25519 keys and a signed identity document. What changes is their role and what they can sign. The identity is the key, not the server that hosts it. Where actors are hosted, the instance types and how actors move are defined in Tianguis Federation.

| Actor | Identifier | What it can sign |
| --- | --- | --- |
| Player | `player:<fingerprint>` | Reviews, download challenges, receipt transfers |
| Studio | `studio:<fingerprint>` | Titles, releases, grants |
| Store | `store:<fingerprint>` | Listings, receipts, grants |
| Instance | `instance:<domain>` | HTTP requests only; never content objects |

**People and studios.** A person MAY be a player and, at the same time, a member of one or more studios. The `Studio` document lists its members' keys and what each one may sign, for example publishing releases or only answering reviews. A one-person studio is advised not to reuse the keys of its player account.

## Identity, authority and replicas

Three distinct concepts: **identity** is defined by the actor's root key. **Authority** is the set of keys allowed to sign each type of object. **Replicas** are copies of signed objects that any server can host without gaining authority over them. A host can therefore disappear without the identity disappearing, and a malicious replica cannot invent valid changes.

**Identifiers**

- Key: `ed25519:<public key in base64url>`.
- Actor: `player:`, `studio:` or `store:` followed by the fingerprint: SHA-256 of the root key, in base32, truncated to 26 characters.
- Title: `game:<studio fingerprint>:<slug>`. It is permanent and MUST NOT be reused.
- Human-readable alias: `@name@domain`, resolved with WebFinger. It is informative only: the real identity is the fingerprint.

**Key hierarchy**

1. **Root key.** Kept offline. It only signs the identity document, rotations and revocations.
2. **Operation keys.** Sign day-to-day objects. Each declares which object types it may sign (`scope`) and expires (recommended maximum: 12 months).
3. **Recovery keys.** Optional. See Recovery.

**Identity document.** Signed by the root key. It contains: root key, operation keys with their `scope` and validity, members (for studios), recovery keys, hosts (`hosts`), custody (`custody`), sequence number (`seq`) and hash of the previous document (`previous`).

- A document with a higher `seq` replaces the previous one. The client MUST remember the highest `seq` it has seen and reject a lower one, so an old replica cannot bring back an outdated document.
- `previous` chains the versions. Two documents with the same `seq` and different content prove that the root key was compromised, and the client MUST stop trusting both.
- The client SHOULD query at least two hosts before accepting a new document.

**Replicas.** Any server MAY host copies of signed objects. Hosting does not grant authority. Replicating objects is not the same as replicating services: a signed review can be copied freely, but editing it, moderating a community or selling requires one's own keys or grants.

**Time and revocation**

| Field | Set by | Value as evidence |
| --- | --- | --- |
| `signedAt` | The signer | A claim: an attacker holding the key can write any date |
| `publishedAt` | The author | A claim |
| `observedAt` | An independent witness: the client itself, an instance or a transparency log | Evidence that the object already existed at that date |
| `revokedAt` | The root key, in the `Revocation` object | From when the key stops being trusted |

- Only the root key can revoke an operation key. A false revocation requires the root key.
- After a key is revoked, an object signed with it is accepted only if there is an `observedAt` earlier than `revokedAt` from a witness the client trusts. The object's own `signedAt` is never enough.
- Every client records the `observedAt` of every object the first time it sees it. An instance MAY publish signed `Observation` objects (object hash and date) as a witness for others.
- An offline client cannot know about revocations it has not received. When it reconnects it MUST update revocations before installing or updating. A revocation never uninstalls or disables what is already installed.

**Recovery.** The identity document MAY declare recovery keys with a threshold, for example 2 of 3. Together they can sign a new root key, but the change only takes effect after 7 days, during which the current root key can veto it. Without declared recovery keys, losing the root key cannot be remedied.

**Buyer identity.** The player has a backed-up purchase seed. From it, a different key is derived for each purchase (hardened derivation, such as SLIP-0010 for Ed25519). From the outside, purchases cannot be linked to one another, and with the seed the player recovers all their keys. The seed MAY be protected with the same recovery keys as the player identity.

**Certificates and keys: who manages what**

| Certificate or key | Managed by | Purpose |
| --- | --- | --- |
| TLS certificate (HTTPS) | Each instance, for example with ACME and Let's Encrypt | Encrypt traffic for its domain |
| Instance key | Each instance | Sign HTTP requests between servers |
| Store keys | The store | Sign listings, receipts and grants |
| Studio keys | The studio | Sign its identity, titles, releases and grants |
| Purchase seed | The player | Derive the keys for their receipts |
| APK signing certificate | The studio, or the external channel if it re-signs | Let Android install and update (Extensions) |

- An instance that hosts studios MUST NOT hold any studio's root key.
- It MAY hold operation keys only if the studio grants it with a `Grant` with the `custody` capability, and the studio's document MUST declare it.
- Losing the TLS certificate or the instance key does not affect titles or receipts. It only interrupts federation until the instance publishes new keys.

## Object model

Core objects are strict JSON, not JSON-LD. JCS orders the bytes of a JSON document, but it does not unify JSON-LD meaning: two equivalent JSON-LD documents can produce different signatures. ActivityPub only transports these objects (Federation).

**Format rules**

- UTF-8, no duplicate keys, no `@context`.
- Every object carries `"tianguis": "0.3"` and `"type"`.
- Numbers are integers only. Prices are decimal text with an ISO 4217 currency: `"5.00 USD"`.
- Dates in RFC 3339, always in UTC with `Z`.
- Extension fields go inside an object named after the extension and are part of what is signed.

| Object | Signed by | Required fields | Mutable |
| --- | --- | --- | --- |
| `Player`, `Studio`, `Store` | The actor's root key | id, keys, seq, previous | Yes, by sequence |
| `Game` | Studio | id, studio, kind, formFactors, title, slug, license, antiFeatures, seq | Yes, by sequence |
| `Release` | Studio | id, game, version, platform, manifest, publishedAt | No |
| `Listing` | Store | id, game, store, price, regions, grant, validUntil | Yes, replaceable |
| `Receipt` | Store | id, game, store, buyer, issuedAt, scope, licenseTerms, grant | No |
| `Grant` | Grantor | id, issuer, subject, capability, scope, delegable, validUntil | No; revoked instead |
| `Revocation` | Root key or the object's issuer | id, target, revokedAt, reason | No |
| `Transfer` | Receipt owner | id, receipt, newBuyer | No |
| `Review` | Player | id, game, author, rating, content, receipt? | Yes, by the author |
| `Observation` | Witness | objectHash, observedAt | No |
| `Attestation` | Seal issuer | id, issuer, subject, claim, disclosure, validUntil | No; revoked instead |

**`Game` example**

```json
{
  "tianguis": "0.3",
  "type": "Game",
  "id": "game:k7x2…q9:quiz-generals",
  "studio": "studio:k7x2…q9",
  "kind": "game",
  "formFactors": ["desktop", "mobile"],
  "title": "Quiz Generals",
  "slug": "quiz-generals",
  "license": "proprietary",
  "antiFeatures": [],
  "tags": ["trivia", "multiplayer"],
  "seq": 3
}
```

- A `Release` is immutable. Fixing a mistake means publishing a new version.
- A `Listing` MUST NOT change `Game` data. It only describes that store's offer, and it MUST cite the `Grant` that authorizes it.

## Signatures

Each signed object travels in an envelope that separates the content from its signatures. The signature is computed over the content canonicalized with JCS ([RFC 8785](https://www.rfc-editor.org/rfc/rfc8785)). Because objects are strict JSON, two implementations produce exactly the same bytes.

```json
{
  "payload": { "tianguis": "0.3", "type": "Release", "id": "…", "version": "1.2.0" },
  "signatures": [
    { "key": "ed25519:Mx3…", "alg": "Ed25519", "signedAt": "2026-12-21T06:00:00Z", "sig": "base64url…" }
  ]
}
```

**Signed message** = `"tianguis/0.3\n" + type + "\n" + JCS(payload)`. The prefix prevents reusing a signature from one object type on another.

**Verification**

1. Fetch the signer's identity document with the highest known `seq` and validate it with its root key.
2. Check that the key is in that document and that its `scope` includes the object's `type`.
3. If the key was revoked, require an `observedAt` earlier than `revokedAt` (see Time and revocation).
4. Recompute JCS of the payload and verify the Ed25519 signature.
5. If any step fails, reject. A client MUST NOT present an unverified object as authentic.

An envelope MAY carry several signatures, for example the studio's and an auditor's. The client decides how many to require.

**Test vectors.** The specification MUST publish, for each object type, examples with test keys, canonicalized bytes and expected signatures. An implementation is compatible only if it reproduces all of them.

## Release manifest and distribution

The manifest lists every file with its size and hash. It does not matter where a file is downloaded from: if the hashes match the signed manifest, the file is authentic. But a correct hash is not enough to install safely, so the manifest also has rules for paths and limits.

```json
{
  "tianguis": "0.3",
  "type": "Release",
  "game": "game:k7x2…q9:quiz-generals",
  "version": "1.2.0",
  "platform": "linux-x86_64",
  "publishedAt": "2026-12-21T06:00:00Z",
  "launch": { "exec": "bin/quizgenerals", "args": [] },
  "totals": { "files": 2, "bytes": 930734112 },
  "files": [
    { "path": "bin/quizgenerals", "size": 18350112, "sha256": "…", "exec": true },
    { "path": "data/assets.pak", "size": 912384000, "sha256": "…", "chunks": ["sha256:…", "sha256:…"] }
  ],
  "sources": [
    { "kind": "https", "url": "https://cdn.zimapanio.games/qg/1.2.0/" },
    { "kind": "bittorrent-v2", "infohash": "…" }
  ],
  "previous": "release:…1.1.0",
  "requires": { "os": "linux", "glibc": ">=2.31" }
}
```

**Desktop and web platforms.** `windows-x86_64`, `windows-arm64`, `linux-x86_64`, `linux-arm64`, `macos-arm64`, `web-wasm`. A title publishes one `Release` per platform. Mobile platforms are defined in Tianguis Extensions.

**Safe paths.** The client MUST reject the whole release if any path:

- is absolute, starts with a drive letter or contains `\`;
- has empty segments, `.` or `..`;
- contains control characters or is not in Unicode NFC;
- uses reserved Windows names (`CON`, `NUL`, `COM1`…) or ends in a dot or space;
- matches another path when case is ignored, to avoid collisions on case-insensitive file systems.

**File types.** Only regular files and implicit directories. Symbolic links, hard links and special files are forbidden. The only permission declared is `exec`, and it only applies on systems that use it.

**Limits and installation.** Before downloading, the client compares `totals` with the sum of `files` and with free space, and rejects if they do not match. It writes into a temporary folder, verifies size and hash of each file, and only at the end moves everything into place. A file that exceeds its declared `size` is cut off and rejected.

**Chunks.** Files larger than 4 MiB are split into fixed 4 MiB chunks (the last one may be smaller). Each chunk is identified by its SHA-256, and the file is rebuilt by concatenating the chunks in order. The client downloads only the chunks it does not already have from `previous`. Fixed chunks handle changes that shift data poorly; content-defined chunking is left open for v0.4.

**Compression.** Sources MAY serve each chunk compressed with zstd. The hash is always verified over the decompressed data, and the client MUST abort if a chunk expands beyond its declared size. The manifest never points to archives to extract (zip, tar).

**Sources.** Every release MUST have at least one HTTPS source. BitTorrent v2 is optional; it uses SHA-256 per piece, like the manifest. Mirrors do not need the client's trust: they only have to deliver matching bytes.

**Paid files.** The sources of a paid title MAY require a receipt (see Purchases). The manifest stays public, so anyone can verify the files without buying.

## Purchases and receipts

A purchase produces a `Receipt` signed by the store. The receipt is the cryptographic proof of the transaction and of the rights granted. It is not, by itself, the whole legal license: the legal terms are in the document referenced by `licenseTerms`. The signature proves that the store issued that statement, not that its terms are valid in every country.

```json
{
  "tianguis": "0.3",
  "type": "Receipt",
  "id": "receipt:p4m1…:8f31…",
  "game": "game:k7x2…q9:quiz-generals",
  "store": "store:p4m1…",
  "buyer": "ed25519:Jg8…",
  "issuedAt": "2026-12-21T06:30:00Z",
  "scope": { "platforms": "all", "updates": "all", "dlc": [] },
  "licenseTerms": { "url": "https://zimapanio.games/eula/qg-1", "sha256": "…" },
  "grant": "grant:k7x2…:41a…"
}
```

- `buyer` is a key derived from the player's purchase seed (see Buyer identity), not a store account.
- `licenseTerms` includes the hash of the text, so the store cannot change the terms later.
- `grant` points to the `Grant` with the `sell` capability that the studio gave the store. A receipt without such a valid grant MUST be rejected.
- Payment happens outside the protocol, with whichever gateway each store chooses. Taxes, invoices, refunds and chargebacks are the store's responsibility.

**Downloading with a receipt.** For a protected source, the client signs a challenge from the server with the `buyer` key and attaches the receipt. The server verifies both signatures and returns a temporary URL. The title can be served by the studio's server or by any instance holding a `honor-receipts` or `mirror` grant.

**Receipt revocation.** A refund or a transfer produces a `Revocation` of the receipt, signed by the issuing store. The revocation only affects new downloads and updates on servers that know about it. It never uninstalls or disables a copy already installed, and an offline client keeps running what it has.

**If the store disappears.** The receipt remains verifiable with the store's archived public key. The studio and any mirror MAY keep accepting it.

**Resale and transfers.** Each store decides whether its receipts can be transferred and declares it in its `Store` document (`resale: allowed | forbidden`). If the studio's `Grant` sets conditions, the store MUST respect them.

1. The owner signs a `Transfer` naming the new owner's key.
2. The issuing store revokes the previous receipt and issues a new one to the buyer.
3. If the studio's grant sets a resale royalty (`resaleRoyalty`, a percentage), the store MUST pay it to the studio on every resale and record it in its `SaleReport`. If not, any split is agreed outside the protocol.

Since only the issuing store can reissue, there are no duplicate receipts. If that store has disappeared, the receipt can no longer be transferred.

**Settlement with the studio.** Agreed outside the protocol. Core defines an optional `SaleReport` object, signed by the store, so the studio can audit its sales.

## Grants

Any actor MAY grant permissions to another with a signed `Grant`. Every grant is public, expires at `validUntil` and is revoked with `Revocation`.

```json
{
  "tianguis": "0.3",
  "type": "Grant",
  "id": "grant:k7x2…:41a…",
  "issuer": "studio:k7x2…q9",
  "subject": "store:p4m1…",
  "capability": "sell",
  "scope": { "games": ["game:k7x2…q9:quiz-generals"] },
  "conditions": { "minPrice": "5.00 USD", "regions": ["MX", "LATAM"], "resale": "allowed", "resaleRoyalty": "10%" },
  "delegable": false,
  "maxDelegationDepth": 0,
  "parent": null,
  "validUntil": "2027-12-31T23:59:59Z"
}
```

| Capability | Granted by | Effect |
| --- | --- | --- |
| `sell` | Studio → store | May list and sell the given titles |
| `resell` | Studio or store → store | May resell titles or receipts of the grantor |
| `honor-receipts` | Store or studio → store or mirror | Accepts another store's receipts for downloads and updates |
| `endorse-keys` | Any actor → any actor | Vouches that those keys belong to who they claim. Does not allow signing on their behalf |
| `mirror` | Studio → instance | May serve paid files to buyers with a receipt |
| `host` | Studio or player → instance | May host their account and data |
| `custody` | Studio → instance | May hold its operation keys |
| `trust-reviews` | Store → instance | Shows its reviews as trusted |

**Delegation rules**

- By default, a grant cannot be delegated further (`delegable: false`).
- If it is delegable, each delegation MUST cite its parent grant in `parent` and cannot exceed `maxDelegationDepth`.
- A delegated grant MAY only narrow: the same titles or fewer, the same regions or fewer, an equal or higher minimum price, an equal or earlier expiry date. It never gives more power than the grantor has.
- Revoking a grant revokes every grant delegated from it. Receipts issued before the revocation remain valid.
- The list of capabilities can be extended with one's own namespace, for example `zimapanio:beta-access`.

## Seals

A seal is not a certificate issued by an authority. It is an `Attestation`: a statement about another actor, signed by whoever wants to issue it. Each stall and each player decides which issuers they trust for each kind of seal. This makes authenticity seals possible with nobody handing them out.

```json
{
  "tianguis": "0.3",
  "type": "Attestation",
  "id": "att:notaria23.mx:7c1…",
  "issuer": "studio:n0t4…",
  "subject": "studio:k7x2…q9",
  "claim": "legal-holder",
  "disclosure": "committed",
  "value": { "commitment": "sha256:…" },
  "validUntil": "2027-12-31T23:59:59Z"
}
```

**Kinds of seal**

| Kind | Example `claim` values | Who verifies it |
| --- | --- | --- |
| Self-verifiable | `domain` (domain control via `.well-known`), `linked-account` (an account on Codeberg, Mastodon or a website, linked both ways), `key-age` (the key's first `observedAt`), `independent-stores` (how many independent stalls sell it) | Any client, without third parties |
| Third-party attested | `legal-holder`, `tax-registered`, `malware-scan`, `reproducible-build`, `free-license-audit` | Whatever issuer each stall accepts: a notary, a chamber of commerce, another stall, an auditor |
| Community | `community-endorsed` | A threshold of independent stalls, for example 3 of 5 |

Linked accounts follow the same principle as [Keyoxide](https://docs.keyoxide.org/wiki/identity-claims-proofs/): the actor publishes a link to the account in its identity, and the account publishes a link back to the key.

**How much information is shown.** The actor decides, seal by seal, with the `disclosure` field:

| Level | What is published | Example |
| --- | --- | --- |
| `public` | The full data | "Holder: Estudio Zimapanio S.C., tax ID …" |
| `restricted` | That the seal exists; the data is given only to those the actor authorizes | A stall that asks for it before accepting a studio as a seller |
| `committed` | A salted hash of the data. The data and salt can later be revealed as proof | "Holder verified by Notary 23", without publishing the name |

Each stall can thus ask for more or less official information according to its policies and values, and each studio chooses which seals to obtain and how much to show.

**Trust policy.** Each stall publishes which issuers it accepts for each `claim`, in its `Store` document or its `FederationPolicy`. The player's client MAY use its stall's policy or its own.

**Rules so that seals do not become censorship**

- The client MUST show who issued each seal. It MUST NOT show a generic "verified" checkmark.
- No seal is mandatory in the protocol to publish, buy or install.
- Seals are never required from players.
- A stall MAY require seals from the studios it sells. That is its policy, and it publishes it.
- By default, the client MUST NOT hide titles without seals. It only shows them without seals.

## Security and threats

The model assumes that any server, mirror or index can be malicious. What protects the player is the studio's and the store's signatures, not the network.

| Threat | Mitigation in v0.3 | Remaining risk |
| --- | --- | --- |
| Mirror serves an altered file | Hash in the signed manifest | None if the client verifies |
| File written outside the game folder | Safe path rules and installation into a temporary folder | Client implementation bugs |
| Decompression bomb or huge file | `totals`, per-file size and per-chunk expansion limit | None significant |
| Studio impersonation | Identity by fingerprint; the alias is informative only | Users who trust the visible name |
| Stolen operation key | Short expiry, limited `scope`, revocation with `observedAt` | Malicious releases until it is revoked |
| Backdated signature | `signedAt` is not evidence; a witness's `observedAt` is required | Clients without trusted witnesses |
| Replica serves an old identity document | Increasing `seq` and the `previous` chain | Client that never saw the new version |
| Lost root key | Threshold recovery keys with a 7-day veto | No recovery if none were declared |
| Studio publishes malware | `Flag`, federation policies, optional scanning | Depends on each store's moderation |
| Store sells without authorization | Receipt and listing require a valid `sell` grant | None if the client verifies |
| Abusive delegation of permissions | Non-delegable by default; can only narrow | None if the client verifies the chain |
| Fake reviews | Optional `receipt` field in the review | Accounts with real but coordinated purchases |
| Purchase tracking | One derived key per purchase | None significant without the seed |

**Privacy.** Each receipt uses a different `buyer` key derived from the player's seed, so purchases cannot be linked to one another from the outside. The client manages the seed and its backup.

**Execution.** The protocol does not sandbox game execution. A client SHOULD offer a sandbox (for example Flatpak or bubblewrap on Linux), but that is outside this specification.

## User freedom and privacy

The protocol and its reference implementations are free software, do not track the player and do not take away control over what they installed. Every rule in this section is mandatory for an implementation to call itself compatible.

**No surveillance**

- There MUST NOT be telemetry, analytics or tracking identifiers by default. Any reporting (errors, statistics) is optional, off at first and describes what it sends.
- Browsing, searching and downloading free titles MUST NOT require an account.
- An instance's website MUST NOT load trackers or third-party resources (analytics, fonts or scripts from external CDNs).
- Receipts are stored on the player's device and tied to a key, not to a name, email or phone number.
- The client MUST allow using any index, changing it, and connecting through a proxy or Tor.
- BitTorrent exposes the player's IP to other peers. It MUST therefore be optional, and the client MUST explain this before enabling it.

**No dependency or remote control**

- The protocol MUST NOT include any way to remotely uninstall, disable or block an installed game. Revoking a receipt only prevents new downloads.
- Updates MUST NOT be mandatory. The player MAY stay on any version and go back to an earlier one they kept.
- The client MUST work offline for everything already installed.
- The mobile client MUST NOT depend on Google Play Services, Firebase or other proprietary services.
- The player MAY export their receipts, keys, reviews and game list in an open format, and take them to another instance.

**Licenses of the network's software**

- Reference server: AGPLv3, so whoever modifies it and offers it as a service must publish their changes.
- Client and verification libraries: GPLv3 or later.
- The specification: a free license that allows independent implementations.

**Transparency about the software being sold**

The network can distribute proprietary games. The protocol cannot change that, but it MUST make clear what each title is so the player can choose:

- The `license` field of `Game` is mandatory and uses SPDX identifiers, or `proprietary`.
- The studio declares `antiFeatures`, following F-Droid's idea: `tracking`, `ads`, `nonfree-network`, `nonfree-dependency`, `requires-account`, `drm`.
- The client MUST offer a "free software only" filter and a "no anti-features" filter.
- Declarations are verified both by stores and by external auditors. Both publish the result as a seal (an `Attestation` with claim `antifeatures-audit`), and the client shows who verified it. A store MAY flag or remove a title whose declaration does not match.

## Anonymous purchases and anti-censorship

The protocol never requires a player to identify themselves to buy, download or keep a title, and no third party can take it away afterwards. Anonymous payment and download are optional for each stall, but strongly recommended. This section closes the gaps that turn other stores, such as Kindle, into instruments of surveillance and dependency.

**What the protocol already guarantees**

| Risk | Guarantee |
| --- | --- |
| Identifying oneself to buy | The receipt uses one derived key per purchase, with no name, email or account |
| Remote deletion or disabling | Forbidden (see User freedom and privacy) |
| Lending or reselling | No DRM; resale is decided by each stall |
| Usage surveillance | No telemetry by default |
| Losing purchases when the store closes | The receipt is verified without the store, and the studio or any mirror can accept it |

**Anonymous payment (optional, strongly recommended).** Payment happens outside the protocol, and it is where a player is usually identified. Each stall decides which payment methods it offers, according to its law and its values.

- Each stall is strongly encouraged to offer at least one payment method that does not identify the payer, such as [GNU Taler](https://taler.net/). GNU Taler keeps the payee identified, so the store still meets its tax obligations.
- The stall SHOULD keep the payment record separate from the receipt, and delete the link between them once the period required by its law ends.
- The stall MUST NOT ask for personal data not required by law or by the chosen payment method.
- Before payment, the client MUST show which methods identify the player and which do not.

**Anonymous download (optional, strongly recommended).** Clients are encouraged to allow downloading through Tor or a proxy, and stalls are encouraged not to block it. Since each receipt uses a different key, the download server can only link that download to that purchase.

**Blind receipts (optional, to be defined).** With blind signatures, the store signs the receipt without seeing the buyer's key, so not even the store can link the receipt to the payment. A refund then requires the player to reveal their receipt. This will be defined as an extension.

**Disguised censorship and its defenses**

| Vector | Example | Defense |
| --- | --- | --- |
| Payment processors | In 2025, Steam and itch.io removed games under pressure from Visa and Mastercard, and on itch.io even previous buyers could not download them | Multiple payment methods, direct sales by the studio, receipts that work without the store, mirrors |
| Blocklists that become a de facto standard | A recommended list that almost every stall adopts | The client MUST tell the player how many titles their stall hid and why, and MUST allow searching other indexes |
| Retroactive key revocation | Revoking with a past date to invalidate old versions | Never affects what is installed or the copies the player kept; the client MAY reinstall from its local copy |
| Seals used as a filter | Hiding everything without a certain seal | See the rules in Seals |
| Platform requirements | Google's developer verification | Outside the protocol; the client informs the player (Extensions) |

**The local library belongs to the player.** The client MUST NOT delete, hide or modify files or library entries because of any remote message: revocations, policies, listing withdrawals or seals. It may show warnings; the decision to delete belongs to the player alone. The client MUST be able to keep the installer and the signed manifest to reinstall offline.

## Open questions and next steps

**To decide in Core**

- [ ] Content-defined chunking instead of fixed 4 MiB chunks.
- [ ] Public transparency log for `observedAt`: our own, or a self-hosted Sigstore Rekor?
- [ ] Gifts and redeemable keys: a `Receipt` without `buyer` that is claimed later?
- [ ] Can a store's client app be published on Google Play? Check Play's current policies.
- [ ] Final namespace and domain for the specification.
- [ ] Blind receipts: choose a blind signature scheme and how to handle refunds.
- [ ] GNU Taler integration: as a payments extension or as a recommendation?
- [ ] Initial `claim` vocabulary for seals and the salted commitment format.
- [ ] Check the "Tianguis" trademark with IMPI (Mexico).

**Decided in v0.3**

- Regional prices: each stall decides. The studio can only set conditions in its `sell` grant (`minPrice`, `regions`).
- Resale: the studio can require a resale royalty with `resaleRoyalty`.
- `antiFeatures`: verified by stores and external auditors, through seals.

**Next steps**

1. Freeze JSON schemas for every Core object and publish signature test vectors.
2. Write the reference verification library: canonicalization, signatures, identity and revocation, manifests, receipts and grants.
3. Build a minimal CLI client that verifies and installs using the safe path rules.
4. Launch the first instance at `zimapanio.games`, with studio and store together.
5. Launch a second, independent instance and test grant → listing → purchase → download → migration between them.
