# Is My Seed Phrase Safe?

**A small web page that teaches crypto beginners one rule: never type your seed phrase into a website.** A seed phrase is the list of 12 or 24 words that can restore a crypto wallet. Anyone who has it can take everything in the wallet.

> **Never type a real seed phrase into this page, or any other website.** This project can't check a seed phrase. Nothing online safely can.

**Status:** the page isn't online right now, and there's no official web address for it. If you find a site using this name, don't trust it.

## How it works

The page is made to look like a "seed phrase checker", the kind of page scammers use. When someone starts to type or paste, it clears the box within about a second and shows a warning that explains the scam and what to do instead.

It's for teachers, wallet makers, and anyone who explains crypto safety. Use it as a demo with made-up words, never real ones.

## Did you already enter your seed phrase somewhere?

Treat it as stolen, and act now:

1. On a device you trust, create a **new** wallet with a **new** seed phrase. A new account under the old phrase isn't safe.
2. Move everything from the old wallet to the new one, starting with what's worth most.
3. Never use the old phrase again.

Be careful with anyone who offers to recover your money or asks for your phrase. Get help only from your wallet maker's own site.

## The one time you do use it

You need your seed phrase to restore your own wallet, on your hardware wallet or in the wallet's official app. Fake wallet apps exist, so type the wallet maker's web address yourself and get the app from there, not from an ad, a search result, or a message. Support staff, websites, and people who message you never need it.

Learn more from the wallet makers: [Ledger](https://support.ledger.com/article/how-to-protect-your-secret-recovery-phrase-from-natural-disasters), [MetaMask](https://support.metamask.com/start/user-guide-secret-recovery-phrase-password-and-private-keys/), and [Trezor](https://trezor.io/support).

## Try it on your computer

There's nothing to install:

```sh
git clone https://github.com/banana-intelligence-dot-ai/IsMySeedPhraseSafe
cd IsMySeedPhraseSafe
```

Open `index.html` in your browser and type a made-up word, such as `banana`, in the box. You should see the warning.

The page has no tracking, and its code never sends or saves what you type. You can read all of it in [`script.js`](script.js).

## Contribute

Found a mistake in the advice? Please [open an issue](https://github.com/banana-intelligence-dot-ai/IsMySeedPhraseSafe/issues). Never include a real seed phrase. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE). Made by [Banana Intelligence](https://bananaintelligence.ai).
