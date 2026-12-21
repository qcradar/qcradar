# QCRadar — Open Methodology & Cross-Border Shopping Research

Independent reference tools, open-source utilities, and reproducible datasets for cross-border shopping agents, warehouse quality-check (QC) photo indexing, exchange-rate fee analysis, and international parcel shipping estimation.

- **Official Platform**: [https://qcradar.com](https://qcradar.com/)
- **Open Methodology & Specs**: [https://qcradar.github.io](https://qcradar.github.io/)

---

## Core Public Tools on QCRadar

| Tool | Purpose | Direct Link |
|---|---|---|
| **QC Photo Finder** | Look up community-indexed warehouse inspection photos by Taobao, Weidian, 1688, or shopping-agent link | [qcradar.com/qc](https://qcradar.com/qc) |
| **Shopping Agent Link Converter** | Extract clean raw Weidian, Taobao & 1688 URLs, switch across 40+ shopping agents, and batch-convert links locally | [qcradar.com/link-converter](https://qcradar.com/link-converter) |
| **Agent Fulfillment Index** | Cohort-based measurement of post-purchase warehouse QC batch turnaround across shopping agents | [qcradar.com/agent-fulfillment](https://qcradar.com/agent-fulfillment) |
| **Verified Agent Spreadsheets** | 47 verified shopping agent profiles combining live QC feeds, 20-day turnaround metrics, 24h shipping snapshots, and FX spreads | [qcradar.com/spreadsheet](https://qcradar.com/spreadsheet) |
| **Haul Planner & Volumetric Calculator** | Plan multi-item parcel hauls, compare actual vs. volumetric weight across 36 categories, and estimate dispatch costs | [qcradar.com/haul-planner](https://qcradar.com/haul-planner) |
| **Total Landed Cost Calculator** | Compare combined item FX markup + international freight across agents for a given destination | [qcradar.com/cheapest-shopping-agent](https://qcradar.com/cheapest-shopping-agent) |
| **International Shipping Estimator** | Calculate actual vs. volumetric parcel weight and compare carrier routes before dispatching | [qcradar.com/shipping-cost](https://qcradar.com/shipping-cost) |
| **International Parcel Tracker** | Multi-carrier cross-border parcel status lookup and transit milestone timeline | [qcradar.com/track](https://qcradar.com/track) |
| **QC Finder Browser Extension** | Local-first Chrome, Edge & Firefox extension for inline QC badges and shipping estimates while browsing | [qcradar.com/extension](https://qcradar.com/extension) |

## Featured Live Agent Spreadsheets

Direct links to verified QCRadar agent profiles (full 47-agent hub at [qcradar.com/spreadsheet](https://qcradar.com/spreadsheet)):

[KakoBuy Spreadsheet](https://qcradar.com/kakobuy-spreadsheet) · [OopBuy Spreadsheet](https://qcradar.com/oopbuy-spreadsheet) · [LitBuy Spreadsheet](https://qcradar.com/litbuy-spreadsheet) · [USFans Spreadsheet](https://qcradar.com/usfans-spreadsheet) · [Sugargoo Spreadsheet](https://qcradar.com/sugargoo-spreadsheet) · [Boonbuy Spreadsheet](https://qcradar.com/boonbuy-spreadsheet) · [Lovegobuy Spreadsheet](https://qcradar.com/lovegobuy-spreadsheet) · [Superbuy Spreadsheet](https://qcradar.com/superbuy-spreadsheet)

## Open-Source Packages, MCP & Public Datasets

- **[qcradar-mcp-server](https://github.com/qcradar/qcradar-mcp-server)** (MIT) — Read-only Model Context Protocol (MCP) server exposing 11-country freight quotes, 20-day QC turnaround metrics, agent FX comparisons, active coupons, and local URL parsing.
- **[china-shopping-link-parser](https://github.com/qcradar/china-shopping-link-parser)** (MIT) — Zero-dependency ESM + TypeScript utility to normalize Taobao, Tmall, Weidian, 1688, and shopping-agent URLs locally.
- **[shopping-agent-benchmarks](https://github.com/qcradar/shopping-agent-benchmarks)** (CC BY 4.0 / MIT) — Monthly reproducible CSV snapshots of 20-day warehouse QC fulfillment rates and 11-country freight benchmarks. Also mirrored on [Zenodo (DOI: `10.5281/zenodo.24944148`)](https://zenodo.org/records/24944148), [Kaggle](https://www.kaggle.com/datasets/qcradar/shopping-agent-fulfillment-and-shipping-benchmarks), and [Hugging Face](https://huggingface.co/datasets/qcradar/shopping-agent-benchmarks).
- **[awesome-shopping-agents](https://github.com/qcradar/awesome-shopping-agents)** (CC BY 4.0) — Vendor-neutral directory of active/paused cross-border shopping agents, freight calculators, and transparency datasets.
- **Browser Extensions**: [Chrome Web Store](https://chromewebstore.google.com/detail/qcradar-qc-finder-%E2%80%94-qc-ph/enoklfaobjnbgmjpkofcpfkdkcfpenne) · [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/qcradar-qc-finder-%E2%80%94-qc-ph/nimijaiopcjkgdaandemhachfngonapa) · [Firefox Add-ons (AMO)](https://addons.mozilla.org/en-US/firefox/addon/qcradar-qc-finder/)

## Published Specifications & Whitepapers

1. **[Agent Fulfillment Index — Cohort Measurement Methodology](https://qcradar.github.io/fulfillment-methodology.html)**  
   How post-purchase 20-day warehouse QC arrival rates, P50/P80 lead-time percentiles, perceptual-hash batch deduplication, and collector-uptime safeguards are computed.
2. **[Exchange Rate Spread & Agent Fee Transparency Framework](https://qcradar.github.io/platform-fee-transparency.html)**  
   Decomposing effective recharge FX rates against offshore CNY mid-market benchmarks, payment processor fees, and storage policy sentinels.
3. **[Actual vs. Volumetric Parcel Weight Shipping Model](https://qcradar.github.io/shipping-estimation-model.html)**  
   How empirical warehouse weight distributions and dimensional divisors determine billable international freight across postal, tax-free, and express lines.
4. **[QC Finder Extension — Local Link Resolution & Privacy Architecture](https://qcradar.github.io/qc-finder-architecture.html)**  
   Client-side deep-link normalization across 40+ shopping-agent domains, viewport-only status queries, and Manifest V3 minimal-permission design.
5. **[Open Benchmarks & Utilities Summary](https://qcradar.github.io/open-benchmarks.html)**  
   Published December 2026 fulfillment & international freight dataset tables and open-source link-normalization library documentation.

6. **[Verified Shopping Agent Spreadsheets & Live Profile Index](https://qcradar.github.io/agent-spreadsheet-directory.html)**  
   Direct index of 20 verified agent spreadsheet profiles with observed FX spreads and benchmark notes.

## Data Openness for Shopping Agents

Shopping agents that operate structured warehouse QC endpoints can review integration and transparency criteria at [qcradar.com/spreadsheet](https://qcradar.com/spreadsheet) or developer API documentation at [qcradar.com/developers](https://qcradar.com/developers).
