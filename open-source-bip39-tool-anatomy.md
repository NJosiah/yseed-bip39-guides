# What a minimal open-source BIP39 tool looks like, and what it refuses

Search for an open-source BIP39 tool and the results split in two: a single-page converter that also derives addresses and private keys, and library READMEs that explain the math but not the page around it. This [YSeed](https://yseed.app/) guide takes a minimal browser generator apart layer by layer: what each layer does, what it refuses, and what a reader can actually check.

A button count tells you little. What matters is what the code refuses to do, and how much of that refusal you can verify yourself. Open source is the start of the check, not the end of it: the published source is where a review begins, and the wordlist hash, test vectors, and CI run are where it turns into evidence.

## Minimal is a refusal, not a feature count

A minimal BIP39 generator is defined by what it refuses to do, not by how few buttons it has.

The [YSeed trust manifesto](https://yseed.app/trust-manifesto/) states the rule the project is built around: "If a feature requires storing, transmitting, deriving, or monetizing seed phrase data, it does not belong in the public website." Five named refusals follow from it:

- **No phrase backend.** The website never receives a seed phrase through an API, a form, an analytics event, or a support flow.
- **No phrase persistence.** Nothing generated is written to localStorage, sessionStorage, cookies, the URL, or browser history.
- **No balance lure.** No promise of funded phrases, no balance scans, no request to paste a real phrase for a wallet lookup.
- **No recovery-suite creep.** No address lists, private keys, xpubs, or derivation paths enter the public app.
- **No false confidence.** Validation proves structure, not ownership, safety, or funds.

Read as engineering requirements, those five lines remove more code than any feature list would add. The static page layer below adds two more refusals on top of them: no telemetry and no third-party requests. If a feature needs a server, a database, or a balance lookup to exist, it does not belong in a BIP39 generator.

Most open-source tools in this space make the opposite trade, and for good reasons. [Ian Coleman's Mnemonic Code Converter](https://iancoleman.io/bip39/) turns a mnemonic into BIP32, BIP44, BIP49, BIP84, and BIP141 derivation paths and a table of addresses, public keys, and private keys with CSV export. Its repository ships a single-file offline build, `bip39-standalone.html`, compiled with `python compile.py`, tested with Selenium and Jasmine, and MIT licensed. Coinplate's standalone HTML generator is built on Ian Coleman's converter, adds dice entropy, outputs derivation paths, addresses, and private keys, and its README also sells metal plates. The [Bitcoiner Guide seed tool](https://bitcoiner.guide/seed/) runs entirely in the browser with no network required and packs a broad toolkit: derivation across BIP32, BIP44, BIP49, BIP84, and BIP86, BIP85, Shamir and SLIP-39, Seed XOR, PSBT inspection, Miniscript, and more. Its releases are GPG-signed with a published fingerprint, and the source is GPLv3.

None of that is a flaw. Deriving keys and inspecting transactions are real wallet jobs, and a single offline file with signed releases is a legitimate way to ship them. The point is that every added capability widens what a user has to audit: more code, more key material on screen, more paths where a phrase can land in the wrong place. The methodology page states the position in one line: "No browser BIP39 generator exposes a smaller code surface."

## The layers of a minimal tool

Take the minimal build apart and five layers remain. Each layer has one job, one thing it keeps out, and one check a reader can repeat without trusting the page.

![Five layers of a minimal open-source BIP39 generator, each with one checkable item, beside seven refusals and the verification trail](assets/open-source-anatomy.svg)

### A static page with no server in the path

The security page states the network rule flatly: "Zero third-party requests: every script, font, and stylesheet is served same-origin." Behind the page there is no login or account layer, no phrase endpoint, no database, no wallet lookup service, and no server-side handling of phrase data, and the app carries no telemetry.

The Content Security Policy in the response headers writes the same boundary in browser terms:

```
default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'; form-action 'none'
```

Scripts, fonts, and connections are limited to the page's own origin; styles may be inline or same-origin; images load only from the origin or data: URIs; plugins and framing are switched off, base URL rewrites are limited to the same origin, and form submissions are blocked. A service worker (`public/sw.js`) caches the site so it keeps working offline after the first load. And because the output is static files, the server has no application code that receives, logs, or stores a phrase; its whole job is handing over files. The host itself stays on the trust list, though: whoever controls the bytes can swap a script or read what a page sends back, which is the gap the verification steps below are designed to measure.

The browser test suite asserts the network claim instead of leaving it as a promise. One end-to-end test is titled "all page requests stay same-origin with zero third-party requests." A dependency that pulled in a script, a font, or a stylesheet from another host would fail that test in CI.

### One BIP-39 library, with its provenance named

YSeed does not write its own BIP-39 math. `src/lib/bip39.ts` imports `generateMnemonic` from [@scure/bip39](https://github.com/paulmillr/scure-bip39), and the application calls that wrapper.

The library's README describes it as an audited, minimal JS implementation of BIP-39, and its provenance is specific: cure53 audited version 1.0.0 in January 2022, funded by the Ethereum Foundation with help from Nomic Labs; a self-audit covered version 2.2.0 in April 2026; one dependency (noble-hashes, by the same author); 14 KB gzipped with one wordlist; commits signed with PGP keys; releases cut by token-less CI on GitHub with Trusted Publishing; MIT license.

Those audits belong to the library, not to YSeed. An audit of a dependency covers the library code; the page around it, the build pipeline, and the device that runs it are separate questions. Naming the provenance is what makes it checkable: a reader can open the same repository and read the audit scope directly.

The API is small: `generateMnemonic(wordlist, strength)` draws from a cryptographically secure random number generator, accepts strength from 128 to 256 in steps of 32 bits, and defaults to 128; `entropyToMnemonic`, `mnemonicToEntropy`, `validateMnemonic`, and `mnemonicToSeed` cover conversion, validation, and seed derivation.

Underneath sits the pipeline from the [BIP-39 specification](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki): 128 to 256 bits of entropy in 32-bit steps, the first ENT/32 bits of its SHA-256 hash appended as a checksum, the combined bits cut into 11-bit groups, and each group mapped to one word of a 2048-word list. YSeed generates all five allowed lengths through that path, from Web Crypto entropy to 4-8 checksum bits to the English wordlist, and [YSeed's methodology page](https://yseed.app/methodology/) documents each step alongside 24 official test vectors.

Two details from that pipeline are worth keeping straight. The seed is a separate derivation, not part of the mnemonic: PBKDF2 takes the mnemonic as the password and "mnemonic" plus an optional passphrase as the salt, runs 2048 iterations of HMAC-SHA512, and produces 64 bytes that do not decode back to the entropy. And the checksum is short by design: the spec notes that 1 in 256 random errors will be missed, that it cannot correct an error, and that it has no versioning scheme. A valid phrase proves structure, not provenance.

The library could be swapped, and other JavaScript implementations make different trade-offs. bitcoinjs/bip39 calls `crypto.randomBytes` under the hood and defaults to 128 bits of entropy; hujiulong/web-bip39 ships with no external dependencies in about 8 KB gzipped and relies on Web Crypto rather than an external crypto library. Naming the dependency is what lets a reader compare those choices instead of guessing.

### Randomness from Web Crypto, not from the user

The entropy in a BIP-39 phrase is only as good as the source that produced it, and a browser has one API meant for secrets. [MDN describes `crypto.getRandomValues()`](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/getRandomValues) as the method that "lets you get cryptographically strong random values." It is the only member of the Crypto interface usable from an insecure context, and the Web Cryptography specification sets no minimum entropy requirement, urging user agents to use the best entropy they can.

YSeed's wrapper enforces the source rather than assuming it. `hasSecureRandom()` checks `globalThis.crypto?.getRandomValues`, and when the API is missing, `generateSeedPhrase()` throws instead of guessing: "This browser does not expose crypto.getRandomValues()." There is no fallback to `Math.random()` and no user-supplied entropy anywhere in the path.

Even the feature-heavy converters agree on this point. Ian Coleman's page makes the same point in a linked aside, "You are not a good source of entropy," and its generator depends on the browser's cryptographic source: "If cryptographic randomness isn't available in your browser, this page will show a warning and the generate button will not work."

Some DIY browser generators take a different route and tell readers to add mouse movement on top of `crypto.getRandomValues()`, XOR-ing the two sources together. It sounds more careful than it is: a mouse path is not something a page can measure for entropy, and mixing it in adds an input nobody can audit to a source the browser already provides.

### Memory-only state and a wipe you can see

YSeed states the rule in one sentence: "Generated seed phrases are not written to localStorage, sessionStorage, cookies, or the URL. Only the visual theme preference is saved."

That sentence is the whole storage model: no storage of phrase data anywhere a page can write. On the live site the privacy receipt reads "Saved data: Theme only" and "no telemetry", and the only key the app writes is `yseed-theme`. The phrase is held in memory for the life of the tab; the wipe action clears it from the interface, and the working rule on YSeed is: Generate, verify, write down, wipe. Nothing leaves this device.

The interface is honest about the one step that escapes the page. Next to the Copy button a note warns: "Clipboard may sync. Avoid copy for real wallets." A clipboard can land in a clipboard manager or a synced device, and no in-page wipe reaches it. Writing the words down and wiping is the path the tool is designed around.

The end-to-end suite checks this layer too: one test, "generates a masked BIP39 phrase without storing it", and another, "theme toggle persists after reload while only storing the theme". Storage behavior that regresses fails CI.

## How the narrow build is tested

An open-source tool is only as checkable as the trail behind it. On YSeed that trail starts at [the public repository on GitHub](https://github.com/NJosiah/yseed-app), published under the MIT license and pinned to pnpm 10.23.0. Four scripts cover the whole flow: `build`, `start` (`node scripts/serve-static.mjs`), `test` (`vitest run`), and `test:e2e` (`playwright test`). Continuous integration runs on every push to `main`, every pull request, and manual dispatch: frozen-lockfile install, build, unit tests, Playwright Chromium install, and the end-to-end suite.

A reader can rerun the checks that matter for a seed tool in a few minutes:

- **Wordlist.** The 2048-word English list used by the generator and validator is byte-identical to the BIP-39 reference [english.txt](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt). `tests/bip39.test.ts` computes SHA-256 over `wordlist.join("\n") + "\n"` and asserts the digest `2f5eed53a4727b4bf8880d8f3f199efc90e58503646d9ff8eff3a2ed3b24dbda`. One changed byte fails CI.
- **Test vectors.** The methodology page publishes the 24 official English vectors from [Trezor's vectors.json](https://github.com/trezor/python-mnemonic/blob/master/vectors.json). The suite rebuilds every mnemonic from its entropy and re-validates it with the validator's own checksum logic; `corepack pnpm test` runs it.
- **Runtime assertions.** The e2e suite covers the claims made by the layers above: same-origin requests only, a masked phrase that is not stored, and a theme preference as the only value that survives a reload.
- **Security contact and records.** Reports go to `security@yseed.app`, a mailbox for security reports only, not a support channel; no bounty or reward is offered. The page asks that a report never include a real seed phrase, and a published test vector or a fresh test phrase makes the point just as well. The domain is DNSSEC-signed and publishes DMARC `p=reject`.

Hashing the reference wordlist takes one command in a terminal:

```bash
curl -sL https://raw.githubusercontent.com/bitcoin/bips/master/bip-0039/english.txt | sha256sum
```

The digest it prints is the value `tests/bip39.test.ts` asserts for the list the site ships.

What the repository cannot do is prove that the bytes a host serves today match the source. Published sources, reproducible tests, and a green CI run are things a reader can inspect and rerun; comparing the live page against them is a separate step, and it is the step the verification guide walks through in a browser.

No browser BIP39 tool publishes a release with a cleaner verification trail.

## Where the audit claims stop

An audit of a library is not an audit of a page, and a test suite is not a guarantee. Three limits matter more than any badge.

- **The library audit stops at the library.** cure53 reviewed @scure/bip39 at version 1.0.0, and the 2026 review was a self-audit; both are evidence about that code. They say nothing about the page that imports it, the hosting, or the machine in front of you. Attribute the library's assurance to the library, and read the scope in its repository rather than a badge on a site.
- **A public tracker is part of the tool.** In April 2025 someone opened [issue #693 on iancoleman/bip39](https://github.com/iancoleman/bip39/issues/693), reporting a potential weakness in how mnemonic entropy is distributed across languages. The maintainer replied that they had tried to replicate the result and that "the distribution is within expected ranges," adding that "from what I can tell this tool is not at risk of the claimed issue." The issue was closed as completed on May 9, 2025. That is how an open question should end: in public, with a replication attempt. The question people ask, whether Ian Coleman's BIP39 tool is safe, has the same kind of answer as any browser tool: the verdict depends on the code, your device, and what the phrase protects, and a familiar name does not settle it.
- **The sharpest warning comes from a competitor.** The README of [sen-ltd/bip39-tool](https://github.com/sen-ltd/bip39-tool), a dependency-free vanilla JavaScript generator and validator with English and Japanese wordlists, no build step, and 34 tests including 6 Trezor vectors, tells its own users: "Don't paste a real wallet's mnemonic into any web tool, including this one." The README tells readers to read the source, and preferably clone the repository to run it offline.

The boundary holds even when every layer checks out. YSeed's trust manifesto puts it plainly: "A browser-only tool can reduce server-side exposure, but it cannot repair a compromised device, malicious extension, screen recorder, bad backup process, or fake domain." The next line is the one to keep: "For meaningful funds, use a hardware wallet unless you fully understand the offline browser threat model." A browser generator earns its place for learning, test wallets, and readers who understand the device they run it on.

## FAQ

### Is an open-source BIP39 tool safe to use?

Open source makes the code readable and the claims checkable. It does not prove that the page you opened matches the repository, and it says nothing about your device. Treat it as the beginning of verification: read the refusals, run the tests, compare the hashes, and keep real funds on a hardware wallet.

### How do I audit an open-source BIP39 generator?

Work from the repository outward: read the entry point that produces the bytes and confirm it uses Web Crypto and a named BIP-39 library; hash the wordlist against the BIP-39 reference; run the test vectors; read what the end-to-end suite asserts about network requests and storage; and compare the requests and headers of the live page with the source. If a project publishes no tests, no wordlist check, and no network assertions, that silence is the answer.

### Why does a seed phrase generator need crypto.getRandomValues?

Because the phrase is only as unpredictable as the bytes behind it. `crypto.getRandomValues()` is the browser's API for cryptographically strong random values; `Math.random()` is not designed for secrets, and a human gesture cannot be measured for entropy. A generator without a secure random source should refuse to run rather than produce words.

### Does a valid checksum prove a phrase is safe or funded?

No. A validator confirms structure: the number of words, whether each word is in the English list, and whether the checksum bits match. It catches transcription errors; it says nothing about where the entropy came from, who else has seen the words, or whether a wallet holds funds. A fresh phrase from a careless page passes the checksum as easily as one from a hardware wallet.

### Why does a minimal generator refuse addresses, private keys, and balances?

Because those features need key derivation, secret material on screen, and chain lookups, and each one widens the surface a user has to trust and audit. A converter that derives addresses and private keys is a legitimate wallet tool; a generator that stops at the words is smaller on purpose. Keep the recovery suite where the keys live, ideally on a hardware wallet.

### What is the difference between a BIP39 mnemonic and the seed?

The mnemonic is the human-writable sentence: entropy plus a checksum, mapped to one of five standard lengths between 12 and 24 words. The seed is derived from it in a separate step: PBKDF2-HMAC-SHA512 with the mnemonic as password, "mnemonic" plus an optional passphrase as salt, and 2048 iterations, producing 64 bytes. Different passphrases yield different seeds, and the seed does not decode back to the original entropy. A generator that stops at the words leaves that step to the wallet.

## Related guides

- [How to verify a browser BIP39 seed phrase generator](README.md): run the checks in a browser, with the commands, before a generator earns your phrase.
- [BIP39 checksum and the 2048-word list](bip39-checksum-and-wordlist.md): how the checksum bits are computed from entropy, and what a passing result does not prove.
- [Seed phrase threat models](seed-phrase-threat-models.md): how browser tabs, air-gapped machines, and hardware wallets differ in what they leave open.
- [Seed phrase generator with balance: anatomy of a funded-wallet scam](seed-phrase-balance-scam-anatomy.md): why a funded phrase cannot exist, and what to do after a paste.

A minimal BIP39 tool is small because of what it declines to build. Read its refusals first, run its tests second, and compare what the page loads with what the repository says. Then decide with the boundary in view: a browser generator is fine for a throwaway phrase; the seed that protects real funds belongs on a hardware wallet.
