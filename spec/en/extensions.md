# Tianguis Extensions v0.3

> This is the English translation. The Spanish version in [../es/extensions.md](../es/extensions.md) is normative until the project decides otherwise.

## What an extension is

An extension adds fields, platforms or capabilities without changing Tianguis Core or Tianguis Federation. An implementation can be Core-compatible without implementing any extension. A store specialized in Android only needs the mobile extension.

- Each extension has an identifier and a version, for example `tianguis-ext-mobile/0.3`.
- Its fields go inside an object named after it (`"android": {…}`), and are part of the signed content.
- A client that does not know an extension MUST ignore its fields, without discarding the object. The signature is still verified over the whole object.
- Instances declare which extensions they support in their public document (`extensions`).

## Mobile: platforms and form factor

The `tianguis-ext-mobile` extension lets the network distribute phone apps and games with the same signature and hash model as on desktop.

| Platform | Package | Distribution outside the official store |
| --- | --- | --- |
| `android-arm64` | APK or split APK (`.apks`) | Yes, subject to Google's developer verification |
| `android-armv7` | APK | Same as arm64 |
| `android-x86_64` | APK | Same as arm64; useful on Chromebooks and emulators |
| `ios-arm64`, `ipados-arm64` | Apple-notarized IPA | Only where Apple allows it, such as the EU, with its authorization |
| `web-pwa` | Installable web app | Yes, on any phone |

**Form factor.** Each `Game` declares `formFactors`: `desktop`, `mobile`, `tablet`, `tv` or `web`. A title only counts as `mobile` if it has at least one verified `android-*`, `ios-*` or `web-pwa` release. Indexes apply this criterion in the `device` filter (Federation).

**Mobile client.** The Android client is a store app, like F-Droid or Aptoide. It installs through the system package installer, verifies signatures and hashes, and shows the catalogs of many stores at once. It MAY set `device=mobile` by default. In-game purchases are processed by the store that sold the game, not by Google Play.

## Android

**Manifest extension**

```json
"android": {
  "packageName": "games.zimapanio.quizgenerals",
  "versionCode": 120,
  "minSdk": 26,
  "targetSdk": 35,
  "abis": ["arm64-v8a"],
  "signingCertSha256": "…",
  "googleVerification": "registered"
}
```

- `signingCertSha256` MUST also appear in the `Studio` document. The client rejects an APK whose certificate does not match. Since Android only updates an app with the same certificate, this prevents another store from slipping in a version from a different signer.
- `packageName` belongs to the studio. If two studios declare the same one, the client MUST show the conflict and not install without confirmation.
- The network's own distribution uses ready-to-install APKs. AAB is only used on channels that require it, such as Google Play.

**Google developer verification.** Google requires developers to register their identity and their apps for them to be installed on certified Android devices, including outside Play. It starts on September 30, 2026 in Brazil, Indonesia, Singapore and Thailand, and expands worldwide in 2027. Unregistered apps can only be installed through an advanced flow or ADB ([Google's guide](https://developer.android.com/developer-verification/guides)).

- The studio SHOULD register its apps in the Android Developer Console and declare it in `googleVerification`: `registered`, `limited` (limited distribution for students and hobbyists) or `unregistered`.
- The client MUST warn before installing an `unregistered` app.
- The store's own client app also needs to be registered.

## External channels

A studio or store MAY publish the same app on other channels: Google Play, F-Droid, Uptodown, Aptoide, its own website or any other. The protocol neither requires nor prefers any of them. A `Release` or a `Listing` MAY declare them in `channels`:

```json
"channels": [
  { "name": "google-play", "url": "https://play.google.com/store/apps/details?id=games.zimapanio.quizgenerals", "signingCertSha256": "…" },
  { "name": "f-droid", "url": "https://f-droid.org/packages/games.zimapanio.quizgenerals/", "signingCertSha256": "…" },
  { "name": "uptodown", "url": "https://…" }
]
```

The certificate may change depending on the channel, and that affects updates:

- Google Play usually re-signs apps with its own key (Play App Signing).
- F-Droid builds from source and usually signs with its own key. It only keeps the studio's signature if the build is reproducible.
- Channels that publish the original APK keep the studio's signature.

Android will not update an installed app with an APK signed by a different certificate. The studio MUST therefore declare each certificate in its `Studio` document, stating which channel it belongs to. The client MUST warn that switching channels requires uninstalling and reinstalling. The receipt remains valid on any channel that accepts it.

## iOS and web

Apple only allows alternative marketplaces where the law requires it, as in the EU. There it requires Apple's authorization, an app built with MarketplaceKit, notarization of every app and an intellectual property review before distribution ([Apple's requirements](https://developer.apple.com/support/alternative-app-marketplace-in-the-eu)). That clashes with each instance's sovereignty, so v0.3 only reserves the `ios-*` and `ipados-*` identifiers.

For iPhone and any other device, the recommended route is `web-pwa`: an installable web app published with the same manifest. Its files are verified by hash like any other release, and the web client MUST check the manifest signature before installing it.

## Patronage and distribution

The `tianguis-ext-patronage` extension enables two things inspired by Richard Stallman's proposals for funding creators without restricting users: a button to donate directly to the studio, and funds that a stall distributes non-linearly, for example by the cube root of popularity. No stall is required to use it.

**Direct donation**

- The `Studio` document MAY declare its donation methods in `donate`, including at least one that keeps the payer anonymous where possible (such as GNU Taler).
- The client MAY show a donate button on each title. The player decides how much, to whom and how often.
- The money goes straight to the studio's methods. A stall MAY only receive donations on behalf of a studio if the studio gave it a `collect-donations` grant.
- If a title has several authors, the studio declares in `credits` how each donation is split.

**Funds with non-linear distribution**

A stall MAY distribute a resource among participating studios: donations to a common fund, its own budget, featured slots or visibility in its index. It declares this in a signed `DistributionPolicy`:

```json
{
  "tianguis": "0.3",
  "type": "DistributionPolicy",
  "id": "policy:juegoslibres.mx:2027-q1",
  "issuer": "store:p4m1…",
  "resource": "donation-pool",
  "metric": "receipts",
  "function": "cbrt",
  "floor": "0.00 MXN",
  "cap": null,
  "period": { "start": "2027-01-01T00:00:00Z", "end": "2027-03-31T23:59:59Z" },
  "terms": { "url": "https://juegoslibres.mx/reparto", "sha256": "…" }
}
```

Each studio *i*'s share is computed with the chosen function *f* over its metric *m*:

```latex
\text{share}_i = \frac{f(m_i)}{\sum_j f(m_j)}
```

| `function` | Effect | If A is 1000 times as popular as B |
| --- | --- | --- |
| `linear` | Proportional to success | A gets 1000 times as much |
| `sqrt` | Square root | A gets about 32 times as much |
| `cbrt` | Cube root, Stallman's proposal | A gets 10 times as much |
| `log` | Logarithm | A gets far less extra, depending on the base |
| `equal` | Equal shares | A and B get the same |

`floor` guarantees a minimum per studio and `cap` limits the maximum. A stall MAY define its own functions under its namespace, as long as it publishes the formula.

**Allowed metrics.** Only figures aggregated per title and per period, from data the stall already has or that players give voluntarily:

- `receipts`: how many receipts the stall issued.
- `votes`: voluntary player votes, anonymous and counted in total, at most one per receipt or per account.
- `downloads-aggregate`: total downloads served, with no per-player record.
- `survey`: a voluntary survey of a sample of players.

A metric MUST NOT rely on telemetry, playtime or any per-player activity record.

**Rules**

- **Clear rules.** The policy is published before the period starts and linked from the stall's rules and terms of use. Changes only apply to the next period.
- **Consent.** Only studios that gave a `join-pool` grant for that policy take part. They can leave at the end of any period.
- **Nobody sells or collects with someone else's work.** Selling requires `sell`, receiving donations on someone's behalf requires `collect-donations`, and joining a distribution requires `join-pool`. The client MUST NOT show a donate button that does not lead to the studio or to a stall with that permission.
- **Auditable.** When the period closes, the stall publishes a signed `DistributionReport` with each studio's metric and amount. Anyone can recompute the distribution with the formula. The report contains no player data.
- **Players as beneficiaries.** A stall MAY include players (modders, testers, translators) only if they agree, and under the identity they choose.

**Visibility.** An index MAY rank results with these same functions, for example giving visibility by the cube root of receipts. It declares this as its ranking criterion (Federation).

## Planned extensions

| Extension | What it would cover | Status |
| --- | --- | --- |
| `tianguis-ext-mobile` | Android, iOS, web-pwa and external channels | Draft in this file |
| `tianguis-ext-provenance` | Signed development history, in-toto attestations, relations between titles (fork, port, mod), AI-use declarations | To be written |
| `tianguis-ext-achievements` | Achievements and statistics signed by the studio | To be written |
| `tianguis-ext-saves` | Save-game sync, encrypted by the player | To be written |
| `tianguis-ext-payments` | Auditable sales reports and settlement between store and studio | To be written |
| `tianguis-ext-community` | Federated devlogs, forums, playtesting and voting | To be written |
| `tianguis-ext-patronage` | Direct donation to the studio and non-linear distribution of funds or visibility | Draft in this file |

**Open question:** is it worth running an iOS marketplace in the EU, or is `web-pwa` enough?
