<p align="center"><img src="assets/banner.jpg" alt="Frostkey: a frozen key inside an ice lattice"></p>

Post-quantum keys for Robinhood Chain. Every wallet that has sent a transaction has already published its public key; Frostkey starts with the keys.

[frostkey.org](https://frostkey.org) · [X @frostkeyvault](https://x.com/frostkeyvault) · [Code](https://github.com/frostkeyhq/frostkey) · [npm frostkey-cli](https://www.npmjs.com/package/frostkey-cli) · [GitHub Packages](https://github.com/frostkeyhq/frostkey/pkgs/npm/frostkey-cli)

| Tool | What it does | What it never does |
|---|---|---|
| Vault | 24-word BIP-39 phrase (+ optional 25th word for a decoy vault) → ML-DSA-65 signing key and SLH-DSA-128s recovery key, NIST FIPS 204 / 205 | Send your phrase or keys anywhere. They live in the browser tab and are zeroed on wipe |
| Decoder | Turns raw calldata into a human-readable intent and flags unlimited approvals, NFT drainers, zero-slippage swaps and foreign recipients | Touch the network |
| Scanner | Checks whether an address's public key is already on-chain: Robinhood Chain, Ethereum, Base, Arbitrum and Bitcoin | Store the addresses you scan |
| Verifier | `frostkey verify` recomputes a signed intent's digest and checks its ML-DSA-65 signature | Trust the file it is given |

**Where it stands**

- Vault contract live on Robinhood Chain mainnet, source verified on Sourcify (exact match): factory [`0x37B122dC60C548da2B06224E65897C14833B1219`](https://repo.sourcify.dev/4663/0x37B122dC60C548da2B06224E65897C14833B1219). Only an ML-DSA-65 signature moves funds; no owner, no admin, no upgrade
- First mainnet withdrawal authorized by an ML-DSA-65 signature and checked on chain: [`0x1a67…fa73`](https://robinhoodchain.blockscout.com/tx/0x1a6735f87f6bb2bc4b360ce56013b7c0c8e97b6e09b87c9d0859683f2e6bfa73). Everything read live as JSON: [frostkey.org/api/vault](https://frostkey.org/api/vault)
- $FROST is live on Robinhood Chain: [`0xf3eC046cB7AbBf109762B2f87D502548998eA428`](https://robinhoodchain.blockscout.com/token/0xf3eC046cB7AbBf109762B2f87D502548998eA428). Signature self-test against the deployed contracts: [frostkey.org/api/selftest](https://frostkey.org/api/selftest)
- Web app at [frostkey.org/app](https://frostkey.org/app): key derivation, signing, your own vault, decoder and a live scanner
- CLI: `npx frostkey-cli scan <address>` on npm, also on GitHub Packages as `@frostkeyhq/frostkey-cli`: `scan`, `decode`, `verify`, `keygen`, `derive` (16 tests, including the official BIP-39 vector)
- Internal review with [reproducible checks](https://github.com/frostkeyhq/frostkey/blob/main/AUDIT.md), not independently audited: start with small amounts. Nothing here is investment advice

**Logo**

| File | |
|---|---|
| [frostkey-logo.png](logo/frostkey-logo.png) | 1000×1000, navy |
| [frostkey-mark-white.png](logo/frostkey-mark-white.png) | 1024×1024, transparent |
| [frostkey-mark-black.png](logo/frostkey-mark-black.png) | 1024×1024, transparent |
| [frostkey-mark.svg](logo/frostkey-mark.svg) | vector |
