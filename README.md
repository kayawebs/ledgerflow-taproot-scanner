# Ledgerflow Taproot Scanner

Check your Bitcoin Taproot (`bc1p`) signing exposure from the Ledger old Bitcoin app issue — in your browser, read-only.

**Live tool:** paste a `bc1p` address, get a red / yellow / green risk level based on how many times that address has signed on-chain, plus a step-by-step migration checklist.

## Why

Ledger confirmed that signing Taproot transactions with an old Bitcoin app (< 2.6.0) could leak private-key material with every signature. After roughly 50 signatures from the same address, the key may be recoverable. Updating the app stops further leakage, but signatures already on-chain stay public — affected accounts should migrate to a new account (ideally Native SegWit, `bc1q`). Your seed phrase is not affected and does not need to be replaced.

## How it works

- Runs 100% in your browser. No backend, no tracking, your address is never stored or sent anywhere except to the public [mempool.space](https://mempool.space) API to read its public on-chain history.
- Counts sends and signed inputs for the address, then grades exposure: red (≥50 signed inputs), yellow (sent before), green (receive-only).
- Includes a self-check for other affected Ledger apps (Kaspa, Qtum, Acre, Babylon Vault, Core, Hashi, Solar).

## Important limits

- On-chain data cannot tell whether you used a Ledger device or which app version. This tool is an exposure counter, not a precise cryptographic verdict.
- **Never enter your seed phrase into any website or tool that claims to "check" it. That is always a scam.** This tool will never ask for it.

## Run locally

Open `index.html` in any browser, or serve the folder with any static host.

---

By [Ledgerflow](https://www.tiktok.com/@ledgerflow2) — Who made money on-chain, and how? We break it down, tx by tx.
