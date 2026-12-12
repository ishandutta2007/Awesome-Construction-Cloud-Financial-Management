<p align="center">
  <img src="assets/banner.svg" alt="Awesome Construction Cloud Financial Management Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Construction-Cloud-Financial-Management/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Construction-Cloud-Financial-Management?style=flat-square" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Construction-Cloud-Financial-Management/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🏗️ Awesome Construction Cloud Financial Management

> **Curated List of Top Construction Accounting SaaS Platforms & Open-Source GitHub Projects**  
> *Focused on Construction Job Cost Accounting, Work-in-Progress (WIP) Reporting, AIA G702/G703 Progress Billing, Subcontractor Pay Apps, Retainage Tracking & Construction FP&A*  
> **Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Construction Cloud Financial Management**. These tools automate project-level job costing, Work-in-Progress (WIP) schedules, AIA G702/G703 progress billing and retainage tracking, subcontractor compliance and lien waivers, multi-entity general ledgers, and construction cash-flow forecasting across general contractors, civil/infrastructure builders, and specialty subcontractors.

**Open-source emphasis**: Dedicated open-source construction-accounting-only repositories are uncommon because job costing, retainage, and contractor billing are typically implemented as specialized modules inside full-featured open-source ERPs and financial suites; therefore, this section is expanded with open-source ERP/job-costing platforms (`ERPNext`, `Odoo`, `iDempiere`, `Dolibarr`, `Tryton`), open-source accounting & invoicing engines (`Akaunting`, `Invoice Ninja`, `Bigcapital`, `Frappe Books`), construction FP&A & WIP analytics workspaces (`Apache Superset`, `Metabase`, `Grist`), and OCR invoice/lien-waiver automation tools (`n8n`, `PaddleOCR`, `Paperless-ngx`).

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [🏢 SaaS/Hosted Platforms](#-saashosted-platforms)
- [💻 Open-Source GitHub Projects](#-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

- **Estimated Market Size:** The global construction accounting software market was valued at approximately **$2.6 billion in 2025** and **$2.8 billion in 2026**, growing at a **6.3%–6.6% CAGR** toward **$4.8–$5.0 billion by the mid-2030s**.
- **Market Structure:** The sector is **moderately concentrated at the enterprise tier**—where leaders like Procore, Sage, Trimble (Viewpoint), Oracle, and Acumatica command over 35% of organized market share—while remaining **highly fragmented at the SME tier**, where many small and mid-sized contractors still rely on spreadsheets or generic accounting tools.

---

## 🏢 SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Trimble Viewpoint Vista](https://viewpoint.com)** | Enterprise construction accounting and operations ERP delivering comprehensive job costing, equipment costing, payroll, and project controls for commercial and heavy civil contractors. | Starts at ~$150+/user/month (quote-based; plus implementation fees equal to or exceeding first-year license) | No free tier or self-service trial; guided live demo available upon sales request | ~$3.59B annual revenue (Trimble Inc. FY25) / ~$18.64B market cap |
| **[Sage Intacct Construction](https://sage.com)** | Cloud-native construction financial management platform featuring dimensional job costing, automated WIP reporting, AIA progress billing, and multi-entity consolidation. | Starts at ~$9,000–$11,000/year (base core financials, single user); construction bundles average $20,000–$35,000+/year | No self-service free trial; partner-guided 30-day trial environments / demo sandboxes available | ~$3.28B (£2.51B) annual revenue (The Sage Group plc FY25) |
| **[Procore Construction Financials](https://procore.com)** | Collaborative construction financial suite connecting real-time field budgets, commitments, change orders, subcontractor invoicing, and ERP accounting syncs. | Starts at ~$4,500–$10,000+/year (based on Annual Construction Volume, unlimited users) | Free forever for invited subcontractors/collaborators & free Construction Network / Bid Board access; no self-serve full-platform trial | ~$1.32B annual revenue (FY25) / ~$11.31B market cap |
| **[Acumatica Construction Edition](https://acumatica.com)** | True cloud ERP engineered for contractors with integrated job cost accounting, project management, payroll, retainage tracking, and mobile field expense capture. | Starts at ~$6,400/year (general) or <$1,500/month (~$18,000/year) for targeted construction bundles | No self-service free trial; personalized live demos and guided test environments via VARs | $2B valuation (acquired by Vista Equity Partners, May 2025) |
| **[Foundation Software](https://foundationsoft.com)** | Cloud-hosted construction accounting platform purpose-built for job costing, certified/union payroll, AIA billing, and over/under billing WIP schedules. | Starts at ~$500/month (modular pricing based on user count and add-ons) | No self-service free trial; personalized live software demo available upon request | >$200M annual revenue / >$2B target valuation |
| **[Buildertrend Financials](https://buildertrend.com)** | Cloud financial and project management platform for residential builders and remodelers featuring job-cost budgets, client invoicing, POs, and QuickBooks/Xero sync. | Starts at ~$299–$499/month (Essential tier, flat-rate with unlimited users and projects) | No free tier or self-service free trial; guided software demos hosted by sales team | ~$100M–$500M est. annual revenue (>$100M ARR) |
| **[Briq](https://briq.com)** | AI-powered construction financial automation and FP&A platform automating AP invoice capture, job-cost coding, WIP forecasting, and cash-flow modeling. | Starts at ~$1,750+/month (quote-based by workflow/data volume) | No free tier or self-service free trial; personalized product demo and consultation | $150M valuation (Series B extension, Jan 2024) |
| **[CMiC Financials](https://cmicglobal.com)** | Single-database enterprise construction ERP unifying core accounting, job cost ledgers, subcontractor management, and capital project controls. | Starts at ~$100/user/month (~$50,000–$150,000+/year annual software spend) | No free tier or self-service free trial; tailored software demo upon request | ~$75M–$140M est. annual revenue |
| **[Jonas Construction Software](https://jonasconstruction.com)** | Integrated construction and service management accounting ERP covering job costing, inventory, equipment tracking, and service billing for specialty trades. | Starts at ~$150–$249+/user/month (modular quote-based pricing) | No free tier or self-service free trial; customized live product demos upon request | ~$10M–$100M+ est. division revenue (Constellation Software parent: ~$11B–$13B) |
| **[RedTeam Flex](https://redteam.com)** | Commercial construction financial and project management platform unifying preconstruction estimates, commitments, change management, and AIA-style progress billing. | Starts at ~$500/month (~$10,000/year base, unlimited users/projects) | 30-day free trial on RedTeam Go (no credit card); guided demo only for RedTeam Flex | ~$18.5M–$19.1M est. ARR |

---

## 💻 Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[n8n](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Workflow automation engine for orchestrating subcontractor invoice approvals, COI expiration alerts, and automated ERP-to-BI financial syncs.

- **[PaddleOCR](https://github.com/PaddlePaddle/PaddleOCR)** [![GitHub_Stars](https://img.shields.io/github/stars/PaddlePaddle/PaddleOCR?style=social&color=white)](https://github.com/PaddlePaddle/PaddleOCR/stargazers)  
  Multilingual OCR toolkit for extracting line-item costs from scanned supplier receipts, material tickets, and subcontractor pay applications.

- **[Apache Superset](https://github.com/apache/superset)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/superset?style=social&color=white)](https://github.com/apache/superset/stargazers)  
  Enterprise-ready open-source BI workspace ideal for building live Work-in-Progress (WIP) over/under-billing schedules, job margin variance, and cash-flow dashboards.

- **[NocoDB](https://github.com/nocodb/nocodb)** [![GitHub_Stars](https://img.shields.io/github/stars/nocodb/nocodb?style=social&color=white)](https://github.com/nocodb/nocodb/stargazers)  
  Open-source no-code relational database workspace for building custom Schedule of Values (SOV) trackers, change-order logs, and lien-waiver approval matrices.

- **[Odoo (Accounting, Projects & Analytic Costing)](https://github.com/odoo/odoo)** [![GitHub_Stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  Modular open-source business suite offering analytic project accounting, vendor bill OCR, subcontractor purchase orders, timesheet labor costing, and financial reporting.

- **[Metabase](https://github.com/metabase/metabase)** [![GitHub_Stars](https://img.shields.io/github/stars/metabase/metabase?style=social&color=white)](https://github.com/metabase/metabase/stargazers)  
  Self-service open-source analytics platform enabling construction controllers and project managers to monitor committed costs, budget-vs-actuals, and AP aging.

- **[Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx)** [![GitHub_Stars](https://img.shields.io/github/stars/paperless-ngx/paperless-ngx?style=social&color=white)](https://github.com/paperless-ngx/paperless-ngx/stargazers)  
  Self-hosted OCR document archive for organizing supplier material invoices, subcontractor certificates of insurance (COIs), permits, and signed lien waivers.

- **[ERPNext (Frappe Construction & Accounting)](https://github.com/frappe/erpnext)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  Full-featured open-source ERP supporting project-level job costing, Bills of Quantities (BOQ), milestone/progress billing, subcontracting, material requests, and multi-company general ledgers.

- **[Appsmith](https://github.com/appsmithorg/appsmith)** [![GitHub_Stars](https://img.shields.io/github/stars/appsmithorg/appsmith?style=social&color=white)](https://github.com/appsmithorg/appsmith/stargazers)  
  Open-source low-code platform for building custom mobile field purchase-order request, material-receiving, and subcontractor pay-app portals.

- **[Budibase](https://github.com/budibase/budibase)** [![GitHub_Stars](https://img.shields.io/github/stars/budibase/budibase?style=social&color=white)](https://github.com/budibase/budibase/stargazers)  
  Open-source internal-tools builder for creating field expense approvals, equipment-costing forms, and project budget dashboards.

- **[OpenProject](https://github.com/opf/openproject)** [![GitHub_Stars](https://img.shields.io/github/stars/opf/openproject?style=social&color=white)](https://github.com/opf/openproject/stargazers)  
  Leading open-source project management platform featuring Work Breakdown Structures (WBS), budget and unit-cost tracking, labor time logging, and Earned Value management.

- **[Grist](https://github.com/gristlabs/grist-core)** [![GitHub_Stars](https://img.shields.io/github/stars/gristlabs/grist-core?style=social&color=white)](https://github.com/gristlabs/grist-core/stargazers)  
  Modern open-source relational spreadsheet-database hybrid with Python formulas—ideal for collaborative WIP schedules, retainage calculators, and job-cost forecasting.

- **[Invoice Ninja](https://github.com/invoiceninja/invoiceninja)** [![GitHub_Stars](https://img.shields.io/github/stars/invoiceninja/invoiceninja?style=social&color=white)](https://github.com/invoiceninja/invoiceninja/stargazers)  
  Open-source quote-to-cash, progress invoicing, and expense-tracking platform supporting project tasks, partial/milestone billing, and vendor purchase orders.

- **[Akaunting](https://github.com/akaunting/akaunting)** [![GitHub_Stars](https://img.shields.io/github/stars/akaunting/akaunting?style=social&color=white)](https://github.com/akaunting/akaunting/stargazers)  
  Free, open-source online accounting software with project-costing extensions, vendor bill tracking, expense claims, and client progress invoicing.

- **[Dolibarr ERP & CRM](https://github.com/Dolibarr/dolibarr)** [![GitHub_Stars](https://img.shields.io/github/stars/Dolibarr/dolibarr?style=social&color=white)](https://github.com/Dolibarr/dolibarr/stargazers)  
  Lightweight, modular open-source ERP and accounting platform supporting project profitability tracking, supplier purchase orders, deposit/progress invoicing, and bank reconciliation.

- **[Beancount](https://github.com/beancount/beancount)** [![GitHub_Stars](https://img.shields.io/github/stars/beancount/beancount?style=social&color=white)](https://github.com/beancount/beancount/stargazers)  
  Plain-text, Git-versioned double-entry accounting system ideal for programmatic job-cost auditing and reproducible financial reporting.

- **[Kimai](https://github.com/kimai/kimai)** [![GitHub_Stars](https://img.shields.io/github/stars/kimai/kimai?style=social&color=white)](https://github.com/kimai/kimai/stargazers)  
  Self-hosted time-tracking and labor-costing web app ideal for tracking field crew hours across multiple job sites, cost codes, and burden rates.

- **[Frappe Books](https://github.com/frappe/books)** [![GitHub_Stars](https://img.shields.io/github/stars/frappe/books?style=social&color=white)](https://github.com/frappe/books/stargazers)  
  Free, open-source desktop accounting software for small contractors and specialty trades needing simple double-entry bookkeeping and invoicing.

- **[Bigcapital](https://github.com/bigcapitalhq/bigcapital)** [![GitHub_Stars](https://img.shields.io/github/stars/bigcapitalhq/bigcapital?style=social&color=white)](https://github.com/bigcapitalhq/bigcapital/stargazers)  
  Modern open-source core accounting and financial reporting platform featuring double-entry general ledger, project tracking, multi-currency support, and real-time cash-flow statements.

- **[iDempiere](https://github.com/idempiere/idempiere)** [![GitHub_Stars](https://img.shields.io/github/stars/idempiere/idempiere?style=social&color=white)](https://github.com/idempiere/idempiere/stargazers)  
  Enterprise-grade open-source ERP/CRM/SCM suite featuring multi-currency project accounting, work orders, asset/equipment depreciation, and auditable financial ledgers.

- **[Tryton](https://github.com/tryton/tryton)** [![GitHub_Stars](https://img.shields.io/github/stars/tryton/tryton?style=social&color=white)](https://github.com/tryton/tryton/stargazers)  
  Modular, three-tier open-source enterprise business platform featuring strict double-entry analytic accounting, project cost tracking, purchase management, and multi-currency ledgers.

**Frameworks for building custom systems**: Combine **ERPNext / Odoo** (job costing, commitments & general ledger), **Grist** (WIP & retainage schedules), **Paperless-ngx + PaddleOCR** (AP invoice & COI capture), **n8n** (automated approvals), and **Apache Superset / Metabase** (executive job-margin BI) for a sovereign Construction Cloud Financial Management stack.

---

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit a PR with a short explanation.

---

## ⚠️ Disclaimer

This list is for informational purposes only. Verify pricing, free-tier/trial limits, and compliance features directly with each vendor or project before making procurement decisions.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Construction-Cloud-Financial-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Construction-Cloud-Financial-Management&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Construction Cloud Financial Management**! If you found this curated list helpful:

- ⭐ **Star** this repository
- 🍴 **Fork** it to customize for your team
- 📢 **Share** it with fellow construction controllers, CFOs, and engineers
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
