# BIP39 checksum and the 2048-word list: what validation proves, and what it doesn't

Your wallet rejects a seed phrase, or accepts it and shows an empty account. Those are different problems, and only the rejection can involve the checksum. A BIP-39 checksum is a short SHA-256 fragment appended to entropy to catch most transcription errors. Before trusting [YSeed](https://yseed.app/) or any other validator's green check, know what it computes and what it ignores.

A checksum catches typos. It cannot tell you where the words came from.

## Where the checksum lives: ENT, CS, and 11-bit groups

BIP-39 turns randomness into words in one pass ([BIP-39 specification](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki)). Take ENT bits of entropy, append CS checksum bits, cut the whole string into 11-bit groups, and map each group to a word in a 2048-word list.

The formulas from the spec fit in two lines:

```
CS = ENT / 32
MS = (ENT + CS) / 11
```

ENT runs from 128 to 256 bits at 32-bit steps. That gives five word counts:

| Words (MS) | Entropy bits (ENT) | Checksum bits (CS) | Total bits (ENT + CS) |
|---:|---:|---:|---:|
| 12 | 128 | 4 | 132 |
| 15 | 160 | 5 | 165 |
| 18 | 192 | 6 | 198 |
| 21 | 224 | 7 | 231 |
| 24 | 256 | 8 | 264 |

The checksum comes from SHA-256(entropy): its first ENT/32 bits. For a 12-word phrase that is 4 bits, taken from the first byte of the hash.

The last word is where this becomes visible. In a 12-word phrase its 11 bits hold the final 7 bits of entropy plus the 4 checksum bits. Fix the first 11 words and only 1 in 16 of the 2048 possible last words will match the checksum: 128 valid choices out of 2048. That is why a mistyped or rewritten last word usually fails instead of quietly becoming another phrase.

## Worked example: the all-zero phrase, rebuilt from scratch

Take the official all-zero test vector: 16 zero bytes, 128 zero bits. Every step below can be redone with a calculator or a language that ships SHA-256 in its standard library.

1. Hash the entropy. SHA-256 of 16 zero bytes is `374708fff7719dd5979ec875d56cd2286f6d3cf7ec317a3b25632aab28ec37bb`.
2. Take the checksum. The first byte is `0x37`, whose top 4 bits are `0011`: decimal 3.
3. Append. 128 zero bits followed by `0011` make 132 bits.
4. Cut into groups. 132 bits split into twelve 11-bit groups: eleven groups of `00000000000` and one final group `00000000011`.
5. Read the indexes. Binary `00000000000` is 0; `00000000011` is 3.
6. Map to words. Index 0 is `abandon`; index 3 is `about`.

The result is the familiar vector: `abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about`. It is a published BIP-39 test vector, included in the Trezor test vectors. Never put real funds behind it.

![Diagram: 128 zero entropy bits plus the first four SHA-256 bits form 132 bits, split into twelve groups of 11 bits; eleven groups index abandon and the last group 00000000011 indexes about](assets/bip39-checksum-bits.svg)

The whole calculation fits in a short script with nothing to install:

```python
import hashlib

entropy = bytes(16)                                  # 128 zero bits
checksum = hashlib.sha256(entropy).digest()[0] >> 4  # first 4 hash bits
bits = int.from_bytes(entropy, "big") << 4 | checksum
print([(bits >> (11 * (11 - i))) & 0x7FF for i in range(12)])
```

It prints:

```
[0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 3]
```

Read the words at those indexes in [english.txt](https://github.com/bitcoin/bips/blob/master/bip-0039/english.txt) and the phrase is back.

## The 2048-word list: 11 bits per word

Eleven bits encode 2048 values (2^11), which is why the list holds exactly 2048 words and why indexes run from 0 to 2047. The ends of the range are easy to remember: `abandon` sits at index 0, `zoo` at index 2047.

The English list is built for unambiguous entry. Words are sorted, and the first four letters identify each word uniquely, which is what makes four-letter autocomplete in wallets possible. The spec asks for UTF-8 with NFKD normalization, which canonicalizes the input instead of forgiving it: a compatibility form such as `ﬁ` decomposes to `fi`, while an accented `é` becomes `e` plus a combining mark, not a plain `e`. A word matches only when its normalized form is exactly one of the 2048 entries, so normalization does not rescue a misspelled or accented word.

Each word is a slot for 11 bits, nothing else. The list has no notion of rarity, strength, or order of importance. A phrase made of twelve common words is exactly as valid as one made of rare words, because the index is what carries meaning.

To look up a word by index or scan the full set, use [the searchable BIP39 wordlist](https://yseed.app/bip39-wordlist/).

## Three ways a phrase fails, and one that is not a failure

An "invalid seed phrase" error can hide four different situations. YSeed's validator separates them in its public source, and that separation is a good model for any BIP-39 tool.

| What the validator reports | Status | What it means | What to do |
|---|---|---|---|
| Some words are not in the BIP39 English wordlist. | `unknown-words` | At least one word is not one of the 2048 English words: a typo, a word from another language, or punctuation glued to a word. | Compare each word with the list on paper. Letter case and punctuation are normalized before the check; a wrong word is not. |
| Unsupported word count. | `bad-count` | The phrase is not 12, 15, 18, 21, or 24 words. A word may have been missed or doubled while copying. | Recount against your written backup. Do not add or drop words to make it fit. |
| Words are valid, checksum is not. | `bad-checksum` | Every word is in the list, but the final bits do not match the entropy. One substituted word or a swapped pair is enough to break it. | Recheck word order and spelling against the backup. Since the checksum is only 4 bits for 12 words, about 1 in 16 altered phrases would still pass by chance. |
| Valid BIP39 English phrase. | `valid` | Word count, list membership, and checksum all pass. | If the wallet still looks empty, look elsewhere: derivation path, passphrase, or a different backup standard. |

The quoted titles come from the validator's own messages. Other tools word the same cases differently, and some lump them together.

A valid phrase is not the same as a funded phrase. A fresh wallet with no transactions is valid and empty. So is a phrase restored at the wrong derivation path or with the wrong passphrase, although the words themselves are fine. A wallet that uses a different backup scheme will not read a BIP-39 phrase even if the words look right.

## Settle the wordlist with one hash

Everything above assumes the wordlist is the real one. A list that differs by a single word can make phrases that use the altered entry validate on one site and fail in conforming BIP-39 wallets. Nobody spots that by reading 2048 words, so hash the file instead:

```bash
curl -sL https://raw.githubusercontent.com/bitcoin/bips/master/bip-0039/english.txt | sha256sum
```

On macOS, use `shasum -a 256` in place of `sha256sum`.

The reference file hashes to:

```
2f5eed53a4727b4bf8880d8f3f199efc90e58503646d9ff8eff3a2ed3b24dbda
```

YSeed's test suite asserts the same digest over the list the site ships: `tests/bip39.test.ts` hashes the wordlist and compares it with the value above, so one changed byte fails the test suite and CI.

It also reproduces every mnemonic from its entropy and validates it with the same checksum rules used by the validator page, using the 24 English vectors from [Trezor test vectors](https://github.com/trezor/python-mnemonic/blob/master/vectors.json).

## What validation proves, and what it cannot

A BIP-39 validator answers three questions and nothing more:

- Are there 12, 15, 18, 21, or 24 words?
- Is every word in the 2048-word English list?
- Do the checksum bits match the entropy encoded by the words?

That is what validation proves: BIP39 structure only. The check is real, and it catches typos at the cheapest possible moment, before a restore fails or a phrase gets written down wrong.

It does not prove that the words are yours or that any wallet holds funds behind them. It does not prove that the entropy came from a sound random source or from a page you trust. It does not prove that the device where you typed the phrase is clean, or that nobody else has seen the words.

Weak randomness, a precomputed "recovered" phrase, a screen recorder, a browser extension: all of those produce phrases that pass the checksum. A checksum is a typo check, not a provenance check.

For the full walk-through of the algorithm with the same vectors, see [how the BIP39 checksum works](https://yseed.app/learn/bip39-checksum/).

## Validate without feeding a live phrase to a web page

Search for "check my seed phrase" and you will find pages that ask for all 12 or 24 words in one form. A validator needs the words to compute the hash, so the only real question is where that computation runs and who keeps the input. Anyone who reads the words can restore the wallet: that includes the site, its scripts, its logs, and anyone who can see your screen.

Two habits keep the question cheap:

- When you are only trying a tool, feed it a published test phrase such as the all-zero vector above. It is a published test vector with no secret value. Never send funds to an address derived from it.
- When the phrase is real, validate it offline with a wallet or tool you already trust, not in a page you found by searching. [The local BIP39 validator](https://yseed.app/bip39-validator/) checks structure only and reports the statuses in the table above, with no account, no phrase API, no server storage, and no balance lookup. Its own warning draws the line: demo or test phrases only on the live page, real recovery phrases offline.

Some guides answer "is my seed valid?" with a balance check: restore the phrase in a wallet or a web page and see whether anything is there. That step gets the order backwards.

A balance is not a property of the phrase; it is a property of the addresses a particular wallet derives. Importing a live phrase into another wallet or a web form spreads the secret at the exact moment you already suspect it. Settle the structure first, offline, and keep the live phrase off web forms while you do it.

## Word counts and entropy: 12 to 24

The five allowed lengths trade entropy against the number of words to write down: 128 bits at 12 words, then 160, 192, 224, and 256 bits at 15, 18, 21, and 24 words. A 128-bit secret is out of reach for guessing, and 256 bits is further out still.

Moving from 12 to 24 words buys margin, not a different failure mode: phrases get lost to weak randomness, phishing pages, screenshots, and careless backups. Guessing is not the realistic threat.

If you are choosing, 24 words widens the margin at the cost of twelve more words to copy correctly. Neither length turns the checksum into a safety proof.

## FAQ

### Why does my 12-word phrase fail the checksum?

A real word replaced by another, or two words swapped places while copying, is enough. Every word can be in the list and the phrase still fail: the checksum covers the whole sentence, and the last word carries the 4 bits that must match. Compare the phrase with your written backup word by word, including order, before touching any software.

### Does a valid checksum mean the wallet has funds?

No. Validation proves BIP-39 structure only: word count, English wordlist membership, and checksum. A brand-new wallet, a phrase restored with the wrong derivation path or passphrase, and a phrase from another backup scheme can all look empty or wrong while every word is valid. Balance is a separate lookup, and no checksum performs it.

### Is a 24-word phrase stronger than 12?

24 words encode 256 bits of entropy, against 128 for 12. Both are far beyond guessing, so the choice comes down to the length your wallet expects and how many words you want to copy correctly.

### What is special about the last word?

For 12 words, the final word splits into 7 entropy bits and 4 checksum bits. Fix the first 11 words and only 128 of the 2048 possible last words validate, roughly 1 in 16. The other 127 valid last words are not spare keys: each one yields a different phrase with different entropy and a different wallet.

### Can I check a phrase with an online validator?

Only a test phrase. The all-zero vector in this guide is published and carries no secret, which makes it the kind of input an online validator should see. A live phrase belongs in a wallet you trust, not in a form you found by searching.

## Related guides

- [How to verify a browser BIP39 seed phrase generator](README.md): a seven-check runtime verification you can run before trusting a generator with a phrase.
- [Seed phrase threat models](seed-phrase-threat-models.md): matching each generation method to the threat it actually closes.
- [Seed phrase generator with balance: anatomy of a scam](seed-phrase-balance-scam-anatomy.md): why a "funded phrase" is a trap, and the first hour after a paste.
- [Anatomy of a minimal open-source BIP39 tool](open-source-bip39-tool-anatomy.md): the code surface of a static BIP-39 tool and what it refuses to do.

Run the snippet, hash the wordlist, and try any validator with the public all-zero phrase before you trust it with a real one. When a real phrase fails to validate, a swapped or substituted word is the first thing to check. Fix that on paper first, and never hand a live phrase to a page you found by searching.
