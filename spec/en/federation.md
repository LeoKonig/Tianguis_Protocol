# Tianguis Federation v0.3

> This is the English translation. The Spanish version in [../es/federation.md](../es/federation.md) is normative until the project decides otherwise.

## Scope

Tianguis Federation defines how instances exchange Tianguis Core objects: transport, activities, permissions between instances, isolation, migration and discovery. A client or a CLI tool can implement Core alone, without Federation.

Ground rule: **transport never grants authority.** The HTTP signature only identifies the server that sent a request. What an object says and who approved it is proven only by its content signature, as defined in Core. Forwarding an object does not authorize modifying it.

## Transport

Instances communicate using [ActivityPub](https://www.w3.org/TR/activitypub/). ActivityPub is transport only: Core objects travel as strict JSON inside the activity, in the `tianguis:object` field, without being reinterpreted as JSON-LD.

**HTTP signatures**

- Instances MUST accept HTTP Message Signatures ([RFC 9421](https://www.rfc-editor.org/rfc/rfc9421)) signed with the instance key.
- To interoperate with Mastodon and most of today's fediverse, instances SHOULD also accept and send the older format based on the "cavage" draft. An instance states which formats it supports in its public document.
- The HTTP signature MUST cover at least the method, path, host, date and body digest.

**What each signature proves**

| Signature | Proves | Does not prove |
| --- | --- | --- |
| Content signature (Core) | Who created the object and what they approved | When it really existed |
| HTTP signature | Which server sent the request | Who authored the object |
| TLS certificate | That the server controls its domain | Anything about the objects |

An instance that receives an object MUST verify its content signature even when the HTTP signature is valid.

## Activities and authorization to sell

A store can only sell a title if the studio gave it a `Grant` with the `sell` capability (Core). The client can download from any mirror because it only trusts two signatures: the studio's on the release and the store's on the receipt.

```mermaid
flowchart LR
    E["Studio<br/>signs games"] -- "signed sell Grant" --> T["Store<br/>issues receipts"]
    T -- "Follow" --> E
    E -- "signed Release + files" --> M["Mirror or torrent<br/>untrusted: just bytes"]
    T -- "signed Receipt" --> C["Player's client<br/>verifies signatures and installs"]
    C -- "downloads with receipt;<br/>verifies hashes" --> M
```

*The store sells, but only the studio signs what gets installed.*

| Activity | From → to | Effect |
| --- | --- | --- |
| `Follow` | Store or player → studio | Asks to receive its titles and news |
| `Accept` / `Reject` | Studio → follower | Accepts or rejects the follow. Accepting does not authorize selling |
| `Create` (Game, Release) | Studio → followers | Announces a title or a new version |
| `Update` (Game, Studio, Store) | Author → followers | Replaces by higher sequence number |
| `Create` (Listing) | Store → followers | Publishes an offer |
| `Delete` (Listing) | Store or studio | Withdraws an offer. The studio MAY request the withdrawal of any listing of its title |
| `Create` (Grant) / `Revocation` | Grantor | Grants or withdraws a permission |
| `Create` (Review) | Player's instance → studio and stores | Shares a review |
| `Flag` | Any instance | Reports malware or abuse to another instance |
| `Move` | Actor → followers | Announces a move (see Migration) |

In v0.1, the `Accept` of a `Follow` served as authorization to sell. Since v0.2 they are separate: following is a social relationship, and selling requires a `Grant`. A studio can thus accept a store as a follower without authorizing it to sell.

## Instance types

An instance, or stall, is a server. It can host several actors (players, studios, stores) and play one or more roles, which it declares in its public document (`roles`).

| Role | What it does | Similar to |
| --- | --- | --- |
| `accounts` | Hosts player accounts, profiles, lists and reviews | A Mastodon server |
| `studios` | Hosts studios: pages, devlogs, releases | A forge like Codeberg |
| `store` | Runs one or more stores: sales, receipts and payments | An online store |
| `index` | Searches and ranks titles across the network | A search engine |
| `mirror` | Copies and serves verifiable files | A Linux distribution mirror |

For example, `juegoslibres.mx` can be `accounts` only, while `zimapanio.games` is both `studios` and `store`.

An instance and the actors it hosts are distinct identities: `instance:zimapanio.games` is not the same as `studio:k7x2…` or `store:p4m1…`. A store can sell titles from many studios hosted on other instances.

## Federation policies

Each instance decides on its own what it accepts from others. It expresses this in a `FederationPolicy`: a set of rules, each with a subject, a capability and an action. It replaces the mute, block and defederate levels of v0.1.

```json
{
  "type": "FederationPolicy",
  "issuer": "instance:indiegames.org",
  "rules": [
    { "subject": "instance:example.org", "capability": "social:reviews", "action": "reject" },
    { "subject": "instance:example.org", "capability": "market:receipts", "action": "allow" },
    { "subject": "studio:z9q1…", "capability": "*", "action": "filter", "reason": "malware" }
  ]
}
```

**Subjects.** A rule targets a single kind of subject and does not extend to others:

| Subject | Example | What is rejected |
| --- | --- | --- |
| Instance | `instance:example.org` | A server |
| Store | `store:p4m1…` | A commercial identity |
| Studio | `studio:k7x2…` | A studio, wherever it is hosted |
| Player | `player:Jg8…` | An account |
| Title | `game:k7x2…:quiz-generals` | A game or app |

Blocking an instance does not automatically block the actors it hosts. Blocking a studio does not require blocking its server.

**Capabilities.** Initial vocabulary: `social:reviews`, `social:follows`, `market:listings`, `market:receipts`, `distribution:artifacts`, `discovery:index`, `*` (all).

**Actions**

| Action | Effect |
| --- | --- |
| `allow` | Accepts (default) |
| `filter` | Accepts, but does not show to its users |
| `reject` | Does not accept new objects or activities for that capability |
| `revoke-trust` | Stops using the subject as a trusted source, for example for verified reviews |
| `disconnect` | Cuts all communication with an instance |

The most specific rule wins: title over studio, studio or store over instance.

**Policies do not change the past.** A policy MUST NOT alter the cryptographic validity of objects already signed. An instance can reject new reviews from another without invalidating those it already verified, and stop accepting a store's listings without invalidating the receipts that store issued.

**No global blocking and no delays.** No instance, index or coordinator MAY impose a policy on another. Recommended lists are published as a `FederationPolicy`, and each instance decides whether to subscribe. A policy takes effect immediately, because malware and fraud cannot wait. Publishing it, and publishing the reason, is voluntary.

**Transparency toward the player.** When a stall hides or rejects content, the client MUST tell the player how many titles were left out and under which reason category, if the stall published one. The player MUST be able to look for those titles in other indexes. A stall's policies filter what that stall shows, not what the player can find.

## Migration and portability

Moving to another instance does not transfer authority: authority still comes from the actor's keys and grants. What moves is data and services, and each part has its own rule.

**Steps**

1. The actor publishes a `MigrationManifest` signed with its root key. It lists the new instance, the objects being moved and the hash of each.
2. The new instance downloads the objects (from the old instance or from replicas) and checks the hashes.
3. The actor updates its identity document: the new instance appears as a host and the old one is removed.
4. The actor sends `Move` to its followers. Each follower decides whether to follow it at the new location. A client MAY do so automatically if the player allowed it.

The old instance MUST NOT prevent the move, and MUST offer an export of the actor's data for at least 30 days after it is requested, even if it stops hosting the actor.

**What happens to each thing**

| Data | On moving |
| --- | --- |
| Receipts | Unchanged: they are tied to the buyer's key, not to the instance |
| Signed reviews and releases | Remain valid. Copied as replicas |
| Followers | Each follower confirms the new location via `Move` |
| Grants given and received | Remain valid because they name keys, not domains |
| Listings that mention the actor | The store updates the reference when it receives the `Move` |
| Old releases on mirrors | Remain verifiable with the studio's historical keys |

**Export format.** A `.tar` file with a JSON index and one file per signed object: identity, receipts, reviews, lists and preferences, subscriptions, followers and following, grants and community references. Objects are kept exactly as signed, so any instance can verify them without trusting the one that exported them.

## Discovery and indexes

The data (titles, releases, listings) is public and verifiable. How to rank it is up to each index, and the client chooses which indexes to use.

- Any instance MAY run an index. A client SHOULD allow configuring several and merging their results.
- An index MUST return the original signed objects, not rewritten copies. The client verifies them as if they came from the author.
- An index MUST declare in its public document which ranking criterion it uses.
- Every index SHOULD offer a downloadable dump of the objects it knows, so anyone can audit it or start a competing one.

**Search API (minimal)**

`GET /tianguis/v0/search?q=<text>&platform=<platform>&tag=<tag>&kind=<game|app>&device=<desktop|mobile|tablet|tv|web>&license=<free|any>&cursor=<cursor>`

Returns `Game` envelopes with their known listings. With `device`, the index MUST return only titles with at least one verified release for that device type. What the studio declares is not enough. With `license=free` it returns only titles under a free license.

**Out of scope for v0.3:** personalized recommendations, paid advertising and fully P2P search without indexes.

## Concentration: no instance too big to block

The protocol aims to keep an instance's size from becoming a technical barrier to isolating or leaving it. It does not limit users, studios or sales. Instead, it reduces the dependencies that make it costly to leave or reject its services.

There are four kinds of dependency, and the protocol does not address them all equally:

| Dependency | Example | What the protocol does | Status |
| --- | --- | --- | --- |
| Technical | Files exist on only one server | Mirrors and verifiable multi-source download | Solved |
| Identity | The account exists on only one instance | Key-based identity, replicas and migration | Solved |
| Social | The community is concentrated on one server | Exportable followers and reviews; granular blocking | Reduced |
| Economic | Most sales happen in one store | Multi-store sales, portable receipts, auditable settlement | Not solved |

**Mechanisms**

| Mechanism | Rule |
| --- | --- |
| Portable identity | Identity is kept when changing hosts (Core) |
| Verifiable replicas | Any server can host copies of signed objects without gaining authority over them (Core) |
| Independent receipts | A receipt is verified without asking the store, and downloads are authorized with the player's key, not their instance |
| Granular isolation | Policies act on instances, actors, titles or capabilities separately |
| Guaranteed migration | The old instance cannot block a move and must export the data |
| No default instance | The reference client MUST NOT preselect an accounts instance, a store or an index. At sign-up it suggests several open ones, in random order |
| Plural discovery | The client merges several indexes and MUST NOT rank results by the size of the source instance |
| Unweighted governance | If instances ever vote, each instance counts the same |
| Concentration transparency | Indexes MAY publish what share of accounts, studios, titles and sales each instance holds |
| Voluntary size commitment | An instance MAY declare an account limit and close registrations when it reaches it |

**Success criterion.** Decentralization works when an instance can be left, replaced or isolated without losing the identities, objects, rights and files that can be verified and obtained from other sources.

**Limit.** The protocol equalizes technical and governance power, not market power. A store with most of the buyers will still negotiate from a stronger position. The defense is making it easy and cheap to sell in several stores.

## Open questions for Federation

- [ ] How should a `tianguis:object` be registered in ActivityPub so that Mastodon shows it legibly without breaking the signature?
- [ ] Full capability vocabulary for `FederationPolicy`, and how to extend it without name collisions.
- [ ] Is a 30-day export enough, or should it be indefinite for receipts and reviews?
- [ ] If instances ever have governance: who admits an instance as a voter without creating a central authority?
