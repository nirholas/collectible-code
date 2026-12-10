# Collectible Code

Collectible Code is a static browser tool that takes a code sketch pasted as text, wraps it in a SHA-256 hashed JSON envelope (the hash identifies that exact source), and shows whether the envelope fits the 4,096-byte Solana transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/collectible-code/. Everything runs in your browser: no server, no account, no analytics, no key custody.

The code is never run, parsed, sandboxed or previewed: it is stored as the string `content`, and `render: "svg-or-data-uri"` is a fixed label whatever you paste. The hash makes a change detectable, but the tool stores nothing and makes nothing immutable.

## What it does

1. You edit a text box. Any text. The default is a one-line sample sentence.
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`art`), a `createdAt` timestamp, `contentHash` (`sha256:` plus the SHA-256 of your trimmed input text, via Web Crypto), plus `render: "svg-or-data-uri"`, a fixed label (nothing is rendered or previewed), and `content`, your trimmed text included whole.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `collectible-code-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not execute or preview code, validate syntax, store or publish the source, sign, or send a transaction. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/collectible-code
cd collectible-code
npm test          # checks concept.json and app.js
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Collectible Code?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that stores pasted source text in a hashed JSON envelope and shows how the envelope sizes against Solana transaction v1.

### Is the source hash immutable?

The `contentHash` is `sha256:` plus the SHA-256 of your trimmed text, so any edit to the source gives a different hash. The tool does not store the hash or the code anywhere, though: the hash only works as a seal if you keep the downloaded JSON, or publish it yourself, and compare against it later.

### Does it run my sketch?

No. The code has no eval, iframe, worker or network call. The text is carried as-is in `content`, so JavaScript, GLSL, Processing or plain prose are handled identically.

### Is the output deterministic?

Only partly. The `contentHash` is, because it is the SHA-256 of your trimmed input text: the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

Free text. The whole trimmed text is stored as `content`; nothing is parsed.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/collectible-code&type=Date)](https://www.star-history.com/#nirholas/collectible-code&Date)

<!-- three.ws:growth -->
## Support the project

If collectible-code saves you time, **[star it on GitHub](https://github.com/nirholas/collectible-code)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=collectible-code%3A%20Wrap%20a%20code%20sketch%20in%20a%20SHA-256%20hashed%20JSON%20envelope%20and%20check%20it%20fits%20one%20Solana%20v1%20transaction&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcollectible-code) · [Share on Bluesky](https://bsky.app/intent/compose?text=collectible-code%3A%20Wrap%20a%20code%20sketch%20in%20a%20SHA-256%20hashed%20JSON%20envelope%20and%20check%20it%20fits%20one%20Solana%20v1%20transaction%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fcollectible-code) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcollectible-code) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcollectible-code&t=collectible-code%3A%20Wrap%20a%20code%20sketch%20in%20a%20SHA-256%20hashed%20JSON%20envelope%20and%20check%20it%20fits%20one%20Solana%20v1%20transaction) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fcollectible-code&title=collectible-code%3A%20Wrap%20a%20code%20sketch%20in%20a%20SHA-256%20hashed%20JSON%20envelope%20and%20check%20it%20fits%20one%20Solana%20v1%20transaction)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/collectible-code` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/collectible-code/issues) or [start a discussion](https://github.com/nirholas/collectible-code/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/collectible-code)](https://github.com/nirholas/collectible-code/graphs/contributors)

<!-- /three.ws:growth -->
