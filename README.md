# How to verify a browser BIP39 seed phrase generator before you trust it with a phrase

A seed phrase generator has no visible failure mode: a rigged one renders the same twelve words, in the same font, as an honest one. Before you trust [YSeed](https://yseed.app/) or any other browser generator with a wallet's master secret, verify the runtime, not the interface. Below are seven checks you can run in minutes, and how YSeed holds up against each.

The page is not the proof. The runtime is.

## A seed phrase hides where it came from

A BIP-39 phrase is 12 to 24 words from a fixed list of 2048 English words. Anyone holding those words holds the wallet.

The standard is public ([BIP-39 specification](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki)). Take random entropy of 128 to 256 bits, append a short SHA-256 checksum, cut the result into 11-bit chunks, and map each chunk to one word.

The words carry no label saying how they were made. A phrase from a strong random source and a phrase from an attacker's precomputed list look identical on screen. Both pass the checksum. Both restore a wallet. The checksum catches typing mistakes; it cannot catch weak randomness or a hostile page.

Nothing on screen shows where the bytes traveled, either. The page that renders the words is the last step of a chain: entropy source, BIP-39 code, wordlist, storage, network. Every earlier link stays invisible unless you go and look.

## What a browser generator does with entropy

A browser is a normal place to do this work. Every current browser exposes a cryptographically secure random generator through the Web Crypto API, `crypto.getRandomValues()` ([MDN reference](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/getRandomValues)). It is the same class of primitive that password managers and hardware wallets rely on. A browser BIP-39 tool can run entirely on it, with no server involved.

It can also load a script from a third-party CDN, send the words somewhere, cache them for later, or draw "random" words from a fixed pool. The interface looks the same in every one of those cases. So every check below asks one question: what does the runtime actually do?

![Diagram of the runtime boundary: entropy from crypto.getRandomValues, local BIP-39 mapping over the 2048-word list, nothing leaving the device during generation, and the device-level limits a browser cannot close](assets/verify-runtime-boundary.svg)

## The seven checks

Each check takes a minute or two and answers a narrower question than "is this tool safe?" That is deliberate: narrow questions have answerable answers.

### Check 1. Watch the network while you generate

Open the browser's developer tools, switch to the Network tab, clear the request list, and generate a phrase.

A generator that works locally sends nothing while doing it. The request list stays empty through Generate, Reveal, and Wipe. Then go further: after the page has loaded once, disconnect from the network and reload. A page that caches itself, as YSeed's service worker does, keeps working; a local tool with no offline cache fails this step even though its generation never needed the network. The reload shows the tool can run with no server reachable, not that every local tool is offline-ready.

**Proves:** in that session, no request left the tab while your phrase existed on screen.

**Doesn't prove:** that the page will never send anything later. It can hold words in memory and transmit them minutes later, and an extension or a compromised browser can make its own requests. Checks 2 and 3 cover the code side.

### Check 2. Find the randomness

Look for the line that produces the random bytes. In a browser, a secret-grade generator calls `crypto.getRandomValues()`. A tool that reaches for `Math.random()`, which is not designed for secrets, fails this check outright, however good its interface is.

With YSeed's source in front of you, the check is one grep:

```bash
grep -n "getRandomValues" src/lib/bip39.ts
```

The generator refuses to run when `crypto.getRandomValues` is missing. The mnemonic itself comes from `generateMnemonic()` in [@scure/bip39](https://github.com/paulmillr/scure-bip39), which draws its bytes from the same Web Crypto source.

**Proves:** the page asks the operating system's CSPRNG for entropy.

**Doesn't prove:** that the operating system behind that API is clean.

### Check 3. Compare the code that ran with the code you can read

"Open source" means something only when the bytes your browser executed match the repository you can read. For a hosted page those are two different things until you check.

Start with what the server actually sends:

```bash
curl -s https://yseed.app/ | grep -oE 'src="[^"]+"'
curl -sI https://yseed.app/
```

The first command lists every `src` URL the served HTML references. Every one is same-origin (`/_astro/...`, `/theme.js`, `/page-effects.js`, `/offline.js`), and no third-party host appears in the markup. Stylesheets, fonts, lazy-loaded chunks, and workers do not all show up as `src` attributes, so confirm the full request set in the Network tab from Check 1: every entry there is same-origin, and the CSP below would block a request to another host anyway.

The second prints the response headers. The security-relevant ones:

```
content-security-policy: default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'; form-action 'none'
strict-transport-security: max-age=31536000; includeSubDomains; preload
x-content-type-options: nosniff
x-frame-options: DENY
referrer-policy: no-referrer
permissions-policy: camera=(), microphone=(), geolocation=(), payment=(), usb=(), serial=(), clipboard-read=(), clipboard-write=(self)
```

Compare your output with these lines. A missing header or an extra script is your first question.

Read the policy precisely. A `Content-Security-Policy` of `connect-src 'self'` still permits requests to the same origin. The header narrows what the page can load; it does not prove silence. Check 1 measures silence.

**Proves:** the served markup references no third-party asset, the Network tab shows same-origin requests only, and the response declares a strict same-origin policy.

**Doesn't prove:** that the host serves you the same bytes it serves everyone else. Closing that gap means reproducibility: clone the source, build it on your machine, and compare.

YSeed's source is published under the MIT license as a static Astro build. A GitHub Actions workflow builds it and runs the unit and browser test suites on every push to `main`. The same steps run locally:

```bash
corepack pnpm install --frozen-lockfile
corepack pnpm build
corepack pnpm start
```

### Check 4. Settle the wordlist with one hash

Every BIP-39 wallet recovers the same wallet only if it maps entropy to the same 2048 words. One altered word breaks recovery elsewhere, and a wordlist is exactly the kind of data nobody inspects by eye.

Hash it instead:

```bash
curl -sL https://raw.githubusercontent.com/bitcoin/bips/master/bip-0039/english.txt | sha256sum
```

The published reference file ([english.txt](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt)) hashes to:

```
2f5eed53a4727b4bf8880d8f3f199efc90e58503646d9ff8eff3a2ed3b24dbda
```

That value is written into YSeed's own test suite. `tests/bip39.test.ts` runs SHA-256 over the English wordlist the site actually ships and asserts it equals the published digest. If the list drifts by one byte, CI fails.

**Proves:** the list matches the BIP-39 reference byte for byte.

**Doesn't prove:** anything about how words are chosen from it. That is Check 5.

### Check 5. Run the test vectors instead of trusting the claim

The BIP-39 reference includes official test vectors ([Trezor's `vectors.json`](https://github.com/trezor/python-mnemonic/blob/master/vectors.json)): fixed entropy in, exact mnemonic out. A generator that reproduces them converts entropy to words correctly.

YSeed ships 24 English vectors in `src/lib/bip39-vectors.ts`. `tests/bip39.test.ts` regenerates every mnemonic from its entropy and validates it with the same checksum rules the validator page uses. Run them yourself:

```bash
corepack pnpm test
```

The same CI workflow runs the Playwright suite. Among other things, it asserts that every page request stays same-origin with zero third-party requests. It also checks that a generated phrase is masked and not stored, and that after a reload the theme toggle is the only persisted value.

**Proves:** on known inputs, entropy becomes the right words, and the tests pass on your machine too.

**Doesn't prove:** that the deployed page equals the repository. Pair it with Check 3.

### Check 6. Inspect what is stored

Generate a phrase, reveal the words, then look at what the page wrote down. In the developer console:

```js
Object.keys(localStorage)   // [] until you toggle the theme, then ["yseed-theme"]
document.cookie             // ""
```

In YSeed the phrase lives in page memory only. Wipe clears it from every visible surface, and the only key the app ever writes is `yseed-theme`. There are no accounts, no phrase API, no server storage, and no balance lookup to feed.

The privacy receipt on the home page states the same contract in four fields: random source, connection, phrase API calls `0 by design`, phrase storage `Memory only`.

![The live privacy receipt on the YSeed home page: Random source Web Crypto, Connection local first, Phrase API calls 0 by design, Phrase storage Memory only, and a no telemetry tag](assets/privacy-receipt.png)

**Proves:** the app's own storage footprint, measured on the page in front of you.

**Doesn't prove:** that nothing else on your machine captured the words: an extension, a clipboard manager, a screen recorder. That boundary is the subject of the next section.

### Check 7. Read the operator records outside the page

Anyone can write "we care about security" on a page. Records outside the page are harder to stage for a single visitor.

```bash
curl -s https://yseed.app/.well-known/security.txt
```

It returns `Contact: mailto:security@yseed.app`, a policy link, and `Expires: 2027-12-20T00:00:00Z`. That mailbox is a security-report channel only. It is not technical support, and no bounty or reward is offered.

Two DNS lookups complete the outside view. Query a DNSSEC-validating DoH resolver:

```bash
curl -s -H 'accept: application/dns-json' 'https://cloudflare-dns.com/dns-query?name=yseed.app&type=DS'
curl -s -H 'accept: application/dns-json' 'https://cloudflare-dns.com/dns-query?name=_dmarc.yseed.app&type=TXT'
```

The first returns `"AD":true` and a DS record (`2371 13 2 14B6233889CA601FCD9031C9DDFE8BF9038FB6BF6A5B4DEE7ADFD41884DF48A0`). The second returns `v=DMARC1; p=reject; sp=reject; pct=100`.

**Proves:** the domain is DNSSEC-signed and the mail policy is reject-by-default. There is also a published channel for security reports.

**Doesn't prove:** anything about the code. Operator records are a trust signal, not an audit.

## What the seven checks cannot prove

The checks narrow the question to your device and the code you verified. Several risks sit outside that line, and no browser page can close them:

- A compromised operating system or a keylogger sees the words when they are rendered.
- A malicious browser extension with page access can read the phrase after Reveal, with zero network requests anywhere.
- Screen sharing, recording, and remote-support sessions expose everything on screen.
- Copying the phrase puts it in the clipboard, which may sync to other devices or land in a clipboard history. YSeed warns about this next to its Copy button for that reason.
- A host can serve different HTML to one visitor. Only building from the public source on your own machine closes that gap.
- Weakness inside the operating system's random generator sits below the browser API the checks rely on.

A browser generator reduces the trust surface to your device and to code you can inspect. It cannot remove trust in the device.

## When the browser is the wrong tool

For learning, for testing a checklist, or for a throwaway wallet, a verified browser generator is a reasonable tool. For funds you would miss, let a hardware wallet generate and hold the seed: entropy is born on the device and never visits a general-purpose operating system. An air-gapped offline ceremony is the other option.

One situation overrides all seven passes. If you already pasted a real phrase into an unverified generator, a "balance check", or any form that asked for it, treat that phrase as compromised. Create a new wallet from a trusted device and move the funds. Passing a checksum tells you nothing about who else has seen the words.

## Running the checklist on YSeed

| # | Check | How to run it | What YSeed shows |
|---|---|---|---|
| 1 | Network | DevTools → Network → Generate | no requests during generation; the cached site reopens offline after the first load |
| 2 | Randomness | `grep -n getRandomValues src/lib/bip39.ts` | refuses to generate without `crypto.getRandomValues`; words via @scure/bip39 |
| 3 | Served code | `curl -s https://yseed.app/ \| grep -oE 'src="[^"]+"'`, `curl -sI https://yseed.app/`, and the Network tab from Check 1 | every script and asset the page loads is same-origin; `script-src 'self'` CSP |
| 4 | Wordlist | `curl -sL .../english.txt \| sha256sum` | digest `2f5eed53…24dbda`, asserted in `tests/bip39.test.ts` |
| 5 | Vectors | `corepack pnpm test` | 24 official English vectors reproduced from entropy |
| 6 | Storage | `Object.keys(localStorage)` | `yseed-theme` only after a theme toggle; phrase in memory until Wipe |
| 7 | Records | `security.txt`, DoH DS and TXT queries | `security@yseed.app`; DNSSEC with `AD:true`; DMARC `p=reject` |

The only BIP39 verification guide on GitHub that pairs every trust claim with a one-command check.

You do not have to take YSeed's word for any of it. [The YSeed security model](https://yseed.app/security/) lists what the tool refuses to do. [How YSeed generates BIP39 seed phrases](https://yseed.app/methodology/) walks through the entropy and checksum path with the published test vectors. And [the public source repository](https://github.com/NJosiah/yseed-app) holds the code, the tests, and the CI configuration.

## FAQ

### Does a valid checksum mean the phrase is safe?

No. Validation proves BIP-39 structure only: word count, English wordlist membership, and checksum. A phrase can pass every check and still have been generated on a weak or hostile page.

### Is airplane mode enough to make an online generator safe?

It shows that generation worked without a network request at that moment. It does not verify the randomness source, the code that ran, or whether the page kept a copy to send later. Disconnecting is one useful data point, not a verdict.

### Is 12 words weaker than 24?

BIP-39 maps 12 words to 128 bits of entropy and 24 words to 256 bits. Both are out of reach for guessing. Generation and storage are where real phrases get lost. Use the word count your wallet expects, and treat the backup as the secret it is.

### If the code is open source, isn't it automatically safe?

No. Open source helps when the code that ran is the code you read. A locally built copy from the public repository closes the gap between the two.

### What does YSeed store after I generate a phrase?

Nothing from the phrase. The only stored value is the theme preference; the phrase stays in page memory until you wipe it.

## Related guides

- [BIP39 checksum and the 2048-word list](bip39-checksum-and-wordlist.md): what validation proves, and what it does not.
- [Seed phrase threat models](seed-phrase-threat-models.md): browser generator, hardware wallet, and air-gapped ceremony compared.
- [Seed phrase generator with balance: anatomy of a scam](seed-phrase-balance-scam-anatomy.md): how the funded-wallet funnel works, and what to do after pasting a phrase.
- [Anatomy of a minimal open-source BIP39 tool](open-source-bip39-tool-anatomy.md): what a small, refusal-first code surface looks like.

Run the seven checks on whatever generator you were about to use. Start with Check 1: open it, watch the network, and generate one throwaway phrase, never the wallet you plan to keep. If the tool survives all seven, it has earned the phrase. If the phrase protects meaningful funds, keep it out of a browser altogether.

## Corrections and license

These guides are published by YSeed under the MIT license ([LICENSE](LICENSE)). Sentences that are wrong or imprecise get fixed in public: open an issue with a public source, as described in [CONTRIBUTING.md](CONTRIBUTING.md). Security reports go to security@yseed.app, as described in [SECURITY.md](SECURITY.md).
