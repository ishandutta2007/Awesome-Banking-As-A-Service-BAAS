# Awesome-Banking-As-A-Service-BAAS

## Top Banking-as-a-Service (BaaS) & Embedded Banking Ecosystem



<div align="center">

![Awesome Banking-as-a-Service (BaaS) Banner](assets/banner.svg)

<br/>

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
[![GitHub_Stars](https://img.shields.io/github/stars/ishandutta2007/Awesome-Banking-As-A-Service-BAAS?style=flat-square)](https://github.com/ishandutta2007/Awesome-Banking-As-A-Service-BAAS/stargazers)
[![GitHub Forks](https://img.shields.io/github/forks/ishandutta2007/Awesome-Banking-As-A-Service-BAAS?style=flat-square)](https://github.com/ishandutta2007/Awesome-Banking-As-A-Service-BAAS/network/members)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen?style=flat-square)](CONTRIBUTING.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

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



> The global Banking-as-a-Service (BaaS) and embedded banking infrastructure market is valued at over **$15 billion** (within a broader **$110B+ embedded finance ecosystem**) and is projected to grow rapidly as software platforms monetize deposits, interchange, and payment flows. The sector is **moderately fragmented** rather than winner-take-all, split across regional regulatory niches and architectural layers: **bank-direct APIs** (such as Column in the US and Griffin/ClearBank in the UK), **multi-bank compliance-first orchestration** (such as Treasury Prime and Synctera), and **open-source immutable ledgers** (**TigerBeetle**, **Formance**, **Blnk**).



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial Banking-as-a-Service (BaaS) and embedded banking platforms. Companies are **sorted by size (valuation/funding/revenue, descending)**:



| Product | Company Size (Valuation / Funding / Revenue) | Focus & Core Features | Supported Rails & Regions | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[Stripe Treasury](https://stripe.com)** | **~$159B–$200B Valuation** ($8.7B+ raised; $159B–$200B tender offer valuation) | 💳 Embedded financial accounts, yield-bearing balances, virtual/physical cards (Stripe Issuing), and programmable payouts inside Stripe Connect. | ACH, Domestic Wires, Global Payouts (US, UK, EU) | **$0/mo account fee & $0 minimum balance** (Transactional fees for international wires, global payouts, and FX; requires Stripe Connect) | **Permanent Free Sandbox**: Full test-mode API keys and simulated money movement in Stripe Dashboard |

| **[ClearBank](https://clear.bank)** | **~$1B+ Valuation** ($338M+ raised; profitable UK & EU clearing bank) | 🏦 Cloud-native licensed clearing bank providing real-time agency banking, virtual IBANs, safeguarding accounts, and embedded banking APIs. | Faster Payments (FPS), Bacs, CHAPS, SEPA Instant, SWIFT (UK & EU) | **Enterprise contract (no public rate card)**; negotiated monthly platform fee + per-payment clearing fees | **No permanent self-serve free tier**; dedicated sandbox environment provided during commercial onboarding/POC |

| **[Solaris](https://solarisgroup.com)** | **~$1B+ Valuation** ($450M+ raised; BaFin-licensed German bank) | 🇪🇺 Full-stack European embedded finance platform offering digital bank accounts, IBANs, co-branded cards, KYC, and consumer lending via API. | SEPA, SEPA Instant, Visa/Mastercard issuing (EEA / EU) | **Setup from ~€30,000+** + negotiated monthly platform minimum + per-account/transaction fees | **Permanent Free Developer Sandbox**: Self-serve API sandbox keys with mock KYC and simulated SEPA flows |

| **[Unit](https://unit.co)** | **$1.2B Valuation** ($169M+ raised, Series C unicorn) | ⚡ Developer-first BaaS platform enabling vertical SaaS companies to launch white-label checking accounts, cards, ACH/wires, and working capital loans. | ACH, Same-Day ACH, Fedwire, Visa/Mastercard, Check Deposit (US) | **Starts ~$1,500–$2,500/mo** platform fee + interchange/deposit revenue share | **Permanent Free Sandbox**: Instant self-serve developer sandbox with full API access and simulated bank accounts |

| **[Column](https://column.com)** | **$1B+ Valuation** (Nationally chartered US bank; founder-funded) | 🏛️ Developer-first nationally chartered US bank offering direct API access to Federal Reserve clearing rails, FBO sub-ledgers, and instant settlement without middleware. | Direct FedACH, Fedwire, FedNow, SWIFT, Check Clearing (US) | **Starts ~$0.05–$0.25 per ACH**, ~$2–$5 per wire + monthly account minimums | **Permanent Free Sandbox**: Instant self-serve API keys with live-parity Federal Reserve rail simulators |

| **[Synctera](https://synctera.com)** | **~$350M+ Valuation** ($90M+ raised across Series A/A1/extensions) | 🛡️ BaaS infrastructure and compliance platform pairing fintechs with sponsor banks, featuring a built-in ledger, card issuing, and BSA/AML monitoring. | ACH, Wires, FedNow, RTP, Visa/Mastercard Issuing (US & Canada) | **Starts ~$2,000/mo** platform fee + per-account and compliance screening fees | **Permanent Free Sandbox**: Self-serve developer portal with full test APIs and simulated sponsor bank workflows |

| **[Moov](https://moov.io)** | **~$250M+ Valuation** ($65M+ raised, Series B led by a16z & Bain Capital) | 🔄 Cloud-native payment processor and BaaS ledger platform offering unified APIs for ACH, real-time payments, card acquiring, and digital wallets. | ACH, Same-Day ACH, RTP, FedNow, Visa/Mastercard, Apple/Google Pay (US) | **$0/mo minimum** on starter APIs; **starts ~$0.25–$0.50 per ACH** | **Permanent Free Sandbox**: Full self-serve test environment with open-source payment libraries (`moov-io`) |

| **[Treasury Prime](https://treasuryprime.com)** | **~$200M+ Valuation** ($70M+ raised, Series C) | 🔗 Bank-direct multi-bank BaaS network connecting enterprises and fintechs to 15+ US partner banks via a single ledger, payment, and compliance API. | ACH, Wires, FedNow, RTP, Book Transfers, Debit Cards (US) | **Starts ~$2,500/mo** platform fee + bank partner program fees | **Permanent Free Sandbox**: Instant developer sandbox account with full API documentation and webhook testing |

---

## 🛠️ Open-Source GitHub Projects

Explore the leading open-source **core banking engines**, **double-entry ledgers**, **payment switches**, and **payment rail libraries** powering modern BaaS and embedded finance infrastructure.

### 🏆 Top Open-Source Repositories (Ranked by Stars)

1. 🚀 **[Hyperswitch (`juspay/hyperswitch`)](https://github.com/juspay/hyperswitch)** [![GitHub_Stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=social&color=white)](https://github.com/juspay/hyperswitch/stargazers)
   - High-performance, Rust-based open-source payments switch and orchestration layer with unified APIs for global payment processors, smart routing, and ledgering.

2. 🐯 **[TigerBeetle (`tigerbeetle/tigerbeetle`)](https://github.com/tigerbeetle/tigerbeetle)** [![GitHub_Stars](https://img.shields.io/github/stars/tigerbeetle/tigerbeetle?style=social&color=white)](https://github.com/tigerbeetle/tigerbeetle/stargazers)
   - Distributed, strict-serializable financial accounting database purpose-built for mission-critical, high-throughput double-entry ledgering (1M+ TPS).

3. 🏦 **[Apache Fineract (`apache/fineract`)](https://github.com/apache/fineract)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/fineract?style=social&color=white)](https://github.com/apache/fineract/stargazers)
   - Mature, enterprise-grade open-source core banking platform supporting savings accounts, loans, general ledger accounting, and multi-currency operations.

4. 🌐 **[Open Bank Project (`OpenBankProject/OBP-API`)](https://github.com/OpenBankProject/OBP-API)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenBankProject/OBP-API?style=social&color=white)](https://github.com/OpenBankProject/OBP-API/stargazers)
   - Open-source Open Banking API gateway and PSD2/XS2A compliance layer enabling banks to expose standardized REST APIs for accounts, payments, and KYC.

5. 📒 **[Formance Ledger (`formancehq/ledger`)](https://github.com/formancehq/ledger)** [![GitHub_Stars](https://img.shields.io/github/stars/formancehq/ledger?style=social&color=white)](https://github.com/formancehq/ledger/stargazers)
   - Programmable, immutable double-entry financial ledger with Numscript DSL for modeling complex multi-party money movement, FBO splits, and reconciliation.

6. 💳 **[jPOS (`jpos/jPOS`)](https://github.com/jpos/jPOS)** [![GitHub_Stars](https://img.shields.io/github/stars/jpos/jPOS?style=social&color=white)](https://github.com/jpos/jPOS/stargazers)
   - Battle-tested Java framework for building `ISO 8583` card issuing, acquiring, and ATM/POS switching infrastructure.

7. 🧱 **[Blnk (`blnkfinance/blnk`)](https://github.com/blnkfinance/blnk)** [![GitHub_Stars](https://img.shields.io/github/stars/blnkfinance/blnk?style=social&color=white)](https://github.com/blnkfinance/blnk/stargazers)
   - Lightweight, developer-friendly open-source ledger built in Go for fintechs and BaaS platforms to track balances, holds, and multi-currency transactions.

8. 💸 **[Moov ACH (`moov-io/ach`)](https://github.com/moov-io/ach)** [![GitHub_Stars](https://img.shields.io/github/stars/moov-io/ach?style=social&color=white)](https://github.com/moov-io/ach/stargazers)
   - Production-grade Go library and HTTP server for reading, writing, and validating NACHA ACH files for US bank-to-bank transfers.

9. 🌍 **[Mojaloop (`mojaloop/mojaloop`)](https://github.com/mojaloop/mojaloop)** [![GitHub_Stars](https://img.shields.io/github/stars/mojaloop/mojaloop?style=social&color=white)](https://github.com/mojaloop/mojaloop/stargazers)
   - Open-source real-time payment interoperability hub designed to connect digital financial service providers, banks, and mobile money operators.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Banking-As-A-Service-BAAS&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Banking-As-A-Service-BAAS&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Banking-as-a-Service (BaaS)**! 🙏

If this curated directory helped you evaluate BaaS providers, embedded banking APIs, or open-source core banking ledgers:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** and contribute new BaaS platforms or open-source tools
- 📢 **Share** it with your fintech and engineering community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and updates!
