# Random Signature contract

> **Summary:** Generate, validate, parse and convert UUIDv4/v7; generate, assess and format cryptographically secure random strings, secrets, identifiers and exportable key material locally. Optional browser-only generation workspace and embedded field. No credential activation, key custody, entity allocation, signing or application cryptographic protection.

## Status

| Item | Value |
|---|---|
| Lifecycle | Target contract; incomplete independent development candidate |
| Artefact | `random-signature` — stateless framework-independent technical library, optional presentation |
| Package | `@nuxt-layers/random-signature` — intended distribution |
| Contract | `RandomSignature`, `1.0.0-target`; facet contract IDs `UUIDGenerator` and `SecretString`, major 1; catalogue schema 1, separate source revisions 1 |
| Implementation / release / verification | Development candidate source covers UUID, random generation, key providers, exports and optional presentation. X-Wing remains conditional as specified. Owner run of 80e1c32 compiled and passed all source regression tests and packed Node checks. Audit and packed browser verification failed; corrective source and genuine standalone lockfile prepared. Corrected distribution and independent verification remain outstanding; not an accepted operational dependency. |
| Discovery interfaces | `generate-uuid`, `validate-uuid`, `generation-catalogue`, `generation-assessment`, `generate-secret-material`, `format-generated-material`, `secret-string-errors`, `secret-string-presentation`, `help-resources`, `internationalisation-resources` |

Words follow RFC 2119. The name is not an assertion of a digital signature or signing service.

## 1. Install

After an accepted package revision exists, install `@nuxt-layers/random-signature` from `github:nuxt-layers/random-signature#<accepted-commit>` and a compatible canonical type peer `@nuxt-layers/error-normalisation`. For isolated contract development, pin the actual candidate commit (Error Normalisation candidate: `github:nuxt-layers/error-normalisation#f8a06972dde08fecb022f404a80160419fc66d02`). Do not treat a moving branch or target as operationally accepted.

| Owns | Does not own |
|---|---|
| UUID encodings, generation, structural validation, parsing and conversion | Entity identity allocation, uniqueness constraints, trusted time, authorisation |
| Local generation recipes, unbiased selection, assessment, format/export and safe presentation | Credential policy, enrolment, verification, storage, issuance, expiry, revocation, sessions, key custody, rotation, deployment secrets |
| Exportable key material for deliberate transfer | Encryption, signing, hashing, application protection, non-exportable key custody |

### 1.1 Public entry points

| Export | Holds | Needs |
|---|---|---|
| `.` | `createRandomSignature`, `createSecretString`, generation types, `LIMITS`, `CHARACTER_SETS`, `errorCatalogue`; all UUID exports listed in §5.2 | No framework |
| `./uuid` | Identical `generateUuid`, `validateUuid`, `parseUuid`, `formatUuid`, `uuidToBytes`, `uuidErrorCatalogue` and UUID types | Native primitives only; no profile, dictionary, key provider or UI load |
| `./presentation` | `GeneratorWorkspace`, `GeneratorField` Vue components and their types | Vue, UI, Theme Manager |
| `./nuxt` | Optional Nuxt module registering the presentation | Nuxt, UI, Theme Manager |
| `./i18n/en-GB.json` | Message catalogue | — |
| `./help/index.json` | Help topic index for the native help under the package's `help/` directory | — |
| `./capability` | `capability.json` | — |

No other path is public. Modules are native ECMAScript with TypeScript declarations; there is no CommonJS build, install script or consumer compilation of the core. `.` must not import Vue, Nuxt, Nitro or theme code.

### 1.2 Direct generation and UUID examples (Node or secure browser)

```ts
import { createRandomSignature } from '@nuxt-layers/random-signature'
import { generateUuid } from '@nuxt-layers/random-signature/uuid'
const generator = createRandomSignature()
const password = generator.generate({ profile: 'password' })
const id = generateUuid(7)
if (password.ok) { /* deliberate local use of password.values */ }
if (id.ok) { /* record owner allocates id.value.text atomically */ }
```

The UI mode adds compatible host-composed UI, Theme Manager, Vue and Nuxt peers, the optional module and settings in §3. A host may instead mount the exported components or draw a compliant headless screen (§9–10). No extra service or install is needed for UUID profiles.

## 2. Operational requirements

- Node.js 26 or later supported LTS with ECMAScript 2022; vendor-supported stable Chromium, Firefox and Safari with ECMAScript 2022, genuine Uint8Array and secure-context Web Crypto for random draws. Interpretation needs neither entropy nor time. Key algorithms depend on packaged local providers; catalogue availability reports actual runtime support. Record supported exact versions and runtime/profile matrix.
- No provisioned infrastructure, database, cache, network connection, queue, configuration service, readiness endpoint, startup, shutdown, migration or maintenance task. Native secure entropy for generation, ordinary representable wall clock for UUIDv7 and time-bearing profiles. A failing primitive only affects relevant operations; a restored primitive permits a fresh call.
- Local private crypto providers must not load in the isolated UUID entry point. Typed consumers require the canonical Catalogue type; direct UUID and generation core use no normalisation service. No framework imports in headless core.
- Bounds: §3 and §5; no durable state. UUID constant work, at most one clock observation and one bounded random draw. UUID target: median throughput ≥10,000 operations/s, p95 ≤1 ms in five warmed-up runs of 10,000 per operation on each supported runtime (4 logical CPU cores, 8 GiB RAM); same per-worker p95 in four independent workers, each 10,000 calls. These are acceptance targets, not real-time guarantees.
- On documented representative Node.js and browser hardware, at the 95th percentile: 100 values of 32-byte tokens or 24-character passwords in 100 ms; one six-word passphrase in 20 ms; one Ed25519, P-256, ML-KEM-768 or ML-DSA-65 pair in 2 s; RSA-4096, OpenPGP, SLH-DSA or hybrid in 30 s. Security is never reduced for speed. These are acceptance targets, not guarantees.

## 3. Settings

There are no environment variables, configuration files or global settings. Behaviour is fixed by the versioned profiles and the arguments of each call.

The Nuxt module retains the `secretString` configuration namespace and route example for compatibility:

```ts
export default defineNuxtConfig({
  modules: ['@nuxt-layers/random-signature/nuxt'],
  secretString: { page: '/tools/secret-string' },
})
```

| Value | Default | Does |
|---|---|---|
| `secretString: false` or `{ presentation: false }` | — | Registers no component, page, route or style |
| `secretString.presentation` | `true` | Registers `GeneratorWorkspace` and `GeneratorField` |
| `secretString.page` | `false` | A path at which to register a page holding the workspace; no page unless set. No navigation entry is ever added |

The components’ default generator uses the package’s own UUID facet; no external UUID package or binding is required. The registered page supplies the theme binding of the composed Theme Manager and the application locale, and clears on route departure. It knows nothing of accounts: a host whose signed-in context can change must mount the component itself and supply `contextKey`.

`LIMITS` publishes the bounds:

| Member | Value | Bounds |
|---|---|---|
| `batch` | 100 | Values per request |
| `expensiveBatch` | 4 | Key pairs per request |
| `resultBytes` | 1048576 | Aggregate output of one call, counting text as UTF-8 |
| `parameterBytes` | 4096 | All caller text in one request, as UTF-8 |
| `rejectionAttempts` | 1024 | Attempts per random selection or constrained candidate |
| `concurrentExpensive` | 4 | Simultaneous expensive operations per JavaScript realm |
| `deadlineMs` | 30000 | Longest expensive operation |
| `bundleEntries` | 32 | Entries in an environment bundle |
| `favourites` | 32 | Favourite profile identifiers |
| `acknowledgementMs` | 30000 | Longest wait for a field receiver |
| `inactivityMs` | 300000 | Screen inactivity before clearing |

Additional working memory of an expensive operation is at most 64 MiB.

The UUID default version is 7, with explicit version 4 available. Omitted or explicit undefined expected version gives no interpretation constraint; no global or tenant override. Consumer constraints may tighten profile floors and limits, not loosen them.

## 4. Host passes

No host port or initialisation for either core facet. `createRandomSignature(): SecretString` and `createSecretString(): SecretString` are equivalent stateless factories; neither accepts a UUID provider, seed or settings. Direct UUID exports need no factory. The old target options binding is superseded because UUID generation is now owned internally. All native randomness comes from reviewed OS-backed primitives.

For the optional presentation, the host supplies the exact `PresentationInputs` (§9), including compatible theme/UI/resource composition, locale, context key and optional explicit preference/selection receivers. No other host context or secret is required. Binding failures refuse the affected presentation, not core calls. A host may not supply a weak substitute for native randomness.

## 5. Client and server functions

### 5.1 Generation, assessment, discovery and formatting

The same functions run in a browser and in a trusted server process. There are no HTTP endpoints, events, subscriptions, scheduled handlers or stored data. **Do not wrap generation in a network endpoint that returns secrets to a browser**: it breaks the local-only guarantee. Browser use must generate in the browser.

#### Types

```ts
import type { Catalogue } from '@nuxt-layers/error-normalisation'

export interface SecretString {
  listProfiles(query?: { readonly category?: Category }): Result<readonly Profile[]>
  describeProfile(id: string, revision?: number): Result<Profile>
  assessProfile(request: GenerateRequest): Result<Assessment>
  generate(request: GenerateRequest): GenerationResult
  generateAsync(request: GenerateRequest): Promise<GenerationResult>
  formatOutput(request: ExportRequest): Promise<ExportResult>
  getErrorCatalogue(): Catalogue
}

export declare const errorCatalogue: Catalogue
export declare const LIMITS: Readonly<Record<
  'batch' | 'expensiveBatch' | 'resultBytes' | 'parameterBytes' | 'rejectionAttempts'
  | 'concurrentExpensive' | 'deadlineMs' | 'bundleEntries' | 'favourites'
  | 'acknowledgementMs' | 'inactivityMs', number>>
export type CharacterClass = 'upper' | 'lower' | 'digit' | 'symbol'
export declare const CHARACTER_SETS: Readonly<Record<CharacterClass, string>>

export type Result<T> =
  | { readonly ok: true; readonly value: T }
  | { readonly ok: false; readonly error: Failure }
export type GenerationResult =
  | { readonly ok: true; readonly values: readonly GeneratedValue[] }
  | { readonly ok: false; readonly error: Failure }
export type ExportResult = Result<ExportFile>

export type Category = 'password' | 'developer' | 'key'
export type Purpose =
  'user-password' | 'machine-secret' | 'recovery' | 'alias' | 'identifier'
  | 'setup' | 'bundle' | 'key-material' | 'auxiliary'
export type Sensitivity = 'secret' | 'public' | 'non-secret' | 'test'
export type OutputKind = 'text' | 'bytes' | 'pair' | 'bundle' | 'setup'
export type OutputFormat =
  'text' | 'bytes' | 'hex' | 'hex-grouped' | 'base32' | 'base64' | 'base64url'
  | 'guid-braced' | 'pem' | 'der' | 'jwk' | 'raw' | 'raw-base64url' | 'openssh'
  | 'wireguard-base64' | 'openpgp-armoured' | 'openpgp-binary'
  | 'csv-safe' | 'dotenv' | 'qr-svg'
export type RecommendationStatus = 'recommended' | 'constrained-compatibility' | 'test-only'
export type AvailabilityReason =
  'insecure-context' | 'entropy-unavailable' | 'clock-unavailable'
  | 'algorithm-not-supported' | 'specification-not-approved'

export interface Parameter {
  readonly name: string
  readonly type: 'integer' | 'boolean' | 'string' | 'choice' | 'list'
  readonly required: boolean
  readonly default?: number | boolean | string
  readonly minimum?: number       // value for integers, length for strings and lists
  readonly maximum?: number
  readonly choices?: readonly (string | number)[]
  readonly sensitive: boolean
}

export interface Profile {
  readonly id: ProfileId
  readonly revision: 1
  readonly category: Category
  readonly purpose: Purpose
  readonly sensitivity: Sensitivity
  readonly outputKind: OutputKind
  readonly parameters: readonly Parameter[]
  readonly presets: readonly number[]          // byte lengths, else empty
  readonly formats: readonly OutputFormat[]    // default first
  readonly status: RecommendationStatus
  readonly compatibility: string               // target and version, '' if none
  readonly aliases: readonly string[]          // public search terms
  readonly titleKey: string
  readonly descriptionKey: string
  readonly expensive: boolean
  readonly availability:
    | { readonly available: true }
    | { readonly available: false; readonly reason: AvailabilityReason }
}

export interface Constraints {
  readonly disallowedProfileIds?: readonly ProfileId[]
  readonly minimumMachineEntropyBits?: number  // integer 0–4096
  readonly maximumCount?: number               // integer 1–100
  readonly maximumOutputBytes?: number         // integer 1–1048576
}

export interface GenerateRequest {
  readonly profile: ProfileId
  readonly revision?: 1                        // default 1
  readonly options?: ProfileOptions            // only the members listed for the profile
  readonly format?: OutputFormat               // default: the profile's first format
  readonly count?: number                      // default 1; backup-code 10
  readonly constraints?: Constraints
  readonly signal?: AbortSignal                // generateAsync only
  readonly timeoutMs?: number                  // generateAsync only; 1–30000, default 30000
}

export type ProfileOptions = Readonly<{
  length?: number; classes?: readonly CharacterClass[]; alphabet?: string
  exclude?: string; require?: readonly string[]
  words?: number; pairs?: number; separator?: '' | '-' | ' ' | '.' | '_'
  digits?: number | boolean; letters?: number; prefix?: string; label?: string
  purposeLabel?: 'auth' | 'bearer' | 'csrf' | 'verification'
  symbols?: number; excludeWeak?: boolean; bytes?: number
  entries?: readonly BundleEntry[]
  algorithm?: 'SHA1' | 'SHA256' | 'SHA512' | 'ed25519' | 'rsa'
  issuer?: string; account?: string; period?: number
  modulusLength?: 2048 | 3072 | 4096; purpose?: 'signing' | 'encryption'
  parameterSet?: string; comment?: string; userId?: string; passphrase?: string
}>

export interface BundleEntry {
  readonly name: string                        // [A-Z_][A-Z0-9_]{0,63}, unique
  readonly profile: ProfileId
  readonly revision?: 1
  readonly options?: ProfileOptions
  readonly format?: OutputFormat
}

export interface Assessment {
  readonly profile: ProfileId
  readonly revision: 1
  readonly purpose: Purpose
  readonly disposition: 'exact' | 'lower-bound' | 'not-applicable'
  readonly entropyBits?: number                // only when exact or lower-bound
  readonly randomBits?: number                 // identifiers
  readonly length?: { readonly value: number
                      readonly unit: 'characters' | 'bytes' | 'words' | 'pairs' | 'digits' }
  readonly algorithm?: string                  // key profiles
  readonly parameterSet?: string
  readonly recommendation:
    'recommended' | 'purpose-dependent' | 'constrained' | 'test-only' | 'not-applicable'
  readonly warnings: readonly WarningCode[]
  readonly entries?: readonly { readonly name: string; readonly assessment: Assessment }[]
}

export type WarningCode =
  'constrained-entropy' | 'purpose-dependent-entropy' | 'short-compatibility-length'
  | 'compatibility-algorithm' | 'test-only' | 'not-secret'
  | 'reduced-search-space' | 'no-uniqueness' | 'no-provider-acceptance'
  | 'no-expiry-or-single-use' | 'time-embedded' | 'owner-nonce-uniqueness'
  | 'unencrypted-private-key' | 'unregistered-setup' | 'not-a-password-hash'
  | 'bundle-alphabet-restricted'

interface ValueBase {
  readonly profile: ProfileId
  readonly revision: 1
  readonly classification: Sensitivity
  readonly format: OutputFormat
  readonly labelKey: string
  readonly assessment: Assessment
}
export interface KeyComponent {
  readonly role: 'public' | 'private'
  readonly classification: 'public' | 'secret'
  readonly encrypted: boolean
  readonly keyRole: 'primary' | 'private-expanded' | 'transferable'
  readonly value: string | Uint8Array | Readonly<Record<string, unknown>>  // object only for jwk
}
export type GeneratedValue = ValueBase & (
  | { readonly kind: 'text'; readonly value: string }
  | { readonly kind: 'bytes'; readonly value: Uint8Array }
  | { readonly kind: 'pair'; readonly algorithm: string; readonly parameterSet: string
      readonly use: 'signing' | 'encryption' | 'key-agreement' | 'encapsulation' | 'general'
      readonly publicKey: KeyComponent; readonly privateKey: KeyComponent }
  | { readonly kind: 'bundle'; readonly entries: readonly {
      readonly name: string; readonly profile: ProfileId; readonly value: string }[] }
  | { readonly kind: 'setup'; readonly secret: string; readonly uri: string
      readonly qrPayload: string }                   // equal to uri
)

export interface ExportRequest {
  readonly values: readonly GeneratedValue[]     // 1–100
  readonly format: OutputFormat
  readonly component?: 'public' | 'private' | 'secret' | 'uri'
  readonly filenameStem?: string                 // [A-Za-z0-9._-]{1,64}, not starting with '.'
  readonly acknowledgement?: {
    readonly confirmed: true
    readonly format: OutputFormat
    readonly count: number
    readonly component?: 'public' | 'private' | 'secret' | 'uri'
  }
  readonly signal?: AbortSignal
  readonly timeoutMs?: number
}
export interface ExportFile {
  readonly data: string | Uint8Array
  readonly mediaType: string
  readonly filename: string
  readonly classification: Sensitivity           // most sensitive part included
}

export type ErrorCode = `secret-string.${
  'invalid-input' | 'unknown-profile' | 'incompatible-format' | 'policy-refused'
  | 'insecure-context' | 'entropy-unavailable' | 'provider-unavailable'
  | 'provider-failed' | 'capacity' | 'limit' | 'cancelled' | 'deadline'
  | 'export-not-confirmed' | 'internal'}`
export interface Failure {
  readonly source: 'secret-string'
  readonly revision: '1'
  readonly inputCode: ErrorCode
  readonly messageKey: ErrorCode
  readonly outcome: 'rejected' | 'failed' | 'cancelled' | 'timed_out' | 'not_committed'
  readonly field?: string                        // a request or option member name
  readonly limit?: number                        // the bound that was exceeded
}
```

`ProfileId` is the union of the identifiers in the profile catalogue in §5.1.

#### Guarantees common to every operation

- **No exceptions.** Every foreseeable failure is returned. An unexpected fault returns `secret-string.internal`.
- **Trusted shapes only.** Only listed own data members are read. An unknown member, accessor, inherited value, wrong type, non-integer size, contradictory choice, detached or shared-memory byte array is `secret-string.invalid-input`. Nothing is coerced, trimmed, normalised or clamped.
- **Validated before randomness.** The whole request is checked before any entropy is drawn.
- **Atomic.** A failure returns no value, no partial batch and no partial pair; intermediate material is released. Nothing is retried or substituted.
- **Independent.** Every value uses fresh draws. Repeating a call gives new material; calls are not idempotent. Results are new, immutable objects; byte arrays are caller-owned copies.
- **Silent.** No network, storage, clipboard, file, log, event or telemetry. Nothing is retained after the call. Erasure of memory is not claimed.
- **Unbiased.** Selection is uniform over the eligible set, by rejection sampling where needed. Exhausting `rejectionAttempts` returns `secret-string.entropy-unavailable`.

Validation order, so that the first failure is deterministic:

| Step | Check | Code |
|---|---|---|
| 1 | Request shape and `parameterBytes` | `invalid-input`, `limit` |
| 2 | Profile and revision | `unknown-profile` |
| 3 | `disallowedProfileIds` | `policy-refused` |
| 4 | Options and controls | `invalid-input` |
| 5 | Format | `incompatible-format` |
| 6 | Count and output size | `limit`; caller bounds `policy-refused` |
| 7 | `minimumMachineEntropyBits` | `policy-refused` |
| 8 | Availability | `insecure-context`, `provider-unavailable`, `entropy-unavailable` |
| 9 | Capacity, then cancellation and deadline | `capacity`, `cancelled`, `deadline` |

(Codes above omit the `secret-string.` prefix.)

#### Catalogue: `listProfiles`, `describeProfile`

Synchronous, deterministic, generates nothing. `listProfiles` returns every profile in the profile catalogue in §5.1 order, including unavailable, compatibility and test-only ones. Availability describes this runtime and composition, never caller policy. An unknown identifier or revision is `secret-string.unknown-profile`.

Every profile's `aliases` hold its identifier and its algorithm or format names, and at least:

| Search term | Profiles |
|---|---|
| `Diceware` | `passphrase`, `diceware`, `master-password`, `memorable` |
| `API token` | `api-key`, `random-token` |
| `SSH` | `ssh-key` |
| `AES-256` | `aes-256`, `laravel-app-key` |
| `UUID v7` | `uuid-v7` |
| `TOTP` | `totp-secret`, `totp-setup` |
| `dotenv` | `environment-bundle` |

#### `assessProfile`

Synchronous. Runs checks 1–7 and returns the assessment of the request's generation distribution without generating. It refuses no request only because a provider is unavailable. It never analyses a supplied password or secret.

Recommendation, first matching rule:

1. Status `test-only` → `test-only`.
2. Sensitivity `non-secret` or `public` → `not-applicable`.
3. Status `constrained-compatibility`, or a key parameter below the platform floor → `constrained`.
4. Category `key` → `recommended`.
5. `entropyBits` below 64 → `constrained`; below 128 → `purpose-dependent`; otherwise `recommended`.

A bundle's own assessment is `not-applicable`; each entry has its own. `uuid-*` and `ulid` report `not-applicable` with `randomBits`.

Warnings, each present exactly when its condition holds, in this order:

| Code | Condition |
|---|---|
| `test-only` | Status `test-only` |
| `not-secret` | Sensitivity `non-secret` |
| `constrained-entropy` | `entropyBits` below 64 |
| `purpose-dependent-entropy` | `entropyBits` from 64 to below 128 |
| `short-compatibility-length` | A password profile with length below 15, or any PIN |
| `compatibility-algorithm` | A category `key` profile of status `constrained-compatibility`, or a post-quantum parameter set below the floor |
| `reduced-search-space` | `exclude`, `require` or `excludeWeak` removes permitted outputs |
| `bundle-alphabet-restricted` | A bundle entry whose alphabet had `'` removed |
| `no-provider-acceptance` | `wifi`, `gaming`, `temporary-password`, framework and test recipes, and API-like profiles |
| `no-expiry-or-single-use` | `temporary-password`, `backup-code`, `recovery-key`, `jwt-*` and API-like profiles |
| `no-uniqueness` | Purpose `identifier` or `alias` |
| `time-embedded` | `uuid-v7`, `ulid` |
| `owner-nonce-uniqueness` | `aes-gcm-nonce`, `aes-cbc-iv` |
| `not-a-password-hash` | `salt` |
| `unencrypted-private-key` | A pair without a `passphrase` |
| `unregistered-setup` | `totp-secret`, `totp-setup` |

"API-like" means `api-key`, `webhook-secret`, `random-token` and the `oauth-*` profiles.

Category `key` profiles report `not-applicable` disposition with `algorithm` and `parameterSet`. Entropy is `log2` of the number of permitted outputs, so restrictions reduce it. Prefixes, fixed separators, capitalisation and structure add nothing. No crack time, breach or runtime-quality claim is made. The platform floor for post-quantum parameter sets is NIST security category 3 (`ML-KEM-768`, `ML-DSA-65`, `SLH-DSA` 192-bit).

`minimumMachineEntropyBits` applies to profiles with purpose `machine-secret`, including bundle entries. To restrict other profiles, disallow them.

#### `generate` and `generateAsync`

`generate` is synchronous and serves profiles with `expensive: false`. Given an expensive profile, `signal` or `timeoutMs`, it returns `secret-string.invalid-input`. `generateAsync` serves every profile. The expensive profiles are every key pair profile: `rsa`, `ed25519`, `p256`, `vapid`, `x25519`, `ml-kem`, `ml-dsa`, `slh-dsa`, `hybrid-kem`, `ssh-key`, `wireguard-key` and `openpgp-key`.

- A fifth simultaneous expensive operation is refused with `capacity`, never queued.
- An aborted signal gives `cancelled` (outcome `cancelled`); elapsed time gives `deadline` (outcome `timed_out`). No result is ever published late.
- Provider work that cannot be stopped still counts against capacity until it stops.
- There are no retries, jobs or recovery: after a restart there is nothing to resume.

#### Profiles

All have revision `1`. Defaults apply when an option is omitted; supplying an option not listed for a profile is invalid. Unless a row says otherwise, the status is `recommended` and the only format is `text`.

| Attribute | Rule |
|---|---|
| Purpose | `user-password`: password, passphrase and PIN profiles. `recovery`: `backup-code`, `recovery-key`. `alias`: `username`. `identifier`: `uuid-*`, `ulid`, `nanoid`. `setup`: `totp-setup`. `bundle`: `environment-bundle`, `wordpress-salts`. `auxiliary`: `salt`, `aes-gcm-nonce`, `aes-cbc-iv`. `key-material`: other category `key` profiles. `machine-secret`: other category `developer` profiles |
| Sensitivity | `test`: the test recipes. `non-secret`: `uuid-*`, `ulid`, `nanoid`, `username`, `salt`, `aes-gcm-nonce`, `aes-cbc-iv`. Otherwise `secret`. A pair's public component is `public` |
| Status | `constrained-compatibility` and `test-only` only where stated |

**Character sets.** `upper` `A–Z`; `lower` `a–z`; `digit` `0–9`; `symbol` the 32 printable ASCII punctuation characters. The default alphabet is all four: 94 characters, no space.

**Alphabet options** (`classes`, `alphabet`, `exclude`, `require`): `classes` is a non-empty set of character classes (default all four). `alphabet` replaces `classes`: 2–94 distinct printable non-space ASCII characters. Supplying both is invalid. `exclude` characters must be members and are removed. `require` holds up to 8 non-empty, disjoint subsets of the effective alphabet, each of which must occur; `length` must be at least their number. The result is uniform over all strings satisfying every rule. At least 2 characters must remain.

#### Passwords, passphrases and recovery (category `password`)

| Profile | Options: range (default) | Purpose; output; status |
|---|---|---|
| `password` | `length` 8–256 (24); alphabet options | `user-password`; recommended |
| `password-8`, `password-12` | alphabet options; length fixed | `user-password`; constrained-compatibility |
| `password-15`, `-16`, `-20`, `-24`, `-32` | alphabet options; length fixed | `user-password`; recommended |
| `letters-only` | `length` 8–256 (24); `exclude`, `require` | Alphabet `upper`+`lower`; recommended |
| `alphanumeric` | as above | Alphabet `upper`+`lower`+`digit`; recommended |
| `unambiguous` | as above | Default alphabet without `0 O 1 l I`; recommended |
| `numeric` | as above | Alphabet `digit`; recommended |
| `wifi` | `length` 8–63 (24); alphabet options | WPA2-Personal passphrase form; WPA3 depends on equipment |
| `gaming`, `temporary-password` | `length` 8–256 (24); alphabet options | No provider acceptance, expiry or single use is claimed |
| `passphrase`, `diceware` | `words` 4–16 (6); `separator` `- space . _` (`-`) | EFF long list, 7,776 unique words, chosen with replacement |
| `master-password` | `words` 6–16 (8); `separator` as above | As `passphrase` |
| `pronounceable` | `pairs` 8–32 (12); `separator` `'' - space . _` (`''`) | Consonant then vowel per pair: 21 consonants, `a e i o u`; separator between pairs |
| `memorable` | `words` 4–16 (6); `separator` `- space . _` (`-`); `digits` boolean (`false`) | Diceware words, optionally one separator and two random digits |
| `pin` | `length` 4–8 (6); `excludeWeak` (`true` only when length is 4) | Digits, leading zero kept; constrained-compatibility |
| `pin-4`, `pin-6` | `excludeWeak` (`true` for `pin-4`, `false` for `pin-6`) | As `pin` |
| `backup-code` | `symbols` 8–32 (12); `count` 1–100 (10) | `recovery`; Crockford Base32 `0123456789ABCDEFGHJKMNPQRSTVWXYZ`, hyphenated in groups of 4 (last may be shorter); no duplicate in one result |
| `recovery-key` | `bytes` 16–64 (32) | `recovery`; `base64url`, or `hex-grouped` (uppercase, hyphen every 4) |
| `username` | `letters` 4–32 (12); `digits` 0–8 (4); `prefix` 1–32 of `A–Z a–z 0–9 _ -`, starting with a letter | `alias`, non-secret; lowercase letters then digits; no availability claim |

`excludeWeak` removes all-identical digits, contiguous ascending or descending runs without wrap, and repetitions of a block of one or two digits whose size divides the length.

Words are joined exactly; some list words contain hyphens. The list identity and revision are part of the profile revision.

#### Developer strings, identifiers and recipes (category `developer`)

| Profile | Options: range (default) | Output and formats (default first) |
|---|---|---|
| `random-string` | `length` 1–1024 (32); alphabet options | `text` |
| `random-hex` | `bytes` 1–1024 (32); presets 4, 8, 16, 32, 64 | `hex` (lowercase), `bytes` |
| `random-base64` | `bytes` 1–1024 (32); presets 16, 32, 48, 64 | `base64` (padded), `bytes` |
| `random-base64url` | as above | `base64url` (unpadded), `bytes` |
| `random-bytes` | `bytes` 1–1024 (32) | `bytes`, `hex`, `base64`, `base64url` |
| `secret-key` | `bytes` 16–1024 (32) | `base64url`, `hex`, `base64`, `bytes` |
| `api-key`, `webhook-secret`, `oauth-client-secret`, `oauth-access-token`, `oauth-refresh-token` | `bytes` 16–128 (32); `prefix` 0–32 of `A–Z a–z 0–9 _ -` | `base64url`, `hex`; prefix + encoding |
| `random-token` | as above, plus `purposeLabel` | as above; the label changes only description |
| `api-key-test`, `webhook-secret-test`, `ai-key-test` | `bytes` 16–128 (32); `label` 0–32, same characters | `test_`, then `label` and `_` when given, then `base64url` or `hex`; status test-only |
| `jwt-hs256`, `jwt-hs384`, `jwt-hs512` | none; 32, 48, 64 bytes | `base64url`, `hex`, `bytes`. Decode before use as an HMAC key; no token is signed |
| `auth-secret` | none | `base64` of 32 bytes (Auth.js / NextAuth secret) |
| `django-secret` | none | `text`: 64 characters of `A–Z a–z 0–9 ! @ # $ % ^ & * ( - _ = + )` (Django `SECRET_KEY`) |
| `flask-secret` | none | `hex` of 32 bytes (Flask `SECRET_KEY`) |
| `laravel-app-key` | none | `text`: `base64:` + padded Base64 of 32 bytes (Laravel AES-256 `APP_KEY`) |
| `wordpress-salts` | none | `bundle`, format `text`: `AUTH_KEY`, `SECURE_AUTH_KEY`, `LOGGED_IN_KEY`, `NONCE_KEY`, `AUTH_SALT`, `SECURE_AUTH_SALT`, `LOGGED_IN_SALT`, `NONCE_SALT`, each 64 alphanumerics |
| `environment-bundle` | `entries` 1–32 (required) | `bundle`, format `text` |
| `uuid-v4`, `uuid-v7` | none | `text` (lowercase hyphenated), `guid-braced`; non-secret; from the same package’s UUID facet |
| `ulid` | none | `text`: 26 uppercase Crockford characters, 48-bit Unix milliseconds and 80 random bits; no monotonic or trusted-time claim; non-secret |
| `nanoid` | `length` 8–128 (21); `alphabet` (default `A–Z a–z 0–9 _ -`) | `text`; non-secret |
| `totp-secret` | `algorithm` `SHA1` (default), `SHA256`, `SHA512` | `base32` uppercase unpadded of 20, 32 or 64 bytes |
| `totp-setup` | `algorithm`; `issuer`, `account` (required, 1–128 characters, no control characters or `:`); `digits` 6 or 8 (6); `period` 15–120 (30) | `setup`, format `base32` |

Test recipes are never presented as provider-issued credentials. Framework profiles never read or write configuration. A release states the target versions it has verified in `Profile.compatibility`.

UUID `randomBits` are 122 (v4) and 74 (v7).

**Environment bundles.** Entries may use only profiles that return one `text` value: not `backup-code`, `wordpress-salts`, `environment-bundle`, `totp-setup`, key pairs, or format `bytes`. Entries draw from their alphabets without `'`, so that every value can be written safely; such entries carry `bundle-alphabet-restricted` and report the reduced entropy. `count` other than 1 is invalid. An invalid entry fails the request with `field` `entries`. The bundle is all or nothing.

**TOTP setup URI.** `otpauth://totp/{issuer}:{account}?secret={secret}&issuer={issuer}&algorithm={algorithm}&digits={digits}&period={period}`, with `issuer` and `account` percent-encoded except RFC 3986 unreserved characters. The secret is unregistered: nothing enrols it or computes codes. The whole URI and QR image are secret.

#### Key material (category `key`)

| Profile | Options: range (default) | Material and formats (default first) | Status |
|---|---|---|---|
| `aes-128`, `aes-192` | none | 16, 24 bytes: `hex`, `base64`, `base64url`, `bytes` | constrained-compatibility |
| `aes-256` | none | 32 bytes, as above | recommended |
| `aes-gcm-nonce` | none | 12 bytes, non-secret; uniqueness per key is the owner's | recommended |
| `aes-cbc-iv` | none | 16 bytes, non-secret; CBC is not authenticated | constrained-compatibility |
| `hmac-sha256`, `-sha384`, `-sha512` | none | 32, 48, 64 bytes | recommended |
| `psk` | `bytes` 16–64 (32) | Secret bytes | recommended |
| `salt` | `bytes` 16–64 (16) | Non-secret; not a password hash | recommended |
| `rsa` | `modulusLength` 2048, 3072, 4096 (3072); `purpose` (required); exponent 65537 | Pair: `pem`, `der`, `jwk` | constrained-compatibility |
| `ed25519` | none | Signing pair (RFC 8032): `pem`, `der`, `jwk`, `raw` | constrained-compatibility |
| `p256` | none | Signing pair: `pem`, `der`, `jwk`, `raw` (65-byte uncompressed public, 32-byte private) | constrained-compatibility |
| `x25519` | none | Key agreement pair (RFC 7748): `pem`, `der`, `jwk`, `raw` | constrained-compatibility |
| `vapid` | none | P-256 signing pair (RFC 8292): `raw-base64url`, `pem`, `der`, `jwk`, `raw` | constrained-compatibility |
| `ml-kem` | `parameterSet` `ML-KEM-512`, `-768`, `-1024` (`ML-KEM-768`) | FIPS 203 pair: `pem`, `der`, `raw` | recommended |
| `ml-dsa` | `parameterSet` `ML-DSA-44`, `-65`, `-87` (`ML-DSA-65`) | FIPS 204 pair: `pem`, `der`, `raw` | recommended |
| `slh-dsa` | `parameterSet` `SLH-DSA-{SHA2,SHAKE}-{128,192,256}{s,f}` (`SLH-DSA-SHA2-192s`) | FIPS 205 pair: `pem`, `der`, `raw` | recommended |
| `hybrid-kem` | none | X-Wing (ML-KEM-768 with X25519) pair: `raw` | recommended |
| `ssh-key` | `algorithm` `ed25519` (default) or `rsa`; `modulusLength` 3072, 4096 (3072, RSA only); `comment` 0–128, no control characters | `openssh` public line and private key file | constrained-compatibility |
| `wireguard-key` | none | Clamped X25519 private key and matching public key: `wireguard-base64` (padded) | constrained-compatibility |
| `wireguard-psk` | none | 32 bytes: `wireguard-base64` | recommended |
| `openpgp-key` | `userId` (required, 1–256, no control characters); `passphrase` 8–1024 | RFC 9580 Ed25519 and X25519 transferable bundle: `openpgp-armoured`, `openpgp-binary` | constrained-compatibility |

Rules for pairs:

- Public and private parts are matched, produced together and labelled by role. A private part is never presented as public.
- `pem` and `der` are SPKI (public) and PKCS#8 (private), used for post-quantum algorithms only with their published identifiers. Text uses `\n` line endings.
- `raw` private parts of post-quantum algorithms are the FIPS expanded encodings, with `keyRole: 'private-expanded'`; a seed is never labelled as an expanded key.
- `hybrid-kem` is available only when a pinned, approved interoperable X-Wing specification and a complete provider exist; until then its reason is `specification-not-approved`. Nothing else is ever offered under that name.
- A format or parameter set the runtime's provider cannot produce is refused (`provider-unavailable` or `incompatible-format`), never approximated or downgraded.
- With `passphrase`, the OpenPGP private part is protected by the provider and `encrypted` is `true`. Otherwise private parts are unencrypted and carry `unencrypted-private-key`.

#### `formatOutput`

Formats existing values without regenerating, activating or checking them. Values must be structurally valid results for their profile and revision.

| `format` | Accepts | Output; media type; extension |
|---|---|---|
| `text` | `text`, `bundle` (values only), `setup` component | Exact values joined with `\n`, no trailing newline; `text/plain;charset=utf-8`; `.txt` |
| `csv-safe` | `text` | UTF-8, header `index,profile,value`, CRLF, all value fields quoted; a value starting `=`, `+`, `-`, `@`, tab or CR is prefixed `'`. **Altered for spreadsheets; use `text` for originals.** `text/csv;charset=utf-8`; `.csv` |
| `dotenv` | one `bundle` | One `NAME=value` per line, `\n` terminated; unquoted when the value matches `[A-Za-z0-9_./+=:@-]*`, else single-quoted; a value with `'`, newline or NUL is `invalid-input`; `text/plain;charset=utf-8`; `.env` |
| `hex`, `base64`, `base64url`, `bytes` | Byte material from a profile listing that format | Re-encodes the same bytes; `text/plain;charset=utf-8` or `application/octet-stream`; `.txt`, `.bin` |
| `hex-grouped`, `guid-braced` | `recovery-key`; UUID | As above; `.txt` |
| `pem`, `der`, `jwk`, `raw`, `raw-base64url` | One key pair and a `component` | `application/x-pem-file` `.pem`; `application/octet-stream` `.der`, `.bin`; `application/jwk+json` `.json`; `text/plain` `.txt` |
| `openssh`, `wireguard-base64`, `openpgp-armoured`, `openpgp-binary` | One matching key value and a `component` | `text/plain` `.pub` or `.txt`; `application/pgp-keys` `.asc` or `.pgp` |
| `qr-svg` | One `setup` | SVG image of `uri`, error correction level M; `image/svg+xml`; `.svg` |

A conversion not in the table, or not in the profile's formats, is `incompatible-format`. `filename` is the stem (default `secret-string-<profile>`) and extension; it never contains generated values.

**Acknowledgement** is required when the output includes a private key component, a `bundle`, or more than one secret value. Its `confirmed`, `format`, `count` (number of values) and `component` must equal the request's; otherwise the result is `export-not-confirmed`. It authorises that call only.

The root additionally exports:

```ts
export declare function createRandomSignature(): SecretString
export declare function createSecretString(): SecretString
```

These factories never throw, perform no I/O and hold no mutable settings. The retained `SecretString` type describes the generation facet, not an external provider. The profile operations require no artefact-owned permission (§8); failure codes and catalogue are in §7.1.

### 5.2 UUID generation, validation and conversion

All six UUID exports are synchronous and independently accessible from the root or `./uuid`. This facet has no own service, remote API, event, subscription, asynchronous or bulk operation.

```ts
import type { Catalogue } from '@nuxt-layers/error-normalisation'
export type UuidVersion = 4 | 7
export type UuidInput = string | Uint8Array
export type UuidValue = Readonly<{ text: string; bytes: Uint8Array; version: UuidVersion; variant: 2 }>
export type UuidErrorCode = `uuid-generator.${'invalid-input'|'malformed'|'unsupported-variant'|'unsupported-version'|'version-mismatch'|'clock-unavailable'|'entropy-unavailable'|'internal'}`
export type UuidFailure = { source: 'uuid-generator'; revision: string; inputCode: UuidErrorCode; outcome: 'rejected'|'failed' }
export type UuidResult<T> = { ok: true; value: T } | { ok: false; error: UuidFailure }
export declare function generateUuid(version?: UuidVersion): UuidResult<UuidValue>
export declare function validateUuid(input: UuidInput, expectedVersion?: UuidVersion): UuidResult<true>
export declare function parseUuid(input: UuidInput, expectedVersion?: UuidVersion): UuidResult<UuidValue>
export declare function formatUuid(input: UuidInput, expectedVersion?: UuidVersion): UuidResult<string>
export declare function uuidToBytes(input: UuidInput, expectedVersion?: UuidVersion): UuidResult<Uint8Array>
export declare const uuidErrorCatalogue: Catalogue
```

`UuidValue` contains exactly four fields; its text, bytes, version and variant agree at return. The fields are read-only in the type, but the caller owns the independent mutable 16-octet byte copy. Mutating it cannot change the text, library state or any other result. `UuidResult` has exactly the indicated success or failure fields, never partial data.

| Discovery interface / export | Return on success | Failure suffixes (full codes in §7.2) |
|---|---|---|
| generate-uuid / `generateUuid` | New UUID value | invalid-input, unsupported-version, clock-unavailable (v7 only), entropy-unavailable, internal |
| validate-uuid / `validateUuid` | Literal true | invalid-input, malformed, unsupported-variant, unsupported-version, version-mismatch, internal |
| validate-uuid / `parseUuid` | Decoded UUID value | Same as validateUuid |
| validate-uuid / `formatUuid` | Canonical string | Same as validateUuid |
| validate-uuid / `uuidToBytes` | Independent 16-octet Uint8Array | Same as validateUuid |
| Supporting metadata / `uuidErrorCatalogue` | Immutable schema-1 catalogue | None |

The four interpretation operations are facets of the existing validate-uuid discovery interface. Catalogue access is a static value, not another service.

#### UUID generation

RFC 9562 variant bits 10 (numeric variant 2), versions 4 and 7 only. v4 has 122 secure random bits. v7 has an unsigned big-endian 48-bit Unix millisecond timestamp (0 through 281474976710655 inclusive, epoch 1970-01-01T00:00:00Z excluding leap seconds) and 74 secure random bits. The version occupies the high nibble of octet 6; variant occupies the two high bits of octet 8 (zero-based). All other bits follow RFC 9562. No names, namespace, seed, tenant, machine address or personal identifiers contribute to generation.

Check optional version type first: non-number, non-finite or fractional is invalid-input; finite integer other than 4/7 is unsupported-version. For v7 read time once; absent, failing, non-integral, negative or out-of-range time is clock-unavailable. No clamping or invented time. Then draw fresh secure entropy at most once, bounded to the bits needed for one UUID; missing or failing entropy is entropy-unavailable. v4 never reads time. Use reviewed secure runtime primitives or permissively licensed reviewed implementations, not custom cryptography, weak fallback, or a configurable deterministic entropy source in production. Process creation, restart and cloning must not reuse generator state.

Equal or regressing timestamps are permitted. No monotonic sequence, clock tick wait, retry, automatic version fallback or shared generator state; each call draws fresh randomness. No uniqueness or actual creation-order guarantee. v7 canonical ASCII text order and unsigned lexicographic byte order group by encoded milliseconds, arbitrarily within one millisecond; independent clocks or regression can invert real order. Mixed versions have no chronological ordering. v7 time is not trusted UTC, provenance, expiry or causality; the consumer uses the Clock contract when needed. v4 embeds no time.

#### UUID interpretation

Accept primitive text of exactly 36 ASCII characters in hexadecimal 8-4-4-4-12 hyphenated form (any letter case), or a genuine readable Uint8Array view of exactly 16 octets including compatible Node Buffer, cross-realm and non-zero-offset views; read only the view, in network byte order. No whitespace, prefixes, braces, unhyphenated forms, non-hex characters, arrays, ArrayBuffer, DataView or other typed arrays. Reject shared-memory-backed, detached/unreadable, spoofed or proxied views. No coercion, object traversal, caller getters, iterators, conversion methods or proxy traps. Never mutate input or expose a shared byte alias. Return lowercase canonical text, preserving every bit. Validation does not certify randomness, provenance, uniqueness, allocation or existence; structurally valid supported UUIDs with all random bits zero are accepted.

First applicable error decides (the following order applies to every interpretation export):

1. Missing input, unsupported type or unsafe readability: invalid-input.
2. Supplied expected version of wrong type, non-finite or fractional: invalid-input.
3. Finite integer expected version other than 4/7: unsupported-version.
4. Wrong representation length or grammar: malformed (check length before processing contents).
5. Nil (all zero bits), Max (all one bits), or variant other than RFC bits 10: unsupported-variant.
6. Decoded version other than 4/7: unsupported-version.
7. Supported decoded version differs from supplied supported expected version: version-mismatch.

No options object or numeric string is accepted. On unexpected faults not mapped above, return internal; never propagate raw provider exceptions. All returned byte arrays are fresh independent copies even on repeated identical calls. Compare canonical text or all 16 octets for equality, not object identity, full/partial timestamp or truncated identifier.

#### Minimal independent UUID consumer

Illustrative target interfaces; the following code needs only the package root:

```ts
import { generateUuid, validateUuid, parseUuid, formatUuid,
  uuidToBytes, uuidErrorCatalogue } from '@nuxt-layers/random-signature/uuid'
const candidate = generateUuid() // version 7; generateUuid(4) avoids time disclosure
if (candidate.ok) {
  const text = candidate.value.text
  const valid = validateUuid(text, 7)
  const parsed = parseUuid(text)
  const canonical = formatUuid(text.toUpperCase())
  const bytes = uuidToBytes(text)
  // Owner must validate allocation and commit atomically; candidate is not reserved.
  // Each result must be checked before consuming its value.
}
```

If generation fails, refuse allocation. Example source-side error projection (consumer responsibility, not UUID Generator runtime):

```ts
import { normaliseError } from '@nuxt-layers/error-normalisation'
if (!candidate.ok) {
  const { source, revision, inputCode, outcome } = candidate.error
  // Check source and matching catalogue revision before mapping.
  if (source === uuidErrorCatalogue.source && revision === uuidErrorCatalogue.revision) {
    const safe = normaliseError(undefined, inputCode, uuidErrorCatalogue, { outcome })
    // Only safe.public may cross the trust boundary, subject to disclosure authority.
  }
}
```

The positional normalisation form is published and retained by Error Normalisation; on a source/revision mismatch use the generic fallback by calling it with an undefined input code and the canonical catalogue (never map or expose the original code). The request-record form is also implemented in the currently documented Error Normalisation candidate; operational use still requires independent acceptance. Consumer disclosure defaults to generic; separate diagnostic authorisation is necessary. Retry advice does not establish commitment or execution authority.

The generation profiles `uuid-v4` and `uuid-v7` call this very same synchronous operation with explicit 4 or 7. Verify successful result version, variant 2, canonical text and matching 16 bytes; return canonical text or the explicitly requested braced display. No host labels or contextual data pass to UUID generation. If secure entropy or valid v7 time is known unavailable, report `entropy-unavailable` or `clock-unavailable` in the catalogue respectively. A known missing v7 clock fails at availability check with `provider-unavailable`; a clock failure discovered by the actual UUID call maps to `provider-failed`. Entropy failure maps to `entropy-unavailable`. No external provider or silent fallback.

## 6. API endpoints and typed operations

**Not applicable —** no artefact-owned HTTP, RPC, CLI, events, subscriptions, scheduled handlers, diagnostics or health endpoints. All public typed operations are in §5. No host endpoint may return generated browser-user secrets; generation must remain within the requesting trust boundary.

## 7. Error codes

### 7.1 Generation facet

Catalogue: `schemaVersion` 1, `source` `secret-string`, `revision` `1`. Each definition's `inputCode`, `code` and `messageKey` are the same full code. No definition has `field`, `severity` or `correctionMessageKey`.

| Code (after `secret-string.`) | Category | Retry | Outcome |
|---|---|---|---|
| `invalid-input` | `invalid` | `no` | `rejected` |
| `unknown-profile` | `invalid` | `no` | `rejected` |
| `incompatible-format` | `invalid` | `no` | `rejected` |
| `policy-refused` | `forbidden` | `no` | `rejected` |
| `insecure-context` | `forbidden` | `no` | `rejected` |
| `entropy-unavailable` | `unavailable` | `conditional` | `failed` |
| `provider-unavailable` | `unavailable` | `conditional` | `failed` |
| `provider-failed` | `internal` | `conditional` | `failed` |
| `capacity` | `throttled` | `conditional` | `rejected` |
| `limit` | `invalid` | `no` | `rejected` |
| `cancelled` | `unavailable` | `conditional` | `cancelled` |
| `deadline` | `unavailable` | `conditional` | `timed_out` |
| `export-not-confirmed` | `forbidden` | `no` | `rejected` |
| `internal` | `internal` | `conditional` | `failed` |

`not_committed` is reserved. Retry advice never retries for you. A failure carries only its code, a member name and a numeric bound: never a provider message, stack, caller text or generated material. To present one to another audience, pass `inputCode` and `errorCatalogue` to Error Normalisation; no HTTP status is implied.

Internal UUID facet failures map as follows: `uuid-generator.entropy-unavailable` to `entropy-unavailable`; any other failure, an exception or a result of the wrong version or shape to `provider-failed`.

### 7.2 UUID facet

The immutable catalogue (including every definition and the definitions array) always exists on a supported runtime, with `schemaVersion: 1`, `source: 'uuid-generator'`, initially `revision: '1'` and exactly the eight definitions below. Each defines `inputCode`, `code`, `messageKey` (all identical to the full code), `category`, `retry`, `severity`. No field or correctionMessageKey; no message parameters. The outcome is supplied by the occurrence in UuidFailure, not stored in the definition. Every failure carries the catalogue source and revision and the applicable code and outcome.

| Full code | Meaning | Category | Outcome | Retry | Severity |
|---|---|---|---|---|---|
| uuid-generator.invalid-input | Wrong argument type or unsafe input | invalid | rejected | no | warning |
| uuid-generator.malformed | Invalid length or grammar | invalid | rejected | no | warning |
| uuid-generator.unsupported-variant | Other variant or Nil/Max | invalid | rejected | no | warning |
| uuid-generator.unsupported-version | Requested or decoded unsupported version | invalid | rejected | no | warning |
| uuid-generator.version-mismatch | Supported expected version differs | invalid | rejected | no | warning |
| uuid-generator.clock-unavailable | Clock absent, failing or unrepresentable | unavailable | failed | conditional | error |
| uuid-generator.entropy-unavailable | Secure randomness absent or failing | unavailable | failed | conditional | error |
| uuid-generator.internal | Unexpected fault | internal | failed | conditional | error |

Conditional advice means a fresh call only after valid time, restored secure randomness or correction of the unexpected fault, respectively, and only if safe within the consumer's own policy. No UUID or partial value on failure; a result does not attest to a business transaction. No raw input, identifier, provider text, stacks or causes in errors or projection parameters. No implicit normalisation or logging. Invalid or unknown mapping uses the Error Normalisation generic fallback.

## 8. Permissions

None. The library has no identity, tenant, group, role or permission model and behaves identically for every caller and scope. The consumer decides who may open a screen, call generation and use a result, and owns all downstream authorisation, custody, uniqueness, expiry, rotation, revocation, retention and audit. It may record that a generation category was requested and its status; it must not record values, options, labels or raw failures.

No identity, authentication, authorisation, entitlement, policy, tenant, organisation, group, accounts or grants are owned or requested. All calls are scope-neutral local technical operations. No scope switching, inheritance or shared mutable caller state. A generated UUID grants neither access nor existence or ownership evidence, and must not serve as a credential, bearer secret or authentication challenge.

The caller establishes the installation and resource scope via the applicable IAM contracts; the record owner authorises every protected operation independently, including direct and HTTP calls. A client-generated identifier requires server-side validation, authorisation and allocation. Ownership, memberships, hierarchy or equality of identifiers do not imply cross-scope authority. Refuse absent or unauthorised context.

The caller owns the returned identifiers and associated records, privacy, lawful processing, retention and disclosure. UUIDv7 discloses approximate generation time; select v4 where inappropriate. Either can be personal data when linked to records. No retained inputs/outputs, transmission, per-call telemetry, persistence or logging. Consumer may report only minimised operation, version, safe classification and authorised correlation through Logging/Observability; no raw UUID, entropy, input or provider exception. The owner remains responsible for any mandatory Audit evidence before completing protected actions. Caller diagnostic delivery failure cannot change the library result.

## 9. Screens

Optional, browser-only presentation for one person generating values for themselves. It never reaches another person's data, and there is nothing to administer.

| Component | Does |
|---|---|
| `GeneratorWorkspace` | Quick generation, searchable catalogue of every permitted profile, optional favourites, specialist settings and results |
| `GeneratorField` | A compact generator beside a host field, with explicit **Use value** |

```ts
export interface PresentationInputs {
  readonly theme: { readonly contract: 'SemanticPresentationTheme'; readonly version: 1 } | null
  readonly locale: string                                   // BCP 47
  readonly contextKey: string                               // opaque; a change clears everything
  readonly generator?: SecretString                         // default: createRandomSignature()
  readonly fixedProfile?: { readonly id: ProfileId; readonly revision?: 1 } | null
  readonly constraints?: Constraints & {
    readonly allowedProfileIds?: readonly ProfileId[]
    readonly hideDisallowed?: boolean } | null
  readonly views?: readonly ('quick' | 'all' | 'favourites')[]  // default: all three
  readonly preferences?: PresentationPreferences
  readonly onPreferencesChange?: (next: PresentationPreferences) => void
  readonly allowCopy?: boolean                              // default true
  readonly allowDownload?: boolean                          // default true
  readonly translate?: (key: string, params?: Readonly<Record<string, string | number>>) => string | undefined
  // GeneratorField only
  readonly enableSelection?: boolean                        // default false
  readonly selectionTimeoutMs?: number                      // 1–30000, default 30000
  readonly onSelect?: (selection: PresentationSelection, signal: AbortSignal)
    => SelectionOutcome | Promise<SelectionOutcome>
}
export interface PresentationPreferences {
  readonly favouriteProfileIds: readonly ProfileId[]        // ordered, unique, at most 32
  readonly preferredStartProfileId?: ProfileId
  readonly showAdvancedInitially?: boolean                  // default false
}
export interface PresentationSelection {
  readonly value: string | Uint8Array
  readonly profile: ProfileId
  readonly revision: 1
  readonly format: OutputFormat
  readonly role: 'value' | 'public' | 'private' | 'secret' | 'uri' | 'entry'
  readonly name?: string                                    // bundle entry
}
export interface SelectionOutcome { readonly status: 'accepted' | 'rejected' }
```

The components take these as properties, emit no event carrying a value, and offer one optional `help` slot for the host's contextual help. An `allowedProfileIds` list is applied to core calls as disallowed identifiers. A disallowed `fixedProfile`, or `theme: null` or another version, shows an unavailable state and generates nothing. Duplicate, unknown and disallowed preference identifiers are ignored. Preferences live in memory only; persisting them is the host's choice through `onPreferencesChange`.

#### Behaviour

- Nothing is generated until the person asks. The default profile is `password`; if it is unavailable or disallowed, the reason is shown and no weaker profile is chosen.
- Settings and the assessment come from `describeProfile` and `assessProfile`; generation only from `generate` or `generateAsync`.

| State | Required behaviour |
|---|---|
| Unavailable | Explain the safe remedy; no unstyled screen or network fallback |
| Ready | Instructions, no sample values |
| Invalid | Keep the draft, focus the first invalid field, show its message |
| Generating | Block duplicates, discard the earlier result; expensive work shows indeterminate progress and **Cancel** |
| Completed | One atomic result, **masked**, never auto-focused or announced |
| Cancelled or failed | No result; safe message; retry only by a new explicit action |
| Revealed | Only the chosen item; hidden again on focus or visibility loss; masked content is absent from the page and accessibility tree |
| Cleared | On reset, discard, new generation, any generation setting change, `contextKey` change, route departure, unmount or 5 minutes' inactivity: drafts, results, confirmations, QR images and pending work are dropped |

- **Delivery** (Copy, Download, Use value) is explicit, calls `formatOutput` first when acknowledgement is required, and reports only what happened. Copy does not require reveal. A clipboard failure offers manual selection after explicit reveal.
- **Confirmation** precedes private key, bundle and bulk secret delivery: it names action, role, format, count and destination, never the value; focus starts on **Cancel**; Escape cancels; it applies once.
- **Selection** exists only with `enableSelection` and `onSelect`. `accepted` clears the local result; `rejected`, a throw or timeout keeps it for an explicit retry. It never submits a form. Acceptance is a hand-off, not proof that anything was saved.

#### Layout, accessibility and wording

- Wide containers (about 1200 CSS px) show catalogue, settings and result side by side; medium ones pair settings and result where both stay usable; narrow ones use one column. The same actions exist at every width, from 320 to 1920 CSS px and at 200% text size.
- WCAG 2.2 AA in light and dark mode, forced colours, reduced motion, keyboard, touch, screen reader and right-to-left. Machine values stay left-to-right. Colour never carries meaning alone.
- Styling uses only Theme Manager's semantic vocabulary and UI's public components, with native elements where UI offers none (for example password, number and checkbox inputs, disclosure and dialogue).
- Views and filters are buttons. No value, input, label or search term appears in the URL, history or document title.

Message keys, with `en-GB` supplied and overridable through `translate`:

`secret-string.profile.<id>.{name,description,warning}`, `.category.<id>`, `.field.<field>.{label,help,invalid}`, `.action.<action>`, `.state.<state>`, `.warning.<code>`, `.view.<id>.{title,description}`, `.filter.<id>`, `.preference.<id>`, `.availability.<reason>`, `.unit.<unit>`, `.assessment.<disposition>`, `.format.<format>`, `.role.<role>`, `.confirmation.<action>.{title,description,confirm,cancel}`, `.delivery.<outcome>`, `.accessibility.<control>` (each prefixed `secret-string`), and the error codes themselves. Parameters are only finite counts, lengths, limits and public identifiers or codes, never caller text or generated material.

Help topic identifiers, each prefixed `secret-string.`: `overview`, `quick-start`, `catalogue`, `preferences`, `configuration`, `passwords`, `developer`, `keys`, `private-keys`, `identifiers`, `totp-setup`, `bulk`, `bundle`, `field`, `entropy`, `exports`, `delivery`, `compatibility`, `privacy`, `availability`, `errors`. The `overview` topic resolves to the user guide; `developer` resolves to end-user guidance for machine secrets and developer-oriented generation recipes, not developer integration documentation. Resolve topic destinations through the published index; paths may change while topic identities remain stable. Developer integration guidance resides in `docs/developer-guide.md` and is not a native help resource. Essential warnings appear inline without any Help provider.

Mount using the public entry point in a compatible host; the registered Nuxt page uses these same components. For example:

```vue
<script setup lang="ts">
import { GeneratorWorkspace } from '@nuxt-layers/random-signature/presentation'
import type { PresentationInputs } from '@nuxt-layers/random-signature/presentation'
defineProps<{ inputs: PresentationInputs }>()
</script>
<template><GeneratorWorkspace v-bind="inputs" /></template>
```

The host supplies a compatible effective theme and locale, contextKey and resources; no unsupported Theme Manager host binding is invented (see §13).

## 10. Headless surface

A screen the host draws itself must:

- generate only in the person's browser, in a secure context, calling this package; no generation request to a server;
- keep values out of server rendering and hydration data, URLs, requests, storage, caches, service workers, analytics, session replay, logs, titles and live announcements;
- mask secrets by default, remove them on the clearing triggers of §9, and never share them between tabs, accounts or instances;
- turn off autofill, autocomplete, spellcheck and autocorrect on sensitive fields, and render all text safely;
- obtain the acknowledgement before delivering private keys, bundles or bulk secrets, and never claim saving, activation or acceptance;
- serve the page with a Content Security Policy that excludes untrusted scripts, forbid framing, caching and referrer disclosure, and meet WCAG 2.2 AA.

No protection is claimed against a compromised device, browser, extension, clipboard or host script.

Consumers own accessible presentation, localisation and help, using the approved public error projection and stable message keys, with a generic localised fallback. Canonical ASCII UUID representation is locale-independent; the library produces no translatable display text. Authorise display or disclosure of identifiers separately from validation.

## 11. Behaviour

Generation operations follow the full request validation, assessment, atomicity, cancellation, capacity, deadline, formatting and safe-failure rules in §5 and §7. Screen transitions and delivery are in §9. No result confers credential activation, uniqueness, durable commitment or authority.

The record owner chooses the version before allocation and commits the candidate using an atomic uniqueness constraint in its defined scope. On collision reject allocation, never overwrite or merge; a new candidate is allowed only within the owner's bounded retry budget. A repeated accepted business command reuses its authoritative assigned ID; resolve uncertain commitment through owner idempotency and reconciliation, not regeneration. A new generation call is independent and not idempotent. Imports, migrations and restores preserve valid assigned identifiers, with owner-managed collisions and referential integrity. No library sequence or state to restore. Exchange canonical text or network-order bytes with the source's authorised resource type and scope; validate and resolve against the correct record owner, not a global registry.

Each call is synchronous, constant work and temporary memory, limited to 36 text characters or 16 octets after length checks, at most one bounded secure random draw and (v7 only) one wall-clock observation. No queues, shared locks, accumulating state, waiting, background completion, timeout, cancellation or partial result. No library-owned transactions, reservations, durable state, migrations, cache, lifecycle or shutdown. Resource exhaustion must not cause insecure fallback. Missing time affects only v7; missing entropy affects only generation. Interpretation and catalogue access remain available. A restored primitive serves a subsequent independent call without restart. No provider substitution.

## 12. Security and privacy

The core never transmits, persists or logs caller text, generated bytes, keys or identifiers; results are caller-owned independent copies. No seed or weak fallback. Native secure source, input checking before generation, fixed UUID bounds and independent calls apply in both runtimes. The consumer independently owns authorisation, disclosure, lawful processing, retention, collision policy, custody and audit; no UUID is a credential. UUIDv7 discloses approximate time; never treat it as trusted chronology. Private keys, bundles and bulk output require deliberate acknowledgement under §5 and §9; local masking is not encryption. Do not claim secure memory erasure or protection against a compromised device. Preserve all browser trust-boundary controls in §10; do not expose raw failure text or generated values. If authority or required evidence is unavailable, the consumer refuses the protected downstream operation.

## 13. Contracts consumed and provided

| Dependency | Consumed | Required | When absent or incompatible |
|---|---|---|---|
| `@nuxt-layers/error-normalisation` | `Catalogue` type (core); `normaliseError` (presentation) | Type peer for every mode; runtime only for presentation | Incompatible types prevent typed build; headless JS does not load the projection library; screens do not enable without compatible projection |
| Theme Manager | `SemanticPresentationTheme` version 1 | Optional, for screens | Screens do not enable; core unaffected |
| UI | `UiWorkspace`, `UiSurface`, `UiButton`, `UiInput`, `UiSelectMenu`, `UiNavigation`, `UiAlert`, `UiBadge`, `UiEmptyState` | Optional, for standard screens | Standard screens do not enable; core and host-drawn screens unaffected |
| `nuxt`, `vue` | Peers | Optional, for `./nuxt` and `./presentation` | Core unaffected |
| `@nuxt/kit`, `@nuxt/schema` | Nuxt module registration and public `NuxtModule` type | Optional, compatible Nuxt 4 peers for `./nuxt`; use the host's matching Nuxt release | Core and standalone Vue presentation unaffected |

Cryptographic providers are private runtime dependencies of the package. No database, cache, queue, network service, clock service or configuration service is used.

| Provider | Consumer | Interface and exchange | Failure |
|---|---|---|---|
| Error Normalisation | Random Signature | `Catalogue` shape; `normaliseError` public view for screens. Random Signature owns codes and disclosure | Screens do not enable |
| Theme Manager, through the host | Screens | `SemanticPresentationTheme` 1; Theme Manager owns every token | Screens do not enable |
| UI, through the host | Screens | Documented components, properties, events and slots | Standard screens do not enable |
| Random Signature | Any host or artefact | This contract | As above |

The UUID facet is internal to the same artefact; it is not a dependency. All external relationships are one-way.

### 13.1 Open reconciliations

Provider gaps must be settled before integrated acceptance. They do not block independent target-contract development or test doubles.

| Provider | Gap |
|---|---|
| UI | Published target `UI` 1 exposes `component-library`; only a subset is implemented, not independently accepted. |
| Theme Manager | Its contract reports that no supported host composition exists yet |
| Error Normalisation | Request-record and positional forms are implemented in the pinned candidate; final operational use awaits independent acceptance of the provider. |

UUIDGenerator 1 and SecretString 1 are retained facet contract IDs of RandomSignature 1; discover all interfaces listed in Status. Booking’s host-supplied `generateUuid(): MaybePromise<ID>` maps a successful result to its canonical text and refuses creation on failure; other ID-only consumer ports do likewise. Record owners must check version and allocation, not import private code. Clock, Cryptographic, IAM, Logging, Observability and Audit retain their own responsibilities and are not library dependencies. The presentation contributions use the declared help, locale, capability and component exports; host assembles resources without copying.

## 14. Compatibility and versioning

- A profile revision fixes its meaning, defaults and security properties. A change to any of them is a new revision; earlier revisions remain selectable until deprecated through a coordinated contract version.
- Removing or renaming a public member, profile, format, code or message key, narrowing input or changing a default is breaking. Additions must be optional and leave existing results' meaning unchanged.
- Consumers must treat new profile identifiers, warning codes and availability reasons as possible additions. Error codes change only with the catalogue `revision`.

UUID operation names, signatures, source IDs, accepted formats, default v7, catalogue codes and discovery IDs are retained; migrate imports from both former package names to this package. The old optional UUID injection binding is retired; no separate UUID provider package. Existing consumer contracts and bindings require coordinated owner reconciliation and independent acceptance before operational adoption. Incompatible changes use a new contract version; package and catalogue revisions are distinct. The source namespaces `uuid-generator` and `secret-string` remain stable message/error identifiers.

## 15. Test doubles

### 15.1 Generation facet

A consumer may write a test-only double of `SecretString` or the components. It must:

- declare these types and signatures, reproduce the validation order, failure codes, availability, acknowledgement, atomicity and clearing rules it exercises;
- return values of the documented shape and length that are recognisably fixtures (for example repeated `A`, or `test_` recipes), and never claim real assessment of a case it does not model;
- return `secret-string.internal` rather than success for an unmodelled request; it may force any code to test a failure path;
- live only in test or development code, never in a production build. It is not a second contract.

A test-only substitute for the direct UUID exports must follow §15.2; there is no production UUID injection port.

#### Conformance vectors

| ID | Call or input | Expected |
|---|---|---|
| V01 | `assessProfile({profile: 'password'})` | `exact`, `entropyBits` 157.31 (± 0.01), `recommended` |
| V02 | `assessProfile({profile: 'password-8'})` | 52.44; `constrained`; warns `short-compatibility-length` |
| V03 | `assessProfile({profile: 'passphrase'})` | 77.55; `purpose-dependent` |
| V04 | `assessProfile({profile: 'pin-4'})` | 13.27 (9,886 eligible values) |
| V05 | `assessProfile({profile: 'pin-6'})` | 19.93 |
| V06 | `assessProfile({profile: 'password', options: {length: 12, require: [upper, lower, digit, symbol]}})` | 78.14, with `upper` … `symbol` from `CHARACTER_SETS` |
| V07 | `assessProfile({profile: 'username'})` | 69.69; `not-applicable` recommendation |
| V08 | `generate({profile: 'password', options: {length: 7}})` | `invalid-input`, field `length` |
| V09 | `generate({profile: 'password-16', options: {length: 16}})` | `invalid-input`, field `length` |
| V10 | `generate({profile: 'nope'})` | `unknown-profile` |
| V11 | `generate({profile: 'rsa', options: {purpose: 'signing'}})` | `invalid-input`, field `profile` |
| V12 | `generate({profile: 'uuid-v4'})` with failing secure entropy | `entropy-unavailable` |
| V13 | `generate({profile: 'password', constraints: {disallowedProfileIds: ['password']}})` | `policy-refused` |
| V14 | `generate({profile: 'password', count: 101})` | `limit`, `limit` 100 |
| V15 | `generate({profile: 'backup-code'})` | 10 distinct values matching `XXXX-XXXX-XXXX` |
| V16 | `generate({profile: 'totp-secret', options: {algorithm: 'SHA512'}})` | 103 Base32 characters |
| V17 | `generateAsync` with an already aborted signal | `cancelled`, outcome `cancelled` |
| V18 | `formatOutput` of bytes `FB EF FF` to `hex`, `base64`, `base64url` | `fbefff`, `++//`, `--__` |
| V19 | `formatOutput` of a `password` value `=1111111` as `csv-safe` | Value field `"'=1111111"` |
| V20 | `formatOutput` of a private component without `acknowledgement` | `export-not-confirmed` |

### 15.2 UUID facet

A test-only substitute implements the exact signatures and all observable results/fault precedence, uses valid fixed RFC vectors and independent byte copies, distinguishes supported versions and failures, and exposes the identical immutable catalogue. Exercise collisions, time regression and unavailable primitives by controlled isolated fixtures; never introduce a public provider injection API, production alias or operational security bypass. Unsupported fixture behaviour must not be reported as successful. Do not assert statistical uniqueness or treat deterministic fixtures as secure entropy evidence.

Representative contract vectors (failure names use the full prefix in §7.2):

| Input or condition | Required observation |
|---|---|
| `parseUuid('F81D4FAE-7DEC-4D0C-A765-00A0C91E6BF6')` | Canonical lowercase text, version 4, variant 2; bytes f8 1d 4f ae 7d ec 4d 0c a7 65 00 a0 c9 1e 6b f6 |
| `parseUuid('017f22e2-79b0-7cc3-98c4-dc0c0c07398f')` | Same text, v7, variant 2, timestamp 1645557742000 in first six octets |
| `validateUuid('00000000-0000-4000-8000-000000000000')` | true (structural validity only) |
| `validateUuid('00000000-0000-7000-8000-000000000000', 4)` | version-mismatch |
| Nil or Max, even with supported expected version | unsupported-variant |
| `validateUuid('00000000-0000-1000-8000-000000000000', 7)` | unsupported-version before mismatch |
| Unsafe byte view + unsupported expected version | invalid-input |
| Malformed text + expected version 5 | unsupported-version before malformed |
| Wrong length or grammar with supported expected version | malformed |
| Generation at time 0 or maximum, fresh secure random fields | v7 with exactly that timestamp |
| Time invalid and entropy missing | v7 clock-unavailable; v4 entropy-unavailable |
| Same-millisecond or regressing clock | independent v7 successes if primitives work; no monotonic guarantee |
| Mutate one returned byte array | no change to original input, text, other results or later calls |

## 16. Important considerations

- `password-8` to `password-32` reject `length`.
- `alphabet` with `classes` is invalid; `exclude` of a character not in the alphabet is invalid.
- Key pair profiles fail on `generate`; use `generateAsync`.
- `csv-safe` changes some values; `text` does not.
- A single password needs no acknowledgement; two do, and so does one private key.
- A bundle never contains `'` in any value.
- UUID profiles use the same internal UUID implementation; availability depends on local native facilities, not a host-supplied provider.
- `jwt-*` output is encoded bytes, not the text to use as a key.

- Do not use UUIDs as bearer secrets or evidence of authority, allocation or time; preserve owner-assigned IDs for repeated committed commands.
- Direct UUID callers can import `./uuid` to isolate dependency load from optional presentation and expensive keys.
- UUID generation failures do not invalidate interpretation; v4 is unaffected by unavailable time. Never hide failed entropy or invent a timestamp.
- An unaccepted provider, unsupported algorithm, runtime or hybrid specification cannot be substituted with weaker material; refuse the affected profile.
