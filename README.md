# Awesome-Working-Capital-Cash-Management

# Top Working Capital & Cash Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cash Positioning, Liquidity Forecasting & Working Capital Optimization*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Working Capital & Cash Management**. These tools help finance and treasury teams gain real-time visibility into cash positions, forecast liquidity, manage FX exposure, optimize receivables and payables, and make data-driven decisions about short-term funding and investment.

**Examples** include SAP Working Capital Management, Kyriba, Trovata, HighRadius, Taulia, C2FO, GTreasury, Coupa Treasury, PrimeRevenue, Tesorio, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted treasury operations, transparent cash forecasting, and privacy-respecting financial data management—ideal for finance teams, CFOs, and developers building vendor-neutral treasury systems without per-seat SaaS pricing or data lock-in.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[SAP Working Capital Management](https://www.sap.com/)**  
  Enterprise-grade treasury and working capital suite integrated with SAP S/4HANA, covering cash positioning, liquidity forecasting, bank relationship management, and working capital analytics.

- **[Kyriba](https://www.kyriba.com/)**  
  Cloud treasury management platform serving 2,500+ organizations; covers cash visibility, payments, FX risk, bank connectivity, and working capital optimization with AI-driven forecasting.

- **[Trovata](https://www.trovata.io/)**  
  Modern treasury and cash management platform with direct bank API connectivity, automated cash reporting, multi-bank cash positioning, and forecasting designed for high-growth companies.

- **[HighRadius](https://www.highradius.com/)**  
  Autonomous finance platform focused on order-to-cash and treasury management, with AI-powered receivables, collections, cash application, and cash forecasting capabilities.

- **[Taulia](https://taulia.com/)**  
  Supply chain finance and working capital management platform (SAP company) connecting buyers and suppliers for early payment programs, dynamic discounting, and receivables finance.

- **[C2FO](https://c2fo.com/)**  
  Working capital marketplace connecting suppliers seeking early payment with buyers and investors willing to fund at competitive rates; over $300B in cumulative funding volume.

- **[GTreasury](https://www.gtreasury.com/)**  
  Cloud treasury management system for cash visibility, risk management, payments, and hedge accounting; serves corporations across North America, EMEA, and APAC.

- **[Coupa Treasury](https://www.coupa.com/)**  
  Treasury module within the Coupa Business Spend Management platform, integrating cash management, payments, and working capital optimization with procurement and payables.

- **[PrimeRevenue](https://primerevenue.com/)**  
  Supply chain finance platform enabling buyers to offer early payment to suppliers through a multi-funding source model; processes billions in annual volume.

- **[Tesorio](https://www.tesorio.com/)**  
  AI-powered cash flow performance platform for finance teams, with automated cash forecasting, collections acceleration, and working capital analytics.

## Open-Source GitHub Projects

- **[Treasury for Claude Code (Enterprise DNA)](https://github.com/Enterprise-DNA-OS/treasury-for-claude-code)**  
  Open-source treasury system built as a PostgreSQL database with Claude Code agent commands; performs weekly treasury operations (cash positioning, 13-week forecasting, FX cover, facilities, counterparties) without a web front end; designed for multi-entity, multi-currency groups with bank connectivity and no per-seat fees .

- **[GnuCash](https://github.com/Gnucash/gnucash)**  
  Mature open-source double-entry accounting application with bank/liability/expense accounts, small-business accounting (A/R, A/P, invoicing), QIF/OFX import, scheduled transactions, and reporting; available as a portable app for Windows, macOS, and Linux .

- **[dubbl](https://github.com/dubbl-org/dubbl)**  
  Full-featured open-source alternative to Xero and QuickBooks with double-entry bookkeeping, invoicing, bills, banking reconciliation, expense management, budgets, multi-currency, audit trail, and 25+ financial reports; API-first with MCP server for AI agent integration; Apache 2.0 licensed .

- **[ftern](https://github.com/arsalanpardesi/ftern)**  
  Open finance engine for FP&A with dimensional driver models, double-entry ledger, three-statement plans (income statement, balance sheet, cash flow), 27 financial operators including cash forecasting and debt schedules; exact decimal money handling with hash-chained audit log; runs locally as a single DuckDB file .

- **[PHP Ledger](https://github.com/phpledger/phpledger)**  
  Self-hostable accounting software for small businesses with receivables, payables, cash and bank account tracking, projected cash balance visibility, trial balance, P&L, and balance sheet; PHP 8.2+ with MySQL/MariaDB; AGPL-3.0 licensed .

- **[Ledgerloop](https://github.com/DylanMerigaud/ledgerloop)**  
  Open-source procure-to-pay workflow with deterministic invoice matching against purchase orders, approval engine with human gates, and AI used only for PDF extraction and investigation recommendations; payment decisions are exact and repeatable code, never a model's guess .

- **[Ledgic](https://github.com/alihdrndm/ledgic)**  
  Open-source accounts-payable automation with AI invoice extraction, three-way matching, fraud screening, and touchless posting to QuickBooks or NetSuite; includes a RAG copilot with clause-level citations and an MCP server; Next.js + FastAPI + Supabase .

- **[Trade Vault](https://github.com/MAVUNDL/Trade-Vault-Banking-System)**  
  P2P supply chain finance platform with shadow ledger pattern, investors funding corporate shipments in real-time; features double-entry accounting, atomic transactions, JWT security, and a Next.js dashboard; Java 25 + Spring Boot 4 + PostgreSQL .

### Additional Strong Open-Source Options

- **webERP** — Complete web-based open-source ERP with accounts receivable, payables, and cash management modules; suitable for small to mid-sized businesses seeking an all-in-one system .
- **BrassLedger** — Open-source cross-platform accounting and business management system with general ledger, receivables, payables, payroll, and reporting; currently in pre-release (v0.1.0-pre.6) and not yet production-ready .
- **Finova** — AI-powered financial management platform with multi-currency tracking, debt management, and savings plans; geared toward freelancers and small businesses rather than corporate treasury .
- **Summit** — Open-source invoicing and finance app for freelancers and agencies with recurring transactions, P&L reporting, and aging receivables; not designed for multi-entity treasury operations .

**Frameworks for building custom systems**: Combine **Treasury for Claude Code** for agent-driven treasury operations with a PostgreSQL backend, **GnuCash** or **dubbl** for core bookkeeping and receivables/payables management, **ftern** for driver-based cash forecasting and three-statement modeling, and **PHP Ledger** for a lightweight self-hosted accounting foundation. For supply chain finance scenarios, **Trade Vault** demonstrates a shadow ledger pattern for P2P shipment funding. Use **Ledgerloop** or **Ledgic** for AP automation with deterministic payment controls.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Working capital and treasury tools handle sensitive financial data; self-hosted solutions require proper access controls, encryption, audit logging, and backup procedures.
- Open-source accounting projects vary significantly in maturity: **BrassLedger** is explicitly in pre-release and not recommended for live production use without thorough testing . **Treasury for Claude Code** is designed for a specific use case (ANZ multi-entity groups) and may require customization for other jurisdictions .
- SaaS platforms listed have their own pricing, data residency, and security certifications—verify current terms and compliance attestations before deployment.
- This list does not constitute financial or treasury advice; evaluate tools against your organization's specific regulatory and operational requirements.

---

**Made for CFOs, treasury analysts, finance teams, and developers building transparent, self-hostable cash management systems.**  
Let's make working capital and cash management more open, auditable, and accessible.
