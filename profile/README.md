<p align="center">
  <a href="https://cointronix.com">
    <img src="https://cointronix.com/icon-512.png" alt="Cointronix" width="88" height="88" />
  </a>
</p>

<h1 align="center">Cointronix</h1>

<p align="center">
  <strong>The first swap, bridge and send with a built-in stablecoin blacklist check.</strong><br/>
  Both addresses are checked against issuer freeze records before you sign, and you see the result.<br/>
  <a href="https://cointronix.com">cointronix.com</a> · <a href="https://cointronix.com/api">Screened API</a> · <a href="https://cointronix.com/fees">What You Pay ($0 Cointronix fee)</a> · <a href="https://cointronix.com/receipts">Verify a Receipt</a>
</p>

---

## About Cointronix

**Cointronix** ([cointronix.com](https://cointronix.com)) is a **non-custodial stablecoin routing software interface** built for people who send stablecoins regularly and for business finance and treasury teams.

One mistake on a stablecoin transfer — sending to a frozen or blacklisted address, landing on the wrong chain with no gas, or copying a look-alike address — can cost the entire amount. Cointronix puts every check and every route on one screen before you sign.

### Key Features

- **Automatic Pre-Sign Blacklist & Sanctions Check:** Powered by [Eagle Virtual Crypto Sanctions & Blacklist Check](https://eaglevirtual.com/?utm_source=cointronix&utm_medium=referral&utm_campaign=github_org_profile). Before signing, Cointronix checks both sending and receiving addresses against live stablecoin issuer Blacklist, Freeze & Seize records (including cross-network blocking for Ethereum-compatible addresses) and displays the result directly in the interface. Cointronix also checks the sending and receiving addresses against government sanctions lists. The checks match addresses only. They do not identify people or trace funds.
- **Strictly Non-Custodial — `$0 Cointronix fee`:** Cointronix never holds private keys or custody of funds, and is not an exchange, broker, or custodian. You sign directly from your own self-custody wallet. Cointronix adds nothing to the provider's price — you pay only the network cost and the third-party provider's fee ([cointronix.com/fees](https://cointronix.com/fees)).
- **19 Networks, Multi-Provider Comparison:** Compare routes across **Circle CCTP V2** (native USDC transfers with default 1-step automatic delivery or `$0` bridge-fee 2-step Standard), **Across**, **KyberSwap**, **LI.FI**, and **NEAR Intents 1Click** across 17 Ethereum-compatible networks, **Solana**, and **Tron (TRC-20)** — strictly using individually reviewed stablecoin contracts.
- **Verifiable Signed Screening Receipts:** Every transfer built through Cointronix includes an Ed25519-signed screening receipt recording what was checked and found at the stated times. Anyone can verify a receipt at [cointronix.com/receipts](https://cointronix.com/receipts) against Cointronix's published public keys ([`/.well-known/receipt-keys.json`](https://cointronix.com/.well-known/receipt-keys.json)).
- **Everyday & Treasury Protections:** Address-poisoning look-alike warnings, browser-local **Saved Wallets** with **Transfer Guard**, proactive destination gas checks with a `$2.00` top-up shortcut, and a live **Settlement Tracker**.

---

## Official Brand & Site Verification

Use this table to verify official Cointronix domains, contacts, and legal entity details:

| Field | Official Detail |
|---|---|
| **Official Website** | [https://cointronix.com](https://cointronix.com) (English, [Español](https://cointronix.com/es), [简体中文](https://cointronix.com/zh)) |
| **Operated By** | **Cointronix LLC** — 8586 Potter Park Drive, Sarasota, FL 34240, USA |
| **Brand Clarification** | Cointronix LLC operates exclusively at `cointronix.com` and is **unrelated** to the defunct 2018 "Cointronix Exchange" project formerly at `cointronix.io`. |
| **Public API & Examples** | [https://cointronix.com/api](https://cointronix.com/api) · [`cointronix/api-examples`](https://github.com/cointronix/api-examples) (`curl`, Node.js, Python, OpenAPI 3.1) |
| **Receipt Verification Keys** | [`https://cointronix.com/.well-known/receipt-keys.json`](https://cointronix.com/.well-known/receipt-keys.json) |
| **General Contact** | `hello@cointronix.com` |
| **Technical & API Support** | `support@cointronix.com` |
| **Corporate Treasury & API Keys** | `sales@cointronix.com` |
| **Legal** | `legal@cointronix.com` |

**Legal & Transparency:** [About](https://cointronix.com/about) · [Terms of Service](https://cointronix.com/terms) · [Privacy Policy](https://cointronix.com/privacy) · [Risk Disclosure](https://cointronix.com/risk-disclosure) · [What We Keep](https://cointronix.com/what-we-keep) · [Restricted Jurisdictions](https://cointronix.com/legal/restricted-jurisdictions)

---

## For Developers & Treasury Teams

- **Screened Stablecoin Routing API:** Start with [`cointronix/api-examples`](https://github.com/cointronix/api-examples) for keyless catalog/allowlist discovery, authenticated pre-screened quotes and unsigned transaction builds, an OpenAPI 3.1 spec, and offline Ed25519 screening-receipt verification.
- **Standalone Address Screening:** Cointronix does not expose a standalone address-lookup endpoint — screening runs inside quote and transfer-build requests. For standalone address screening against stablecoin blacklists and government sanctions lists in one API call, use the [Eagle Virtual Crypto Sanctions & Blacklist Check (Verdict) API](https://eaglevirtual.com/api?utm_source=cointronix&utm_medium=referral&utm_campaign=github_org_profile).

---

*Cointronix is a non-custodial stablecoin routing software interface and does not hold private keys, accept deposits, or provide financial or legal advice. A screening receipt records what was checked and what was found at the stated times; it is not legal, sanctions, or AML clearance.*
