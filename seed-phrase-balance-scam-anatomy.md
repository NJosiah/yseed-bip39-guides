# Seed phrase generator with balance: anatomy of a funded-wallet scam

Search for a seed phrase generator with balance and you will find pages offering the impossible: a twelve-word phrase with money already in it, or a checker that reads a balance from the words. None of them can do what the label says. This [YSeed](https://yseed.app/) guide takes the promise apart: why BIP-39 words cannot hold a balance, how the funnel works, and what to do in the first hour if you already pasted a phrase.

A balance is chain history, not a property of the phrase. A generator cannot hand you someone else's funded wallet, and a checker cannot read a balance from words alone. A page that promises either one is not a useful tool with a flaw; it is a trap with an interface.

If you came here after typing a real recovery phrase into a website, read this first: assume the phrase is exposed and the wallet is compromised. Follow [what to do after pasting a phrase](https://yseed.app/security/what-to-do-if-you-entered-seed-phrase/) before anything else, then come back for the mechanics. If you have not pasted anything yet, close that page and keep reading.

## Why a BIP-39 phrase cannot carry a balance

The [BIP-39 specification](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki) defines a short, fixed pipeline. It starts with ENT bits of entropy, where ENT is 128, 160, 192, 224, or 256. It hashes those bits with SHA-256, takes the first ENT/32 bits of the digest as a checksum, appends them, cuts the combined bit string into 11-bit chunks, and turns each chunk into one word from a 2,048-word list. Twelve words carry 128 bits of entropy; 24 carry 256. An optional passphrase can be mixed in later, when the seed is derived.

Nowhere in that pipeline is there a wallet, an address, or an amount. **BIP39 has no balance field.** The words encode entropy and a checksum; whatever a wallet displays beside them was fetched from chain data after the wallet derived keys from the phrase. A balance belongs to the addresses a phrase can control, and those addresses only matter once someone sends coins to them.

The number of possible phrases is not something a page can search. A 12-word phrase spans 2^128 possibilities and a 24-word phrase spans 2^256; [Ryder's analysis of funded-phrase generators](https://ryder.id/blogs/post/seed-phrase-generator-with-balance-is-a-scam-heres-whats-going-on-behind-that-search) puts the 12-word space at "roughly 340 undecillion possible seeds." Even a planet-sized fleet of computers testing a trillion phrases a second would need more time than the universe has existed to land on a funded wallet by chance. That is why these pages do not guess. They ask.

### What a balance check actually needs

A seed phrase checker with balance pretends to be a new tool; checking a balance is an ordinary wallet task, and it never requires a website to hold the phrase. A wallet can derive addresses locally from the phrase and then query the network for what each address holds. A lighter option is a watch-only view built from an address or a public key you choose to share, which can see incoming funds without spending authority. Either way the network sees addresses, not the master secret; the recovery phrase is the input that recreates the wallet, not the input a balance asks for. A page that demands the whole phrase before showing a number is not checking a balance. It is collecting the key.

## The scam funnel

The pages that promise a funded phrase are not a product category with a few bad apples. They are one funnel wearing many skins. YSeed's own write-up documents [the balance-check scam pattern](https://yseed.app/security/seed-phrase-generator-with-balance-scam/) as five stages, and the same arc shows up across the third-party analyses of this scam.

![Five-stage funded-phrase scam funnel: search bait, the ask, the performance, capture, and drain, six capture variants, and the BIP-39 chain of entropy, checksum, and words that has no balance field](assets/balance-scam-funnel.svg)

**Stage 1: search bait.** The page exists to be found by queries like the one that led you here, plus matching video titles, chat drops, and social posts about free money. It does not need to work, because it is not selling a working tool; it is selecting for people who want the promise to be true badly enough to try.

**Stage 2: the ask.** Every version arrives at the same request: type, paste, or import a recovery phrase. Sometimes the page offers a phrase of its own; sometimes it asks for yours. Either way, a secret moves from your side of the screen to its side.

**Stage 3: the performance.** Once the words are in, the page puts on a show. A number appears with more zeros than you expected, a progress bar crawls toward a result, an extension is suggested, or a support chat opens to "help." [kwiq.app's breakdown of the fake balance](https://kwiq.app/blog/bitcoin-wallet-phrase-generator-with-balance) describes the number for what it is: "The balance is just text drawn by the page or app. It has no link to the blockchain." A tool that could really locate funded phrases would have no reason to share them; its makers would keep the coins. The only way the business makes sense is if the product is you.

**Stage 4: capture.** In the browser version, the phrase you typed has already left. In the install version, a clipboard watcher or an address swapper stays behind on your machine. In the fee version, a payment is the capture.

**Stage 5: drain.** Whoever holds the words can open the same wallet in their own app and transfer whatever it holds. Nothing on the chain asks for permission; the signature is indistinguishable from yours.

Ryder's write-up sums up who the tool is built for: "The tool isn't built to find funded wallets. The tool is built to find you."

## What the funnel wants from you

Strip the interface away and the funnel asks for one of two things: the phrase you already trust, or a payment from someone willing to believe a made-up number. Most variants bundle them.

- **Your existing phrase.** The most direct version makes the phrase the price of a check. You paste the recovery phrase for a wallet that holds real funds, the page shows a balance, and by then the words have already left. A checker built to serve you would not need your master secret to count what an address holds.
- **A phrase the operator owns.** Other pages hand you a genuine phrase, often a freshly generated one, and show a large balance next to it. The phrase is real; the operator holds a copy. Any coin you send to make the "withdrawal" work arrives in a wallet that is already theirs.
- **A fee for a fake balance.** The number stays on screen long enough for the page to explain that a gas, verification, or release payment is needed first. [Bitcoinsafe's guide to online generators](https://www.bitcoinsafe.com/en/guides/never-use-online-seed-phrase-generator) describes the usual endings: invented balances, tokens that cannot be sold, and a fee deposit swept as soon as it lands. The first fee is the product; the balance is never meant to be withdrawn.
- **A publicly posted honeypot.** A phrase left in a comment, a chat message, or a forum post with a screenshot of a large USDT balance attached. [tronsec's TRON honeypot write-up](https://tronsec.io/academy/tron-seed-phrase-honeypot-scam/) calls this "bait, not a mistake": the poster keeps the key, and automated scripts watch the wallet around the clock. Any TRX sent to activate or release the balance only adds to the poster's take. The rule holds for every phrase that came from outside your own backup: never import it. Restoring the backup you wrote down yourself, inside the wallet app you chose, is the one legitimate place to type those words.
- **A free reward.** The [FBI alert I-060325-PSA](https://www.fbi.gov/investigate/cyber/alerts/2025/cybercriminals-defraud-hedera-hashgraph-network-non-custodial-wallet-users-through-nonfungible-token-airdrops-disguised-as-free-rewards), dated June 3, 2025, describes airdrops and free-reward claims that connect a wallet and then request login or security details, seed phrases included. A reward that asks for the key to your wallet is not a reward.
- **A download, a team, or a repository.** Some pages push an app that watches the clipboard or swaps the address you meant to copy; some recruit you to share the tool, pay an entry fee, or bring friends. The same con now wears an open-source costume: a public GitHub repository can advertise a Windows generator and batch balance checker that takes N mnemonics or xpubs and launches from a one-line PowerShell command copied from its landing page. A code tab is not an audit, and a checker that wants every seed you own is a collector.
- **An operator-controlled wallet.** Some tools generate a working phrase, show it to you, and keep watching the address it controls. If you fund that address, the attacker drains it at once, since they made the phrase and hold the key. There is no bug to exploit; the coins were sent to a wallet that was never yours.

## Six red flags

No single tell catches every version, but these six cover the family. One is enough to close the tab.

- **Money that is already there.** A promise of a phrase with funds, a tool that locates forgotten wallets, or a balance that appears before any address exists. BIP-39 cannot encode a balance, so no legitimate page promises one.
- **Your existing phrase as input.** A public site asking for a recovery phrase you already own is asking for the master key to a wallet it did not create. A wallet app asks for the phrase only when you restore your own backup inside it; exchanges, support desks, airdrop pages, and verification sites never need it.
- **A balance shown only after a paste.** If the number needs your words first, the words are the product.
- **A detour.** An extension, a download, a chat window, a screen share, or a command line pasted from a page. Each one moves the session somewhere the page could not reach on its own.
- **Discovery that is too neat.** Invented balances, a "live feed" of newly found wallets, a perfect hit on the first try. A page that always finds money has found a way to keep you watching.
- **No stated limits.** A trustworthy BIP-39 tool says what it refuses to do: it will not query a balance, export a private key, or send a phrase to a server. A page with no refusal boundary has no boundary at all.

## If you already pasted a phrase

Suspicion is a good enough reason to act. Waiting for hard proof that someone copied the words, or for an unauthorized transfer to appear, only gives an attacker more time. A recovery phrase is not a password that can be replaced; once it is out, the only safe assumption is that the wallet it opens belongs to whoever saw it.

The first rule is to stop sharing. Do not paste the same words into another checker to see whether they were stolen, do not forward them to a support chat, and do not upload a screenshot of the backup. Every additional copy creates another place the phrase can leak from.

Then work through this sequence in order, on a clean device:

1. **Leave the page.** Close the tab, decline any wallet prompt it raised, and approve nothing from that session.
2. **Get to a clean device.** A hardware wallet is best; otherwise use a computer or phone you have reason to trust and that played no part in the paste.
3. **Start a new wallet.** Build a fresh phrase on a clean device and record the backup offline. Never reuse the exposed words. [OKX's help page for a leaked seed](https://www.okx.com/en-us/help/new-stolen-assets-or-seed-phrase-leaked) tells readers to set up a fresh wallet on a second trusted device and to act before an unauthorized transfer appears.
4. **Move what remains.** Send the balance from the compromised wallet into the new one, starting with the assets most likely to be swept first. If a transfer is already in progress, protect what is left before you gather evidence.
5. **Revoke approvals.** Review and revoke token approvals and allowances from a clean connection. Any EVM account can hold an ERC-20 allowance, not only a smart-contract wallet, and whoever has the exposed phrase can use one. That step limits what an existing approval can still move; it does not make the phrase safe again.
6. **Retire the old phrase and its backup.** Mark it as unsafe, remove any copy that syncs to a cloud account, and never use it again. The same Bitcoinsafe guide adds a rule for phrases created by an online generator: replace the wallet instead of trying to make the phrase safer.

Restoring the exposed words on a different device changes nothing. It recreates the same wallet, with the same key in the same attacker's hands.

## What no longer helps

The first hour after a leak is full of actions that feel like progress and change nothing about who holds the key.

- **Password changes, browser cleanup, deleted screenshots, a closed tab.** None of it makes an exposed phrase safe again. The words did their work the moment they left your hands.
- **Treating the phrase like a password.** There is no reset, rotation, or revocation for a recovery phrase. The person holding the words is the wallet's owner as far as the network is concerned, and no help desk can lock it.
- **Disconnecting a site.** As OKX's help page warns, changing a password, deleting the wallet, or revoking approvals does not invalidate a key that is already exposed, and disconnecting a site does not revoke the approvals you granted it onchain. Revocation is a separate action, usually a transaction of its own.
- **Waiting for a reversal.** Onchain transactions cannot be reversed. Kraken's help page states the limit from the exchange side: "Kraken cannot freeze a seed phrase wallet or retrieve assets sent to another address" ([Kraken](https://support.kraken.com/ca/articles/my-kraken-wallet-has-been-compromised)). A blockchain trace can chart where the coins went for a police report or an exchange's compliance review, but tracing does not pull them back.
- **A promise of recovery.** Anyone who offers to get the funds back in exchange for the seed is asking for the same secret a second time. Incident responders repeat the same warning: a stranger who promises to win your money back should never receive those words.

[revoke.cash on seed phrase compromise](https://revoke.cash/learn/security/seed-phrase-compromise) states the limit without softening it: "Once your seed phrase is compromised, there is no undo button. No reset switch. No revoking." The same write-up lists the signs that a phrase is already being used against you: tokens disappearing across several chains, a wallet emptied within seconds of receiving funds, and more than one address tied to the seed affected. It also gives the rule that prevents most of this in one sentence: "No real service will ever ask for your seed phrase - if a site requests it, it's a scam."

## Why the imported wallet still shows zero

One more loop deserves its own section, because it sends people back to the scam pages. A phrase is imported into a wallet app, the app accepts it, and the balance reads zero. Two very different problems produce that screen.

**The wallet rejects the phrase.** An unknown word, the wrong word count, or a failed checksum. Nothing is lost here; a word was copied, swapped, or transcribed wrong, or the phrase belongs to a different standard. Fix it on paper first and verify it offline, not in another website.

**The wallet accepts it but shows nothing.** The phrase is structurally valid and the funds are recorded elsewhere. Most of the time the cause is a derivation setting, not a theft:

- **Address family.** The same seed produces four different families of Bitcoin addresses: legacy (BIP-44, `m/44'/0'/0'`, addresses starting with 1), wrapped SegWit (BIP-49, `m/49'/0'/0'`, starting with 3), native SegWit (BIP-84, `m/84'/0'/0'`, starting with bc1q), and Taproot (BIP-86, `m/86'/0'/0'`, starting with bc1p). A wallet set to the wrong family finds nothing. The prefix of an old receiving address tells you which family to choose.
- **The Ethereum path.** Many Ethereum wallets walk the address index at the end of the path: `m/44'/60'/0'/0/i`. Ledger Live flips the account field: `m/44'/60'/i'/0/0`. The two paths produce the same first address, so the difference tends to surface only at the second or third address.
- **A passphrase.** When a BIP-39 passphrase (the so-called 25th word) was used, it opens a separate wallet from the same seed. Forget it, or get a single character wrong, and the result is another valid wallet that happens to be empty, with no error shown.
- **The account index.** Funds held in the second account of the old wallet sit at `account' = 1`, not 0, and many wallets restore only the first account by default.
- **The gap limit.** After a stretch of empty addresses, most wallets stop looking; the usual cutoff is 20 in a row. If you once shared address #35 and addresses #15 through #34 were never used, the default search stops before it reaches yours.
- **Sync and network.** An unfinished sync can show zero or a partial balance, and the wrong network setting (testnet instead of mainnet, for example) shows the wrong addresses entirely.

[sspwallet's guide to zero balances after import](https://sspwallet.io/en/academy/how-to/imported-seed-balance-zero-derivation-paths-explained) walks through the derivation settings behind that screen. Every one of them is a local restore setting. None of them is solved by pasting the words into a site that promises a balance; that only adds another copy to the leak.

And if the phrase itself came from a generator with a balance, zero is not a puzzle. It was either a fresh phrase with invented numbers beside it or a phrase the operator already held. The balance never existed, so there is nothing to find.

## What a legitimate BIP39 tool does instead

A BIP-39 tool has a narrow, honest job: create a new recovery secret on the device in front of you, or check the structure of a phrase you already have. Everything past that line belongs in wallet software.

On YSeed, the browser page itself produces the phrase, no seed phrase backend exists behind it, and the working rule is to generate, verify, write down, and wipe, with nothing leaving the device. The boundary shows up as four refusals:

- No phrase is sent to a server, an account, or a lookup endpoint.
- No address is derived and no chain is queried from the phrase.
- No private key, xpub, derivation path, or address is shown.
- No generated phrase is written to browser storage, cookies, or the URL.

Validation follows the same boundary. A validator answers one question: do these words form a valid BIP-39 phrase? It checks word count, membership in the English word list, and the checksum. It does not derive an address, ask the network anything, or look up a balance. The same checks run in the browser, with no network or address lookup, in [the local BIP39 validator](https://yseed.app/bip39-validator/). Use it with demo or test phrases only; a real wallet phrase belongs offline, in an environment you control. And remember what a pass proves: the structure is valid. It does not mean a wallet exists or holds funds. A checksum catches typos, not scams.

If what you actually wanted was to see a balance, open your wallet app, or set up a read-only balance view from a public address you are happy to share. If you wanted a new wallet for real funds, the right next step is a hardware wallet, or an offline ceremony you control end to end. What no legitimate tool needs is a website that asks for the words.

## FAQ

### Can a generator produce a seed phrase for a wallet that already holds funds?

No. BIP-39 maps entropy and a checksum to words from a 2,048-word list, with no balance field in the format. A wallet becomes funded when someone sends coins to an address it controls, and that history lives on the chain. A page that sells the opposite idea is either drawing fake numbers or harvesting a phrase you already hold.

### Does a seed phrase contain a balance?

No. The words recreate the keys; the balance is a record the network keeps about the addresses those keys control. Validation can confirm the word count, the word list, and the checksum, and a valid result still says nothing about funds.

### What if I already entered my seed phrase on a website?

Treat the wallet as compromised and act from a clean device: stop sharing the phrase with anyone, create a new wallet with a fresh phrase, move the remaining funds, revoke approvals if the wallet uses them, and retire the old backup. Do not paste the phrase into another checker, and do not accept help from anyone who asks for the seed.

### Why does my restored wallet show zero balance?

Usually derivation settings. The same seed produces several address families (BIP-44, 49, 84, and 86 on Bitcoin), and Ethereum wallets disagree about the path after the first address. A missing passphrase, a different account index, a gap limit that stops scanning before your used addresses, or an unfinished sync will all show an empty wallet. If the phrase came from a page promising a balance, the balance was never real.

### What should I use to check a seed phrase instead?

For structure, a local validator with demo or test phrases only: count, word list, and checksum, with no network or address lookup. For a balance, your own wallet app or a read-only balance view from a public address you are happy to share. For a new wallet holding real funds, a hardware wallet.

### Can anyone recover funds after a seed phrase is leaked?

No one can reverse a transaction or pull coins back from the address they were sent to. A blockchain trace can help police or an exchange's compliance team follow the money; it does not restore it. Anyone who promises recovery in exchange for your seed phrase is asking for the same secret a second time.

## Related guides

- [How to verify a browser BIP39 seed phrase generator](README.md): the seven runtime checks that come before any browser tool earns a phrase.
- [BIP39 checksum and the 2048-word list](bip39-checksum-and-wordlist.md): the bit-level math behind the validation step, worked end to end.
- [Seed phrase threat models](seed-phrase-threat-models.md): what browser generators, offline ceremonies, air-gapped setups, and hardware wallets each close, and what stays open.
- [Anatomy of a minimal open-source BIP39 tool](open-source-bip39-tool-anatomy.md): how a small, refusal-first BIP-39 codebase is put together, and what it declines to do.

A funded phrase is a hook, and the funnel only works if you hand over something real. Close the page before you paste, keep your words out of every form you did not build, and if the words are already out, move to a clean device and generate a fresh wallet before anything else.
