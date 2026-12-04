# Awesome-Banking-As-A-Service-BAAS

# Top Banking-as-a-Service (BaaS) & Embedded Banking Ecosystem

<div align="center">

<a href="https://github.com"><img src="https://shields.io" alt="Awesome"/></a><a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
[![Awesome](https://awesome.re)](https://github.com)
[![GitHub_Stars](https://shields.io)](https://github.com)
[![GitHub forks](https://shields.io)](https://github.com)
[![Contributions Welcome](https://shields.io)](CONTRIBUTING.md)
[![License: MIT](https://shields.io)](LICENSE)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://shields.io" /></a>

</div>

---

# 🚀 Awesome Banking-as-a-Service (BaaS)

> 🌟 A curated directory of leading regulated Banking-as-a-Service (BaaS) platforms, bank-direct API providers, open-source core banking engines, programmable double-entry ledgers, and payment rail libraries for **Embedded Banking**, **Card Issuing**, and **Real-Time Money Movement**.

---

## 📌 Overview

As vertical SaaS companies, fintechs, and enterprises embed financial accounts, virtual cards, and instant payouts directly into their products, **Banking-as-a-Service (BaaS)** has become the foundational infrastructure layer connecting software applications to regulated banking rails (**ACH**, **FedNow**, **RTP**, **SEPA**, **Faster Payments**, **SWIFT**, and **Card Networks**).

This repository tracks the end-to-end BaaS and core banking tech stack:
- ☁️ **SaaS / Hosted Platforms**: Bank-direct APIs (**Column**, **ClearBank**, **Griffin**, **Solaris**) and BaaS middleware platforms (**Stripe Treasury**, **Unit**, **Treasury Prime**, **Synctera**, **Moov**, **Bankable**) offering FDIC/FSCS-insured accounts, FBO sub-ledgers, card issuing, and compliance tooling.
- 🛠️ **Open-Source GitHub Projects**: Self-hosted core banking engines (**Apache Fineract**, **Mifos X**, **Cyclos**), high-throughput immutable ledgers (**TigerBeetle**, **Formance Ledger**, **Blnk**, **Midaz**), open banking gateways (**Open Bank Project**, **adorsys**), and payment rail libraries (**Moov ACH/Wire/FedNow**, **Mojaloop**, **jPOS**, **Hyperswitch**).
- 📑 **Financial Messaging & Compliance Standards**: Open specifications (`ISO 20022`, `NACHA ACH`, `ISO 8583`, `PSD2 / XS2A`, `Open Banking UK`) enabling interoperable settlement, KYC/AML screening, and programmatic reconciliation.

---

## 📑 Table of Contents

- [💡 What is Banking-as-a-Service (BaaS)?](#-what-is-banking-as-a-service-baas)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 What is Banking-as-a-Service (BaaS)?

| Model / Layer | Architecture & Licensing | Primary Focus |
|:---|:---|:---|
| **Bank-Direct BaaS** | Licensed Bank exposing native APIs | 🏛️ Single-contract access to core banking accounts, FBO ledgers, and direct clearing rails (`FedNow`, `ACH`, `Faster Payments`, `SEPA`) without third-party middleware. |
| **BaaS Middleware + Sponsor Bank** | Tech Platform + Regulated Partner Banks | 🔗 Unified developer APIs, multi-bank routing, virtual card issuing, and KYC/AML compliance orchestration backed by one or more chartered sponsor banks. |
| **Open-Source Core & Ledger Stack** | Self-Hosted Core + Programmable Ledger | 🛠️ High-throughput double-entry accounting engines, Open Banking APIs (`PSD2`), and ISO/NACHA payment file processors for building BaaS infrastructure from scratch. |

---

## 📊 Sector Overview & Market Dynamics

> The global Banking-as-a-Service (BaaS) and embedded banking infrastructure market is valued at over **$15 billion** (within a broader **$110B+ embedded finance ecosystem**) and is projected to grow rapidly as software platforms monetize deposits, interchange, and payment flows. Following heightened regulatory scrutiny over bank-fintech oversight and FBO ledger reconciliation, the sector has shifted decisively toward **bank-direct APIs** (such as Column in the US and Griffin/ClearBank in the UK) and **multi-bank compliance-first orchestration** (such as Treasury Prime and Synctera), alongside a surge in open-source immutable ledger adoption (**TigerBeetle**, **Formance**, **Blnk**).

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Banking-as-a-Service (BaaS) and embedded banking platforms. Companies are **sorted by size (valuation/funding/revenue, descending)**:

| Product | Company Size (Valuation / Funding / Revenue) | Focus & Core Features | Supported Rails & Regions | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Stripe Treasury](https://stripe.com)** | **~$159B–$200B Valuation** ($8.7B+ raised; $159B–$200B tender offer valuation) | 💳 Embedded financial accounts, yield-bearing balances, virtual/physical cards (Stripe Issuing), and programmable payouts inside Stripe Connect. | ACH, Domestic Wires, Global Payouts (US, UK, EU) | **Custom usage-based pricing** (Per-account monthly fee + per-transaction ACH/wire fees; requires Stripe Connect) | **Permanent Free Sandbox**: Full test-mode API keys and simulated money movement in Stripe Dashboard |
| **[ClearBank](https://clear.bank)** | **~$1B+ Valuation** ($338M+ raised; profitable UK & EU clearing bank) | 🏦 Cloud-native licensed clearing bank providing real-time agency banking, virtual IBANs, safeguarding accounts, and embedded banking APIs. | Faster Payments (FPS), Bacs, CHAPS, SEPA Instant, SWIFT (UK & EU) | **Custom enterprise pricing** (Monthly platform fee + per-payment clearing fees) | **No permanent self-serve free tier**; dedicated sandbox environment provided upon commercial onboarding |
| **[Solaris](https://solarisgroup.com)** | **~$1B+ Valuation** ($450M+ raised; BaFin-licensed German bank) | 🇪🇺 Full-stack European embedded finance platform offering digital bank accounts, IBANs, co-branded cards, KYC, and consumer lending via API. | SEPA, SEPA Instant, Visa/Mastercard issuing (EEA / EU) | **Custom enterprise pricing** (Setup fee + monthly platform minimum + per-account/transaction fees) | **Permanent Free Developer Sandbox**: Self-serve API sandbox keys with mock KYC and simulated SEPA flows |
| **[Unit](https://unit.co)** | **$1.2B Valuation** ($169M+ raised, Series C unicorn) | ⚡ Developer-first BaaS platform enabling vertical SaaS companies to launch white-label checking accounts, cards, ACH/wires, and working capital loans. | ACH, Same-Day ACH, Fedwire, Visa/Mastercard, Check Deposit (US) | **Custom platform pricing** (Starts ~$1,500–$2,500+/mo platform fee + interchange/deposit revenue share) | **Permanent Free Sandbox**: Instant self-serve developer sandbox with full API access and simulated bank accounts |
| **[Column](https://column.com)** | **$1B+ Valuation** (Nationally chartered US bank; founder-funded) | 🏛️ Developer-first nationally chartered US bank offering direct API access to Federal Reserve clearing rails, FBO sub-ledgers, and instant settlement without middleware. | Direct FedACH, Fedwire, FedNow, SWIFT, Check Clearing (US) | **Transparent per-API / usage pricing** (Starts ~$0.05–$0.25 per ACH, ~$2–$5 per wire + monthly account minimums) | **Permanent Free Sandbox**: Instant self-serve API keys with live-parity Federal Reserve rail simulators |
| **[Synctera](https://synctera.com)** | **~$350M+ Valuation** ($90M+ raised across Series A/A1/extensions) | 🛡️ BaaS infrastructure and compliance platform pairing fintechs with sponsor banks, featuring a built-in ledger, card issuing, and BSA/AML monitoring. | ACH, Wires, FedNow, RTP, Visa/Mastercard Issuing (US & Canada) | **Custom platform pricing** (Starts ~$2,000+/mo platform fee + per-account and compliance screening fees) | **Permanent Free Sandbox**: Self-serve developer portal with full test APIs and simulated sponsor bank workflows |
| **[Moov](https://moov.io)** | **~$250M+ Valuation** ($65M+ raised, Series B led by a16z & Bain Capital) | 🔄 Cloud-native payment processor and BaaS ledger platform offering unified APIs for ACH, real-time payments, card acquiring, and digital wallets. | ACH, Same-Day ACH, RTP, FedNow, Visa/Mastercard, Apple/Google Pay (US) | **Transparent pay-as-you-go + monthly tiers** (Starts ~$0.25–$0.50 per ACH; $0 monthly minimum on starter APIs) | **Permanent Free Sandbox**: Full self-serve test environment with open-source payment libraries (`moov-io`) |
| **[Treasury Prime](https://treasuryprime.com)** | **~$200M+ Valuation** ($70M+ raised, Series C) | 🔗 Bank-direct multi-bank BaaS network connecting enterprises and fintechs to 15+ US partner banks via a single ledger, payment, and compliance API. | ACH, Wires, FedNow, RTP, Book Transfers, Debit Cards (US) | **Custom enterprise pricing** (Starts ~$2,500+/mo platform fee + bank partner program fees) | **Permanent Free Sandbox**: Instant developer sandbox account with full API documentation and webhook testing |
