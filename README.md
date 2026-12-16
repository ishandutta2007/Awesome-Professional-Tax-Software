<p align="center">
  <img src="assets/banner.svg" alt="Awesome Professional Tax Software Banner" width="100%"/>
</p>

<p align="center">
  <!-- Left badges -->
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <!-- Right badge -->
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome-Professional-Tax-Software

## Top Professional Tax Software Ecosystem


**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Professional Tax Preparation, Practice Management & Self-Hosted Tax Engines*  

**Last updated: March 2026**


This repository tracks notable **SaaS platforms** and **open-source projects** for **Professional Tax Software**. These tools help tax preparers and CPA firms prepare individual and business returns, manage client workflows, and stay current with ever-changing tax codes—replacing manual data entry and disconnected spreadsheets with integrated preparation and compliance workflows.



**Examples** include Intuit ProSeries/Lacerte, Thomson Reuters UltraTax CS, Wolters Kluwer CCH Axcess Tax, Drake Tax, TaxSlayer Pro, Canopy, TaxDome, Karbon, Avalara, Sovos, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has a **small but genuinely interesting open-source presence**, concentrated at the **individual tax preparation** layer rather than the professional firm workflow layer. **SelfTax** is the standout: an AGPL-3.0 Chrome extension that performs deterministic, auditable tax calculations locally in the browser—no AI touches the math—and auto-fills free IRS filing sites . The gap versus professional SaaS is enormous: no open-source project handles multi-entity consolidated returns, e-file transmission with PTIN/EFIN credentials, practice management, or the form coverage that UltraTax CS and CCH Axcess provide . Professional firms needing those capabilities will not find an open-source replacement.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)
- [Support](#support)
- [Star History](#star-history)


---

## 🎯 Sector Overview & Market Dynamics

The **Professional Tax Software market** is estimated at **$12–15B globally (2026)**, growing at ~8–10% CAGR driven by regulatory complexity, e-filing mandates, and cloud migration. The sector is **highly concentrated** (winner-take-most dynamics): the top 3 vendors (Thomson Reuters, Wolters Kluwer, Intuit) control **~65–70% of professional firm revenue**, with UltraTax CS alone holding ~22% unit share. High switching costs (data migration, form libraries, e-file credentials), regulatory moats, and entrenched workflow integrations create massive barriers to entry—making this a classic oligopoly rather than a fragmented market.

---

## ☁️ SaaS/Hosted Platforms

The table below is sorted by **company size (revenue/valuation)** descending. Pricing reflects the **lowest generally available starting tier** for professional firm use (not individual/self-employed tiers). Free tier/trial details are specific to each vendor's current public offering.

| Rank | Product | Company Size (Revenue/Valuation) | Category | Pricing (Starting Tier) | Free Tier / Trial Limit | Best For |
|------|---------|----------------------------------|----------|-------------------------|------------------------|----------|
| 1 | **Thomson Reuters UltraTax CS** | **~$6.8B** (TR Tax & Accounting segment FY2024) | Professional Tax Prep | **$761/firm/month** (CS Professional Suite Tax profile, minimum) | **30-day free trial**; full platform access, no client limits during trial | Mid–large firms with multi-entity, multi-state, specialist returns |
| 2 | **Wolters Kluwer CCH Axcess Tax** | **~$5.2B** (WK Tax & Accounting FY2024) | Cloud-Native Professional Tax | **$1,164/yr** (Tax Essentials 10: 10 authorizations, then pay-per-return) | **30-day free trial**; sandbox environment with sample data | Firms 15+ wanting single-vendor cloud ecosystem |
| 3 | **Intuit ProSeries Tax** | **~$14.4B** (Intuit total FY2024; ProSeries est. ~$400M+) | Professional Tax Prep | **$409/yr** (ProSeries Basic, 1040 + state) | **No free tier**; 60-day money-back guarantee only | Small firms wanting affordable Intuit ecosystem |
| 4 | **Intuit Lacerte** | **~$14.4B** (Intuit total; Lacerte est. ~$300M+) | High-End Professional Tax | **~$1,800/yr** (quote-only; ~$150/return equivalent) | **No free tier**; 60-day money-back guarantee only | Firms needing more depth than ProSeries |
| 5 | **Avalara** | **~$1.1B** (FY2024 revenue; ~$10B+ valuation) | Indirect Tax Automation | **$69/mo** (self-service starter, up to 100 transactions) | **Free tier**: up to **25 transactions/mo** forever (US sales tax only) | SMBs needing self-service sales tax + e-invoicing |
| 6 | **Sovos** | **~$600M+** (est. revenue; PE-backed, ~$2B+ valuation) | Indirect Tax / E-Invoicing | **Custom quote only** (volume/jurisdiction/module based) | **No free tier**; 30-day pilot/sandbox by request | Multinationals with complex ERP + cross-border mandates |
| 7 | **Drake Tax** | **~$180M+** (est. revenue; private) | Value Professional Tax | **$495/yr** (Drake Tax 2024, unlimited 1040 + 50 state) | **No free tier**; 30-day demo license (no e-file) | Price-sensitive solo/small firms |
| 8 | **TaxSlayer Pro** | **~$120M+** (est. revenue; private) | All-Inclusive Pro Tax | **$1,495/yr** (flat, unlimited federal + state) | **No free tier**; 15-day trial (prep only, no e-file) | Solo/small firms with straightforward 1040-heavy practice |
| 9 | **TaxDome** | **~$80M+** (ARR 2024; ~$500M+ valuation) | Practice Management | **$1,500/yr** (150 active clients, 20 team members) | **14-day free trial**; full features, up to 10 clients | Firms wanting CRM, portal, workflow, e-sign in one |
| 10 | **Canopy** | **~$60M+** (ARR 2024; ~$400M+ valuation) | Practice Management | **$888/yr/user** (Standard: $74/mo billed annually) | **14-day free trial**; full feature access | Growing firms wanting all-in-one practice suite |
| 11 | **Karbon** | **~$50M+** (ARR 2024; ~$350M+ valuation) | Practice Management | **$708/yr/user** (Team: $59/mo billed annually) | **14-day free trial**; full feature access | Bookkeeping/advisory firms on email + recurring work |

> **Notes on Pricing & Trials**  
> - **UltraTax CS**: $761/mo is the *CS Professional Suite Tax profile* minimum; Full Service profile ($761) includes UltraTax + Document + Practice Management. Per-return pricing available for low-volume firms.  
> - **CCH Axcess Tax Essentials**: Published tiers: 100 auths $2,814; 200 auths $4,039; 400 auths $5,264; PPR $1,164 (10 auths then pay-per-return). Main platform is quote-only.  
> - **Drake Tax**: Unlimited clients, unlimited e-file of 94x/W-2/1099 included. Business returns $74.99 each. Drake Tax Online (cloud) starts at $299/first user.  
> - **TaxDome**: Shifted to per-active-client pricing Nov 2026. Extra accounts $12–$6 at renewal depending on pack, or $15 on-demand.  
> - **Avalara Free Tier**: 25 transactions/month forever, US only, no exemption certificates, no international. Paid plans start at $69/mo for 100 transactions.  
> - **Sovos**: No public pricing; custom per transaction volume, jurisdictions, modules, ERP integration scope.  
> - **Practice Management (TaxDome/Canopy/Karbon)**: All offer 14-day full-feature trials. No permanent free tiers.

---

## 🔓 Open-Source GitHub Projects

Sorted by **GitHub_Stars (descending)**. Each entry includes a live Stars_Badge linking to the stargazers page. These projects focus on **individual/self-employed tax calculation**, not professional firm workflows.

| GitHub_Stars | Project | Language | Description | License |
|-------|---------|----------|-------------|---------|
| <a href="https://github.com/YutHelloWorld/personal-income-tax-calculator/stargazers"><img src="https://img.shields.io/github/stars/YutHelloWorld/personal-income-tax-calculator?style=social&color=white" alt="Stars"></a> | **[personal-income-tax-calculator](https://github.com/YutHelloWorld/personal-income-tax-calculator)** (127 ⭐) | JavaScript/React | 2019 Chinese individual income tax calculator with Material UI. Web demo available. | Unlicensed |
| <a href="https://github.com/selftax/selftax/stargazers"><img src="https://img.shields.io/github/stars/selftax/selftax?style=social&color=white" alt="Stars"></a> | **[selftax](https://github.com/selftax/selftax)** (10 ⭐) | TypeScript | **AI-powered individual tax prep Chrome extension (AGPL-3.0)**. AI parses documents only; all math is deterministic, auditable pure functions. Local-first PII redaction. Auto-fills IRS Free File. Supports W-2, Schedule E, Schedule D, itemized deductions, CTC, dependent care, QBI (TY2025). | AGPL-3.0 |
| <a href="https://github.com/kddnewton/taxes/stargazers"><img src="https://img.shields.io/github/stars/kddnewton/taxes?style=social&color=white" alt="Stars"></a> | **[taxes](https://github.com/kddnewton/taxes)** (3 ⭐) | TypeScript | US federal income tax calculator library. Programmatic API for tax computation. Archived (2026). | MIT |
| <a href="https://github.com/jkeenan/p5-Business-Tax-US-Form_1040-Worksheets/stargazers"><img src="https://img.shields.io/github/stars/jkeenan/p5-Business-Tax-US-Form_1040-Worksheets?style=social&color=white" alt="Stars"></a> | **[p5-Business-Tax-US-Form_1040-Worksheets](https://github.com/jkeenan/p5-Business-Tax-US-Form_1040-Worksheets)** (2 ⭐) | Perl | IRS Form 1040 worksheets calculations in Perl 5. | Other |
| <a href="https://github.com/blacklinksin-dotin/2026-us-llc-vs-scorp-tax-calculator/stargazers"><img src="https://img.shields.io/github/stars/blacklinksin-dotin/2026-us-llc-vs-scorp-tax-calculator?style=social&color=white" alt="Stars"></a> | **[2026-us-llc-vs-scorp-tax-calculator](https://github.com/blacklinksin-dotin/2026-us-llc-vs-scorp-tax-calculator)** (1 ⭐) | JavaScript | 2026 US 50-State LLC vs S-Corp tax comparison, Form 1040-ES, commercial insurance dataset. | Unlicensed |

> **⚠️ Critical Scope Note**: No open-source project provides professional tax firm capabilities—multi-entity consolidated returns, e-file transmission with PTIN/EFIN credentials, practice management, or the form coverage of UltraTax CS or CCH Axcess. The above are **individual-filer tools**, not professional platforms. Professional firms should treat this as commercial software procurement, not open-source integration.

---

## 🛠 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ Star the repo if you find it useful!

---

## ⚠️ Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Critical scope note**: No open-source project provides professional tax firm capabilities—multi-entity consolidated returns, e-file transmission with PTIN/EFIN credentials, practice management, or the form coverage of UltraTax CS or CCH Axcess. **SelfTax** is an individual-filer tool, not a professional platform.
- **Pricing models vary dramatically**: Drake's price is a top like for 86% of its users; UltraTax and Lacerte prices are top dislikes for 80%+. CCH Axcess Tax Essentials publishes real numbers ($1,164–$5,264) while the main platform is quote-only. TaxDome shifted to per-client pricing while Karbon and Canopy remain per-user. Evaluate total cost against your actual return mix.
- **Form coverage is the hidden differentiator**: UltraTax CS's 92.1% "every form I needed" score is what firms pay for. A cheaper package lacking a needed form is the most expensive package of all.
- **Avalara vs. Sovos pricing is not directly comparable**: Avalara publishes transaction-based e-invoicing pricing with no per-country/per-entity fees; Sovos pricing is custom and driven by transaction volume, jurisdictions, modules, and ERP integration. Model both against your actual volumes and country count over the contract term.
- **TaxDome's activity definition has inconsistencies**: As of Nov 2026, the help center says client logins don't count and an invoice counts once paid; the pricing page lists "logging in" and "receiving an invoice" as activity. Clarify in writing before renewal.

---

## ❤️ Support

If this curated list saves you research time or helps you evaluate professional tax software, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** to create your own curated list
- 📢 **Sharing** with colleagues in tax, accounting, or finance
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list updated and comprehensive. Thank you! 🙏

---

## 📈 Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Professional-Tax-Software&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Professional-Tax-Software&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Professional-Tax-Software&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Professional-Tax-Software&type=date&legend=top-left)

---

**Made for tax preparers, CPA firm owners, and finance teams evaluating professional tax software and practice management infrastructure.**  
Let's be honest about the gap between professional tax SaaS depth and open-source individual-filer tools.
