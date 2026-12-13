<p align="center"><img src="assets/banner.jpg" alt="Frostkey: a frozen key inside an ice lattice"></p>

Post-quantum keys for Robinhood Chain. Every wallet that has sent a transaction has already published its public key; Frostkey starts with the keys.

[frostkey.org](https://frostkey.org) · [Code](https://github.com/frostkeyhq/frostkey) · [npm frostkey-cli](https://www.npmjs.com/package/frostkey-cli) · [GitHub Packages](https://github.com/frostkeyhq/frostkey/pkgs/npm/frostkey-cli)

| Tool | What it does | What it never does |
|---|---|---|
| Vault | 24-word BIP-39 phrase (+ optional 25th word for a decoy vault) → ML-DSA-65 signing key and SLH-DSA-128s recovery key, NIST FIPS 204 / 205 | Send your phrase or keys anywhere. They live in the browser tab and are zeroed on wipe |
| Decoder | Turns raw calldata into a human-readable intent and flags unlimited approvals, NFT drainers, zero-slippage swaps and foreign recipients | Touch the network |
| Scanner | Checks whether an address's public key is already on-chain: Robinhood Chain, Ethereum, Base, Arbitrum and Bitcoin | Store the addresses you scan |
| Verifier | `frostkey verify` recomputes a signed intent's digest and checks its ML-DSA-65 signature | Trust the file it is given |

**Where it stands**

- Web app live at frostkey.org: real key derivation, signing, decoding and a live scanner
- CLI: `npx frostkey-cli scan <address>` on npm, also on GitHub Packages as `@frostkeyhq/frostkey-cli`: `scan`, `decode`, `verify`, `keygen`, `derive` (8 tests, including the official BIP-39 vector)
- Next: the vault contract on Robinhood Chain (key rotation, SLH-DSA recovery, duress lockdown)
- Phase 01 engine internally audited. The vault contract is not deployed yet, so signed intents can't be executed on-chain. Nothing here is investment advice

**Logo**

| File | |
|---|---|
| [frostkey-logo.png](logo/frostkey-logo.png) | 1000×1000, navy |
| [frostkey-mark-white.png](logo/frostkey-mark-white.png) | 1024×1024, transparent |
| [frostkey-mark-black.png](logo/frostkey-mark-black.png) | 1024×1024, transparent |
| [frostkey-mark.svg](logo/frostkey-mark.svg) | vector |
