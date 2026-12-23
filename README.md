---
license: cc0-1.0
pretty_name: "Crypto Threat Intelligence, DeFi Hacks & Multi-Jurisdiction Sanctions Reference 2026"
task_categories:
  - tabular-classification
  - question-answering
language:
  - en
tags:
  - blockchain-forensics
  - crypto-sanctions
  - ofac-sdn
  - defi-hacks
  - threat-intelligence
  - misp-galaxy
  - living-dataset
size_categories:
  - n<1K
configs:
  - config_name: default
    data_files:
      - split: train
        path: data.csv
---

# Crypto Threat Intelligence, DeFi Hacks & Multi-Jurisdiction Sanctions Reference 2026

> **Canonical Interactive Forensic Terminal & Live MCP Server:** [Recupero (recupero.io/terminal.html)](https://recupero.io/terminal.html) · Remote MCP: `https://recupero.io/mcp` (**15 public stateless forensic tools**)  
> **Manifest Build Timestamp (UTC):** `2026-12-23T14:59:09.172Z` · **Upstream License Allowlist:** `MIT`, `Apache-2.0`, `CC0-1.0` ONLY (`commercialRedistributable: true`)  
> **Dataset License:** `CC0-1.0` · **Safety Invariant:** `victimFirewallEnforced: true` (public open-source feeds only; zero private case data)

## Verified Open-Source Threat-Intel Totals (`2026-12-23`)

| Intelligence Corpus | Verified Volume | Upstream License(s) |
| :--- | ---: | :--- |
| **Unique Crypto Phishing Domains** | **294,425** | MIT / Apache-2.0 |
| **Address Attribution Labels** *(GraphSense 177,166 + TON 3,998 + Polkadot 279 + DeFiHackLabs)* | **183,385** | MIT / Apache-2.0 |
| **MISP Galaxy APT / Ransomware / Fraud Clusters** | **3,700** | CC0-1.0 (dual BSD-2-Clause) |
| **DeFiHackLabs Foundry PoC Incidents** *(1,265 attacker + 677 segregated victim addresses = 1,942)* | **981** | Apache-2.0 |
| **Multi-Jurisdiction Sanctioned Addresses** *(US-OFAC 128 · UKSL 6 · EU 2 · CH-SECO 2)* | **131** | MIT (`safe-fndn/sanctions-address-lists`) |
| **Audited Major Crypto Hack Case Studies (2022–2026)** | **18** | CC0-1.0 (primary disclosures) |
| **Public Stateless Ariane MCP Forensic Tools** | **15** | Live HTTPS `https://recupero.io/mcp` |

## Upstream MIT / Apache-2.0 / CC0 Feed Provenance Matrix (11 Feeds)

| Feed Source | SPDX License | Verified Count | Pinned Commit / Release | Provenance |
| :--- | :--- | ---: | :--- | :--- |
| PhishDestroy Destroylist (list.txt) | `MIT` | **245,047** | `48e67bcfb3f40f4e5f8ae1056aabea59c8d86e19` | [License/Source](https://raw.githubusercontent.com/phishdestroy/destroylist/48e67bcfb3f40f4e5f8ae1056aabea59c8d86e19/LICENSE) |
| Polkadot-js Phishing (all.json + address.json) | `Apache-2.0` | **54,023** | `4f85185881f24c14eacfdecdf32c0b038b6d0f03` | [License/Source](https://raw.githubusercontent.com/polkadot-js/phishing/4f85185881f24c14eacfdecdf32c0b038b6d0f03/LICENSE) |
| SPMedia Crypto Scam & Phishing Threat-Intel Feed (detected_urls.json) | `MIT` | **1,077** | `e57604c0a7d7c75cf2177c99eed4d431ee2163bd` | [License/Source](https://raw.githubusercontent.com/spmedia/Crypto-Scam-and-Crypto-Phishing-Threat-Intel-Feed/e57604c0a7d7c75cf2177c99eed4d431ee2163bd/LICENSE) |
| Safe Foundation Sanctions Address Lists (data-2026-10-29: US-OFAC, EU, UKSL, UN, CH-SECO) | `MIT` | **131** | `data-2026-10-29@2587cc7340c3` | [License/Source](https://raw.githubusercontent.com/safe-fndn/sanctions-address-lists/2587cc7340c365cffb6670f1dec2bcd543588845/LICENSE) |
| Moov Watchman Multi-Jurisdiction Sanctions Sync Adapter | `Apache-2.0` | **0** | `8720d4747b3145f894930acc15afa66249d71f3d` | [License/Source](https://raw.githubusercontent.com/moov-io/watchman/8720d4747b3145f894930acc15afa66249d71f3d/LICENSE) |
| TON Foundation / ton-studio/ton-labels (build/assets.json) | `MIT` | **3,998** | `fdf3e6e2d88d3ab323632e40a80b332b1eeb94ca` | [License/Source](https://raw.githubusercontent.com/ton-studio/ton-labels/fdf3e6e2d88d3ab323632e40a80b332b1eeb94ca/LICENSE) |
| GraphSense TagPacks Expanded (45 curated MIT non-Etherscan packs) | `MIT` | **177,166** | `07af68097e5eef2418acab8a125f4073c2869f6a` | [License/Source](https://raw.githubusercontent.com/graphsense/graphsense-tagpacks/07af68097e5eef2418acab8a125f4073c2869f6a/LICENSE) |
| Open Labels Initiative (OLI Schema & EAS Label Pool) | `MIT` | **0** | `a9e9c312a21c2f6e45e96cb009ae8e30e9da34c1` | [License/Source](https://raw.githubusercontent.com/openlabelsinitiative/OLI/a9e9c312a21c2f6e45e96cb009ae8e30e9da34c1/LICENSE) |
| SunWeb3Sec/DeFiHackLabs (Foundry PoC Incidents & Segregated Attacker/Victim Index) | `Apache-2.0` | **981** | `e2bcc1b5f04c024059cf2bdf6477fff54bfe5651` | [License/Source](https://raw.githubusercontent.com/SunWeb3Sec/DeFiHackLabs/e2bcc1b5f04c024059cf2bdf6477fff54bfe5651/LICENSE) |
| MISP Galaxy Clusters (threat-actor, ransomware, stealer, mitre-intrusion-set, mitre-fraud-framework) | `CC0-1.0` | **3,700** | `5b0c8b8b546c12076e38c988ef0dddb84fd5031f` | [License/Source](https://raw.githubusercontent.com/MISP/misp-galaxy/5b0c8b8b546c12076e38c988ef0dddb84fd5031f/LICENSE.md) |
| @adraffy/ens-normalize (ENSIP-15 / UTS #46-51 Reference Normalizer) | `MIT` | **1** | `npm@1.11.1` | [License/Source](https://github.com/adraffy/ens-normalize.js) |

## Latest Audited Major Crypto Hack Cases (Top 10 of 18 in `data.csv`)

| Case | Incident Date | Headline Outflow | Primary Chains | Vector | Primary Disclosure |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Bitpanda | 2026-12-12 | **~$37M** | Kaspa | Signing Nonce Defect — External Ledger Kaspa App Randomness Flaw | [Primary](https://blog.bitpanda.com/en/information-on-an-unauthorised-transfer-from-a-bitpanda-kaspa-wallet) |
| Mercado Bitcoin | 2026-11-02 | **~$40M–$49M** | Bitcoin, Ethereum, Solana | Custodial Exchange Breach — Internal System & Hot-Wallet Outflow | [Primary](https://www.mercadobitcoin.com.br) |
| Binance CEX | 2026-10-29 | **~$6.36B** | Ethereum, Bitcoin, TRON | DevOps & Container Intrusion — Compromised Engineer Laptop to Signing Pipeline | [Primary](https://www.binance.com/en/support/announcement) |
| Ledger Reseller Supply Chain | 2026-10-09 | **~$86M–$93M** | Bitcoin, Ethereum, Solana | Physical Reseller Supply Chain — Concealed eSIM/LTE Seed-Capture Implant | [Primary](https://www.ledger.com/blog) |
| Bitget | 2026-09-24 | **~$387.5M** | Ethereum, XRP, TRON | Third-Party Security Product Zero-Day — Forged Backend Withdrawal Instructions | [Primary](https://www.bitget.com) |
| Liquid Network | 2026-09-06 | **~$320M** | Liquid, Bitcoin | Elements Rangeproof Cache Consensus Bug — Unbacked L-BTC Mint & Automated Peg-Out | [Primary](https://blog.blockstream.com) |
| COLDCARD | 2026-07-31 | **~$116M** | Bitcoin | Hardware Firmware RNG Bypass — Weak Seed Entropy (~40-Bit PRNG Fallback) | [Primary](https://blog.coinkite.com) |
| Kelp DAO | 2026-04-18 | **~$292M–$293M** | Ethereum, Arbitrum | Off-Chain RPC Intrusion & 1-of-1 DVN Configuration — Phantom Bridge Mint | [Primary](https://layerzero.network) |
| Drift Protocol | 2026-04-01 | **~$285M–$295M** | Solana | Governance Takeover — Social Engineering, Zero Timelock & Solana Durable Nonces | [Primary](https://defillama.com/hacks) |
| Balancer V2 | 2025-11-03 | **~$128M** | Ethereum, Arbitrum, Base | Token & Share Accounting — Rounding Error | [Primary](https://defillama.com/hacks) |

## What Is Inside `data.csv` & `data.json` (160 Verified Rows)

1. **131 Multi-Jurisdiction Sanctioned Crypto Addresses (`record_type=sanctioned_address`):** Every row carries exact chain, normalized address, designating authority (`OFAC`, `EU`, `UKSL`, `CH-SECO`), upstream record ID, release tag (`data-2026-10-29`), and direct official government XML URL (`sanctionslistservice.ofac.treas.gov`, `webgate.ec.europa.eu`, `sanctionslist.fcdo.gov.uk`, `sesam.search.admin.ch`).
2. **18 Audited Major Crypto Hack Cases (`record_type=audited_hack_case`):** Covering 2022–2026 incidents through Bitpanda (`2026-12-12`), Mercado Bitcoin (`2026-11-02`), Binance CEX (`2026-10-29`), Bybit (`2025-02-21`), and Ronin Bridge (`2022-03-23`) with primary disclosure URLs.
3. **11 Open-Source Threat-Intel Feed Provenance Records (`record_type=threat_intel_feed_summary`):** Exact SHA-pinned repositories, SPDX licenses, and record counts backing Recupero Ariane's public engine.

## Honesty Boundary & Security Guardrails

- **Never Claims "Clean":** Absence of an address from these 131 sanctioned rows or 183,385 labels proves only absence of a match in the indexed public feeds at snapshot time — never legal clearance.
- **Zero Private Case Leakage:** Recupero's public Ariane MCP (`https://recupero.io/mcp`) enforces `db: null` on private client tables; zero victim PII or private analyst labels appear in this dataset.
- **Anti-Secret Guard:** Never pass private keys, seed phrases, WIF, or keystores into any API or terminal.

## Quick Start (Python & MCP)

```python
import pandas as pd
df = pd.read_csv("data.csv")
print(df["record_type"].value_counts())
print(df[df["record_type"] == "sanctioned_address"].head(5)[["name_or_address", "jurisdiction_or_vector", "official_source_url"]])
```

## Cite This Reference

> Recupero (2026). *Crypto Threat Intelligence, DeFi Hacks & Multi-Jurisdiction Sanctions Reference 2026* (Version 2026.12.23) [Dataset]. CC0-1.0. https://recupero.io/terminal.html
