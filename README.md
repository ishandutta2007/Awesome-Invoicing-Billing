<p align="center">
  <img src="assets/banner.svg" alt="Awesome Invoicing & Billing Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🧾 Awesome-Invoicing-Billing

## 💳 Top Invoicing & Billing Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Client Invoicing, Recurring Subscriptions, Usage-Based Metering, E-Invoicing (Peppol/UBL/GST) & Payment Gateway Checkout*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Invoicing & Billing**. These systems automate quote-to-cash workflows—generating branded PDF and Peppol/UBL/GST-compliant e-invoices, managing recurring subscriptions and usage-based metering, sending automated payment reminders, connecting Stripe/PayPal/Razorpay/SEPA gateways, and providing self-service customer billing portals.



**Examples** include Sage Invoicing, FreshBooks, QuickBooks Online, Xero, Wave, Zoho Invoice, Invoice Ninja (Hosted), Stripe Invoicing, Chargebee, and Harvest (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted invoicing & client billing suites (`Invoice Ninja`, `Crater`, `SolidInvoice`, `InvoicePlane`, `Kimai`, `Akaunting`), open-source subscription & usage-based SaaS billing engines (`Lago`, `Kill Bill`, `OpenMeter`, `Flexprice`, `Stigg-style open metering`), and e-invoicing / PDF invoice generators (`Invopop`, `Factur-X / ZUGFeRD`, `Frappe India Compliance`) — ideal for founders, freelancers, SaaS engineers, and finance teams building vendor-independent billing infrastructure.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global invoicing and billing software market is valued at approximately **$5.4 billion to $6.6 billion** entering 2025–2026 (with broader e-invoicing and accounts payable automation exceeding **$9B–$40B+**), growing at a **12%–15% CAGR** driven by mandatory global e-invoicing mandates and recurring SaaS/usage-based models. The sector exhibits a **hybrid structure**: the enterprise tier is **moderately concentrated** around major ERP and compliance leaders (such as Intuit, Sage, Stripe, and SAP), whereas the SMB and freelancer tier is **highly fragmented** with thousands of regional and vertical-specific vendors.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Invoicing & Stripe Billing](https://stripe.com)** | Developer-first billing and invoicing infrastructure automating one-off invoices, complex recurring subscriptions, usage-based metering, Smart Retries, and Stripe Tax. | **0.4%** per paid invoice (Invoicing Starter); **0.5%** (Invoicing Plus); **0.7%** of recurring volume (Billing), plus standard card/ACH processing fees | **$0/mo** pay-as-you-go (no fixed monthly fee; $0 charged if $0 processed; unpaid/draft/voided invoices incur no fee) | **~$159B valuation** (Feb 2026 tender offer; ~$6.8B est. 2025 revenue) |
| **[QuickBooks Online Invoicing](https://intuit.com)** | Small-business invoicing and bookkeeping platform offering customizable invoices, automated payment links, progress invoicing, and instant general ledger reconciliation. | **$38/mo** (Simple Start; often discounted to $19/mo for first 3 mos) | **Free forever (QuickBooks Free):** 1 user, 1 bank account, 2 custom invoices/mo, 2 manual receipt uploads/mo, 3 basic reports; **OR 30-day free trial** of paid plans | **~$73B–$74B market cap** (Intuit, late 2026; $21.45B FY26 revenue) |
| **[Sage Invoicing (Sage Accounting)](https://sage.com)** | Cloud invoicing and accounting solution enabling small businesses to create branded quotes and invoices, track payment statuses, and accept online card payments. | **£7/mo** (UK Sole Trader) / **£20/mo** (UK Start) / **~$19–$20/mo** (US/Canada entry tier) | **30-day free trial** (full access to invoicing, bank reconciliation, and features; no permanent free tier) | **~$13.3B–$13.4B market cap** (The Sage Group plc; £2.78B FY26 revenue) |
| **[Xero Invoicing](https://xero.com)** | Cloud accounting platform featuring online e-invoicing (Peppol), automated invoice reminders, multi-currency billing, and one-click Stripe/GoCardless payments. | **~$25–$32/mo** (US/Global Early) / **£16/mo** (UK Ignite) | **30-day free trial** (full access, no credit card required; account becomes read-only after trial) | **~$8.5B–$13.5B market cap** (Xero Limited; ~US$1.6B / NZ$2.75B FY26 revenue) |
| **[Chargebee](https://chargebee.com)** | Enterprise subscription billing and revenue operations platform automating recurring invoicing, proration, dunning management, tax compliance, and ERP revenue recognition. | **$0/mo + 0.80%** of monthly invoicing volume (Flow Pay-as-you-go), or **$99/mo + 0.65%** | **Chargebee for Startups:** Free up to **$1M in cumulative billing** (for eligible startups with <$5M funding) | **~$3.5B valuation** (Series H; ~$300M–$305M est. ARR) |
| **[Zoho Invoice](https://zoho.com)** | Cloud invoicing software offering customizable templates, GST/VAT e-invoicing compliance, customer self-service portals, time-based billing, and automated payment reminders. | **$0/mo** (standalone Zoho Invoice is free forever; paid scaling requires Zoho Books/Billing) | **Free forever:** Up to **500 invoices/year**, **2 users**, **3 active projects**, includes Zoho branding | **~$1.4B–$1.5B annual revenue** (Zoho Corp FY25; bootstrapped, private) |
| **[Harvest](https://getharvest.com)** | Time-tracking and client invoicing platform converting team timesheets and project expenses directly into itemized invoices with online Stripe and PayPal checkout. | **$9/seat/mo** billed annually ($11/seat/mo monthly) for Teams + usage-based Flex metrics | **Free forever:** **1 seat**, **2 active projects** (no logo uploads/attachments); **OR 30-day free trial** (no credit card required) | **$1.31B parent revenue** (Bending Spoons 2025, Nasdaq: BSP; Harvest deal value undisclosed) |
| **[FreshBooks](https://freshbooks.com)** | All-in-one invoicing and accounting platform built for freelancers and agencies featuring automated recurring invoices, late-payment reminders, time tracking, and online payments. | **$23/mo** (Lite plan, 1 user, up to 5 billable clients) | **30-day free trial** (full access, no credit card required; no permanent free tier) | **~$1B valuation** (Series E unicorn; ~$78M–$100M+ est. annual revenue) |
| **[Wave Invoicing](https://waveapps.com)** | Streamlined invoicing and payment platform tailored for solo entrepreneurs and micro-businesses with recurring billing and instant receipt syncing. | **$19/mo** or **$190/yr** (Pro plan; Starter is $0/mo + 2.9%+$0.60 card fees) | **Free forever (Starter):** **Unlimited invoices/estimates/bills**, manual bank imports only, Wave branding | **~$122.7M est. FY26 revenue** (acquired by H&R Block for $405M; parent $3.95B FY26 revenue) |
| **[Invoice Ninja (Hosted Cloud)](https://invoiceninja.com)** | Managed cloud hosting for the open-source Invoice Ninja suite supporting recurring invoices, client portals, 40+ payment gateways, and Kanban project billing. | **$14/mo** or **$140/yr** (Ninja Pro); **$18/mo** (Enterprise 1–2 users) | **Free forever:** **5 clients**, **unlimited invoices/quotes**, 4 templates, includes Invoice Ninja branding | **~$520K–$550K est. ARR** (bootstrapped, ~5–6 employees) |
| **[Octobooks](https://octobooks.ai)** | Cloud accounting and invoicing for small companies in the UK, Germany and Austria, with e-invoicing, bank matching, VAT return figures and a remote MCP connector for Claude. | **£15/mo** (Solo plan) | **7-day free trial** (no card required; no permanent free tier) | **Early-stage, bootstrapped** (OCTOBOOKS LTD) |



## Open-Source GitHub Projects



- **[Invoice Ninja (`invoiceninja/invoiceninja`)](https://github.com)**  

  Elastic-licensed industry-standard open-source invoicing, quote, expense, and time-billing suite built on Laravel and Flutter with client portals and 40+ payment gateways.



- **[Lago (`getlago/lago`)](https://github.com)**  

  AGPL-3.0 open-source metering and usage-based billing API (Stripe Billing / Chargebee alternative) handling real-time event ingestion, hybrid subscriptions, taxes, and PDF invoices.



- **[Kill Bill (`killbill/killbill`)](https://github.com)**  

  Apache-2.0 enterprise-grade open-source subscription billing and payments platform written in Java supporting complex catalog plans, invoicing, dunning, and multi-currency ledgers.



- **[Crater (`crater-invoice/crater`)](https://github.com)**  

  AGPL-3.0 self-hosted invoicing, expense tracking, and estimate application built with Laravel and Vue featuring web and iOS/Android mobile apps for freelancers and SMBs.



- **[SolidInvoice (`SolidInvoice/SolidInvoice`)](https://github.com)**  

  MIT-licensed modern PHP/Symfony open-source invoicing and client management system supporting recurring invoices, quote-to-invoice conversion, and multi-gateway payments.



- **[InvoicePlane (`InvoicePlane/InvoicePlane`)](https://github.com)**  

  MIT-licensed self-hosted open-source application for managing quotes, invoices, clients, and payments with customizable PDF templates and multi-language support.



- **[Akaunting (`akaunting/akaunting`)](https://github.com)**  

  AGPL-3.0 self-hosted PHP/Laravel online accounting and invoicing platform featuring client portals, recurring billing, multi-currency support, and double-entry ledgers.



- **[Kimai (`kimai/kimai`)](https://github.com)**  

  AGPL-3.0 self-hosted time-tracking and project billing platform generating customizable PDF, DOCX, and spreadsheet invoices directly from billable timesheets and rate cards.



- **[OpenMeter (`openmeterio/openmeter`)](https://github.com)**  

  Apache-2.0 cloud-native real-time usage metering and billing engine built on ClickHouse and Kafka for high-throughput AI token, API call, and SaaS consumption invoicing.



- **[Flexprice (`flexprice/flexprice`)](https://github.com)**  

  Open-source usage-based and credit-wallet billing engine written in Go designed for AI and SaaS companies to manage real-time metering, prepaid credits, and automated invoices.



- **[Invopop (`invopop/gobl`)](https://github.com)**  

  Apache-2.0 open-source Go Business Language (`GOBL`) and e-invoicing engine converting structured JSON invoices into country-specific tax formats (Peppol UBL, Factur-X, ZUGFeRD, CFDI, SDI).



- **[ERPNext (`frappe/erpnext`) & India Compliance (`resilient-tech/india-compliance`)](https://github.com)**  

  GPL-3.0 open-source ERP and billing suite automating sales invoices, recurring subscriptions, payment gateways, and regional e-invoicing (Indian GST IRN/E-Way Bill, EU Peppol, ZATCA).



- **[Odoo Community Invoicing (`odoo/odoo`)](https://github.com)**  

  LGPL-3.0 modular open-source ERP suite providing online customer portals, automated recurring subscriptions, Peppol/EDI e-invoicing, and SEPA/Stripe/Adyen payment links.



- **[BTCPay Server (`btcpayserver/btcpayserver`)](https://github.com)**  

  MIT-licensed self-hosted open-source cryptocurrency and Lightning Network payment processor and invoicing server with zero third-party fees or intermediaries.



- **[Hyperswitch (`juspay/hyperswitch`)](https://github.com)**  

  Apache-2.0 open-source Rust payment switch and orchestration router connecting self-hosted invoicing engines to 50+ global payment processors with smart retries.



- **[Bigcapital (`bigcapitalhq/bigcapital`)](https://github.com)**  

  AGPL-3.0 self-hosted double-entry accounting and invoicing software offering headless REST APIs, multi-currency billing, credit notes, and financial reporting.



- **[Stripe-compatible / Self-Hosted Billing Starters (`topics/billing-system`)](https://github.com)**  

  Open-source Next.js, FastAPI, and Go billing boilerplates integrating webhook idempotency, tax calculation, and automated PDF receipt generation.



### Additional Strong Open-Source Options



- **[SolidTime (`solidtime-io/solidtime`)](https://github.com)** for an AGPL-3.0 modern Laravel/Vue time tracker engineered for agency project budgeting and billable client reporting.

- **[Dolibarr ERP/CRM (`Dolibarr/dolibarr`)](https://github.com)** for a GPL-3.0 modular PHP suite covering proposals, orders, recurring invoices, credit notes, and SEPA direct debits.

- **[Frappe Books (`frappe/books`)](https://github.com)** for a free, local-first desktop invoicing and double-entry bookkeeping app built on Electron and SQLite.

- **[WeasyPrint (`Kozea/WeasyPrint`) & Typst (`typst/typst`)](https://github.com)** for high-speed HTML/CSS and programmable markup engines generating crisp, localized PDF invoices at scale.

- **[Mustangproject (`ZUGFeRD/mustangproject`)](https://github.com)** for an Apache-2.0 Java library and CLI generating and validating hybrid PDF/A-3 + XML European e-invoices (Factur-X / ZUGFeRD / EN 16931).

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-Invoicing-Billing&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-Invoicing-Billing_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-Invoicing-Billing_growth.svg">
  </picture>
</a>
