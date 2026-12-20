# Seed phrase threat models: browser generator vs hardware wallet vs air-gapped ceremony

Three people end up with the same twelve BIP-39 words: one generated in a browser tab on [YSeed](https://yseed.app/), one shown on a hardware wallet screen, one produced by an air-gapped machine with its network interfaces off. The words are identical. The threat models are not. Each method removes a different set of ways the phrase can be captured, and each one leaves something open.

A generation method is only as strong as the threats it closes. Choose by what you are defending against, not by the ceremony.

## Four ways to generate a seed phrase

Every method in this comparison ends with the same BIP-39 words. The standard takes 128 to 256 bits of entropy, appends a checksum of the first ENT/32 bits of SHA-256, splits the result into 11-bit groups, and maps each group to a wordlist, producing 12, 15, 18, 21, or 24 words ([BIP-39 specification](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki)). Where that computation runs, and who can watch it run, is what separates the methods.

- **Browser generator (online).** A web page generates the phrase inside the browser tab. On YSeed, generation happens in the browser, the page is a static browser app with no seed phrase backend, and generation can run without a network connection once the tool and its assets are loaded or cached. The phrase appears on a general-purpose screen.
- **Offline browser ceremony.** Load the tool from a trusted origin, disconnect the network, generate locally, put the phrase on paper or metal, validate only test phrases online, then clear the screen and close the tab ([the offline generation checklist](https://yseed.app/security/generate-seed-phrase-offline/)). The phrase still appears on the same general-purpose screen; offline mode does not remove the rest of the machine.
- **Air-gapped ceremony.** The same idea with stricter isolation: a device or profile set aside for the purpose — a dedicated device is the stronger form, since a browser profile alone separates browser state, not the hardware or its network stack — network access kept off for the whole session, and every path that could carry the phrase under control ([the air-gapped ceremony checklist](https://yseed.app/security/air-gapped-seed-phrase-ceremony/)). It adds a private screen with cameras, screen sharing, and cloud notes out of the picture, and a clipboard cleared if it was used.
- **Hardware wallet.** A dedicated device generates and protects the wallet secret inside its own hardware. YSeed's comparison page describes a hardware wallet as a device built to create and guard wallet secrets, with keys kept away from ordinary computer software ([browser generator vs hardware wallet](https://yseed.app/security/browser-generator-vs-hardware-wallet/)).

Dice, coins, and cards are an entropy source rather than a separate place to generate. A tool can turn each roll, flip, or draw into a BIP-39 index: 11 bits go into every provisional word, and the last word's checksum is fixed offline ([Blockstream's offline recovery phrase guide](https://help.blockstream.com/generate-recovery-phrase-offline)). Entropy quality depends on the physical source, so choose dice, coins, or cards you trust to be fair and unbiased, inspect them for signs of wear or manufacturing defects, and reshuffle the deck between draws.

## The threat matrix: what each method closes

Seven threats, four methods. Each cell is scored on what the method does by design or by a standard step in its own checklist:

- **Closed**: the method removes the path.
- **Reduced**: the method narrows the path, and the path still exists.
- **Open**: the method adds no protection against this threat.

![Threat matrix: seven threats across browser generator, offline browser ceremony, air-gapped ceremony, and hardware wallet, each scored closed, reduced, or open](assets/threat-model-matrix.svg)

**Malicious browser extension.** Every browser-based method runs inside a page that an extension can watch. Offline mode does not remove malicious browser extensions, and the air-gap page lists the same limit. A hardware wallet generates inside a dedicated device that keeps keys away from ordinary computer software, so the extension has no page to watch; that closes the path for hardware only.

**Screen capture, camera, screen sharing.** The phrase is displayed in every method, including on the hardware wallet's own screen. The offline checklist asks for a private setting with screen sharing and cloud notes kept out. The air-gap version adds a private screen and takes cameras, screen sharing, and cloud-synced notes out of the setup. Those steps reduce the exposure, and none of them removes a camera from the room. On hardware, the phrase sits on the device's own screen rather than a shared computer display, which narrows the screen-sharing path but still leaves the room and its cameras; that cell is Reduced.

**Clipboard logging or sync.** A phrase that passes through the clipboard can linger in clipboard history, sync to other devices, or be harvested by other apps and malware, so real wallet phrases should be written down by hand rather than copied. The air-gap checklist adds a step to clear the clipboard if it was used. A hardware wallet shows the phrase on its own screen, so the computer clipboard is never part of the flow; that closes the path for hardware.

**Compromised operating system.** Going offline does not make a compromised device clean. An air-gapped ceremony sets aside a dedicated device or profile — the dedicated device is the stronger isolation, since a profile on an everyday machine leaves the rest of that machine in play — and keeps it off the network for the whole session, which limits what can reach it but does not remove malware already present. A hardware wallet creates and holds the key inside its own device, so the computer is left out of the generation step altogether. Even there the path narrows rather than closes: firmware, display, and backup remain things you trust rather than verify.

**Fake or wrong website.** A browser-based method depends on the page that was loaded, and a hostile page can just as easily run from a local copy. The air-gap checklist answers this with a rule rather than a technical control: open the tool from the domain you meant to use before cutting the network. A hardware wallet creates the phrase on the device with no website in the loop, which closes the path for hardware.

**Weak randomness.** Every method inherits randomness from somewhere, so this row is Reduced everywhere and Closed nowhere. Browser methods draw on the browser's built-in random source; the Web Crypto `Crypto.getRandomValues()` method returns cryptographically strong random values from a pseudo-random generator seeded with enough entropy ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Crypto/getRandomValues)). A dedicated cryptographic API narrows the chance of a hand-rolled or biased source, but the result still depends on the browser and the platform seeding it properly.

Hardware wallets use a true random number generator smoothed by a deterministic random bit generator, and Ledger documents a TRNG built into its Secure Element ([Ledger developer documentation](https://developers.ledger.com/docs/device-app/explanation/psd/masterseed)). The source is physical noise rather than a seeded algorithm, yet the chip is still a component you trust rather than verify. Weak entropy makes keys predictable ([Trezor](https://trezor.io/guides/trezor-devices/trezor-fundamentals/what-is-entropy-and-how-does-trezor-generate-your-wallet)).

**Bad backup.** Generation ends before storage starts. A photo of the phrase, a plain copy kept in an online service, and a note that syncs to the cloud are common backup failures, and even a metal backup that survives a fire may not be retrievable ([Jameson Lopp](https://blog.lopp.net/how-to-back-up-a-seed-phrase/)). Both checklists call for a paper or metal backup, and the air-gap checklist adds keeping backups apart from devices and cloud accounts, which is why those two columns read Reduced. A hardware wallet changes where the phrase is generated, not how well you store it, so its cell stays Open.

## How a hardware wallet generates a seed phrase

Hardware wallet seed generation follows a short chain. Keycard describes three stages: a True Random Number Generator (TRNG) collects physical entropy, a Deterministic Random Bit Generator (DRBG) smooths it, and the result is mapped to BIP-39 recovery words ([Keycard on random number generation](https://docs.keycard.tech/en/blog/random-number-generation-in-hardware-wallets-how-your-seed-is-really-made)). The same article puts 12 words at 128 bits of entropy and 24 words at 256 bits, and it points to where the secret lives: the wallet is that first batch of randomness.

Ledger publishes the chain with numbers. Its documentation says the device draws 256 random bits from the TRNG built into the Secure Element, appends the top 8 bits of the SHA-256 digest of those bits (264 bits in total), and produces a 24-word BIP-39 mnemonic on the device. The BIP-39 seed is then derived with PBKDF2-HMAC-SHA512.

Trezor states that weak entropy makes keys predictable, and says it combines several hardware and software entropy sources when it creates a wallet.

None of this makes the device a trust-free box. The secret is generated and held inside hardware built to keep it away from ordinary computer software, but the entropy source, the firmware, and the paper backup remain part of your threat model.

## What an air-gapped ceremony adds, and what it does not

A plain offline session is often just a normal computer with its connection cut for a few minutes. The air-gapped version is stricter: a device or profile reserved for the ceremony — the device is the stronger form; a profile on a shared machine is software separation only — network interfaces kept unavailable for the entire session, and every route that could move the phrase in or out accounted for.

The checklist is a short sequence of steps. Open the tool from the domain you meant to use while the machine is still online, then cut network access if your threat model calls for it. Work at a private screen with cameras out of the picture and screen sharing and cloud notes turned off. Create the phrase on the machine itself and put it on paper or metal. Check structure only, wipe the interface, and clear the clipboard if you used it. Keep the finished backup apart from devices and cloud accounts.

Four failure modes are worth planning for:

- **Wrong site.** The tool has to come from the domain you intended to open, and a fake page can run from a local copy just as well.
- **Compromised device.** Going offline does not clear malware or a browser extension that is already installed on the machine.
- **Bad backup.** Paper burns, photos sync, and metal backups go missing.
- **Clipboard trail.** Whatever was copied can stay in clipboard history after the ceremony unless you clear it on purpose.

YSeed's air-gap page is explicit about the limits. Air-gapping reduces network exposure, yet malware, bad randomness, cameras, malicious extensions, and unsafe backups all remain. The page also answers the beginner question plainly: an air-gapped browser ceremony is usually not the right first step for real funds, and beginners with meaningful funds are normally better off with a reputable hardware wallet.

If the air-gapped setup is a dedicated signing device, the data path changes too. Such a wallet hands data across with QR codes or an SD card rather than a live USB link, which takes a whole category of USB-protocol attacks off the table. What it does not change is where the key lives: still a digital object in silicon ([Frozen Security](https://frozensecurity.com/blog/air-gapped-vs-usb-hardware-wallet/)).

## When the browser generator is the right tool

YSeed's own comparison page states where the tool fits: useful for learning and for offline workflows you control, but not a replacement for dedicated hardware. Asked whether YSeed is safer than a hardware wallet, its FAQ answers with a single word: no. The page recommends a hardware wallet once meaningful funds are involved, unless something specific argues against it.

A browser generator remains the right tool for learning, demos, test wallets, and advanced offline workflows run by someone who controls both the device and the threat model. YSeed keeps the whole flow inside the page with no seed phrase backend, and sums up its working model in one line: "Generate, verify, write down, wipe. Nothing leaves this device." Validation on the site proves BIP39 structure only: word count, English wordlist membership, and checksum, so test phrases are the only phrases that belong in an online validator; real recovery phrases stay offline.

## When a hardware wallet is the right tool

YSeed's recommendation is direct: once meaningful funds are at stake, choose a hardware wallet unless something specific argues against it. For real funds, hardware is usually the safer choice because the secret is created and kept inside a dedicated device, while a browser generator fits learning, test wallets, and offline ceremonies you control.

For beginners, the air-gap page is just as direct: someone new to this with real funds is normally better off with a reputable hardware wallet.

A hardware wallet does not fix the rest of the list. The backup is still paper or metal you have to store well, a fake page can still try to collect the phrase later, and the device's random source, firmware, and display remain things you trust rather than verify.

## What no method fixes

- **Weak randomness.** Weak entropy makes keys predictable. In the hardware chain, the first draw of randomness is the wallet.
- **A compromised device or extension.** Going offline does not clear a compromised device or a malicious browser extension, and an air gap does not fix malware, malicious extensions, or cameras.
- **A bad backup.** Photos, plain copies in online services, and cloud-synced notes are common ways a phrase leaks or disappears, and even a fire-resistant metal backup may not be retrievable when you need it. Backups burn, sync, and go missing.
- **The phrase itself.** BIP-39 turns the same 128 to 256 bits of entropy into the same 12 to 24 words in every method. Whoever has the words has the wallet, so the method only decides how many chances someone gets to see them before you write them down.

## A decision rule for your own threat model

Work down from the first line that matches your situation.

1. **Learning, demos, and test wallets.** A browser generator is the right tool. Use it to learn, to try demo or test wallets, and for offline workflows you control; it does not replace dedicated hardware. Validate structure freely, and keep real phrases out of online validators.
2. **Meaningful funds, ordinary threat model.** A hardware wallet. Once real funds are involved, it is the default unless something specific argues against it. It creates and stores the secret in a dedicated device kept apart from ordinary computer software.
3. **A specific threat model that justifies more process.** An air-gapped ceremony, dice, coins, or cards as the entropy source, or both. This branch only pays off if you can verify every step, and it still leaves malware, bad randomness, cameras, malicious extensions, and unsafe backups in play.
4. **Every branch.** Put the phrase on paper or metal, store it separately from devices and cloud accounts, and keep it out of photos, online services, and cloud-synced notes.

## FAQ

### Is a browser generator safe for real funds?

No. The phrase appears on a general-purpose screen in a page that extensions and other software can watch, and nothing in the browser isolates it the way a dedicated device isolates a key. Keep a browser generator for learning, demos, test wallets, and offline ceremonies you control. For real funds, YSeed's own comparison page points to a hardware wallet unless something specific argues against it.

### Does air-gapping make a seed phrase safe?

No. It reduces network exposure and narrows a few capture paths, and that is the whole of it. Malware already on the machine, a weak random source, a camera in the room, a malicious extension, and a poorly stored backup all survive the ceremony.

### What does offline generation not protect against?

A compromised device, a malicious browser extension, a screen camera, a bad printer, a clipboard logger, and a fake website. Going offline cuts network exposure, but it is no substitute for device hygiene or for a hardware wallet.

### Where does a hardware wallet get its randomness?

From a hardware random source: a TRNG gathers physical entropy and a DRBG smooths it before the bits are mapped to BIP-39 words. Ledger documents 256 random bits from a TRNG in its Secure Element plus 8 checksum bits for a 24-word phrase, and Trezor says it draws on several hardware and software entropy sources.

### Can I make a seed phrase with dice instead?

Yes. Rolls, flips, or draws map onto BIP-39 word indices: 11 bits per provisional word, with the final word's checksum corrected offline. Choose dice, coins, or cards you trust to be fair and unbiased, inspect them for signs of wear or manufacturing defects, and reshuffle the deck between draws. Dice changes the source of randomness, not the backup or the device risk.

## Related guides

- [How to verify a browser BIP39 seed phrase generator](README.md): seven runtime checks to run before trusting a browser tool with a phrase.
- [BIP39 checksum and the 2048-word list](bip39-checksum-and-wordlist.md): what validation proves, what it ignores, and how the checksum is computed.
- [Seed phrase generator with balance: anatomy of a scam](seed-phrase-balance-scam-anatomy.md): why a "funded phrase" is a trap, and the first hour after a paste.
- [Anatomy of a minimal open-source BIP39 tool](open-source-bip39-tool-anatomy.md): the code surface of a static BIP-39 tool and what it refuses to do.

Generate for the stake you actually hold, not for the ceremony you saw online. If the phrase is for learning or a test wallet, a browser generator is enough. If it is for real funds, use a hardware wallet unless something specific argues against it, and write the backup as if the device will not be there tomorrow.
