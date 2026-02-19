# UsedPlus - Transform Your Farm Into a Real Business

<p align="center">
  <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/icon.png" alt="UsedPlus Logo" width="128" height="128">
</p>

> **Stop playing with Monopoly money. Start making real financial decisions.**

**v2.15.0** | FS25 | Multiplayer Ready | 26 Languages | 100% AI-Written | [**📥 Download Latest Release**](https://github.com/XelaNull/FS25_UsedPlus/releases)

---

> **STATUS: Development Preview** — Core features fully functional. Malfunctions and Service Truck still WIP.

---

## What Is UsedPlus?

UsedPlus brings **real financial consequences** to Farming Simulator 25:

- **Finance vehicles** with credit checks and interest rates
- **Finance buildings & placeables** - sheds, silos, production buildings
- **Finance or lease land & fields** - up to 20-year terms
- **Lease equipment** with balloon payments
- **Search for used vehicles** through agent networks
- **Negotiate prices** with sellers who have personalities
- **Build credit** through on-time payments (or destroy it by missing them)
- **Every vehicle is unique** - some are reliable workhorses, others are money-pit lemons
- **Maintain equipment** or face malfunctions

Everything connects. Your financial choices cascade through credit scores, equipment reliability, and seller relationships.

<p align="center">
  <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/screenshots/used_plus_finances.png" alt="Finance Manager Dashboard" width="90%">
  <br><em>Finance Manager Dashboard - Your central hub for all deals, credit, and payments</em>
</p>

---

## Quick Navigation

### Getting Started
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/lightbulb.png" width="20" align="absmiddle"> [[Installation]]
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/lightbulb.png" width="20" align="absmiddle"> [[Quick Start Guide]]

### Core Features
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/credit_score.png" width="20" align="absmiddle"> [[Credit Scoring]] - Your 300-850 score gates everything
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/finance.png" width="20" align="absmiddle"> [[Vehicle Financing]] - 1-15 year terms, credit-based rates
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/lease.png" width="20" align="absmiddle"> [[Vehicle Leasing]] - Lower payments, balloon at end
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/cash.png" width="20" align="absmiddle"> [[Land Financing]] - Up to 20 years for fields
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/finance.png" width="20" align="absmiddle"> [[Building Financing]] - Finance sheds, silos, all placeables
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/search.png" width="20" align="absmiddle"> [[Used Marketplace]] - Agent-based buying and selling
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/trade_in.png" width="20" align="absmiddle"> [[Trade-In System]] - 50-65% instant value

### Advanced Features
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/inspect.png" width="20" align="absmiddle"> [[Vehicle DNA]] - Lemons, workhorses, and legendaries
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/handshake.png" width="20" align="absmiddle"> [[Negotiation System]] - Weather affects outcomes
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/fsk_warning.png" width="20" align="absmiddle"> [[Malfunctions]] - 15+ failure types from neglect
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/fsk_diagnostics.png" width="20" align="absmiddle"> [[OBD Scanner]] - Field diagnostics tool
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/vehicle.png" width="20" align="absmiddle"> [[Service Truck]] - Restore reliability ceiling

### Compatibility
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/sys_engine.png" width="20" align="absmiddle"> [[RVB Integration]] - Real Vehicle Breakdowns
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/fsk_tire.png" width="20" align="absmiddle"> [[UYT Integration]] - Use Up Your Tyres
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/agent.png" width="20" align="absmiddle"> [[Other Mod Compatibility]]

### Reference
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/lightbulb.png" width="20" align="absmiddle"> [[Settings and Configuration]]
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/lightbulb.png" width="20" align="absmiddle"> [[Console Commands]]
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/lightbulb.png" width="20" align="absmiddle"> [[FAQ]]
- <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/lightbulb.png" width="20" align="absmiddle"> [[For Mod Developers]]

---

## The Numbers

| Metric | Value |
|--------|-------|
| **Lines of Code** | **139,779** (63,430 Lua • 71,749 XML • 4,600 JS) |
| **Total Files** | **350** (126 Lua • 75 XML • 50 icons • 59 textures • 10 3D models) |
| **Custom Dialogs** | **39** across 6 feature categories |
| **Manager Classes** | **10** orchestrating game systems |
| **Network Events** | **13** for multiplayer sync |
| **Specializations** | **11** for maintenance systems |
| **Utilities** | **13** shared logic modules |
| **Translation Keys** | **1,998** keys in **26 languages** |
| **Development** | **5 months** (Nov 2025 - present) • 100% AI-written |

<details>
<summary><b>Detailed Architecture</b></summary>

**Largest Components:**
- ModCompatibility (1,711 lines) - Handles integration with other mods
- UsedPlusMaintenance (1,221 lines) - Core maintenance system
- FinanceManager (967 lines) - Finance deal orchestration
- VehicleSaleManager (931 lines) - Marketplace system

**Dialog Categories:**
- Finance System (7) • Marketplace - Buying (8) • Marketplace - Selling (5)
- Maintenance & Repair (6) • Service Truck (2) • Purchase System (3)

**Tool Scripts:**
- 17 development tools for building, validation, translation, and statistics

</details>

---

## The Story

This mod was written **100% by AI**. Not a single line of code was written by a human - only reviewed.

Every function, every dialog, every network event, every XML layout - all generated by **Claude** (developer) with UX review by **Samantha** (co-creator) through Anthropic's Claude Code.

---

## Links

- [GitHub Repository](https://github.com/XelaNull/FS25_UsedPlus)
- [Report Issues](https://github.com/XelaNull/FS25_UsedPlus/issues)
- [Changelog](https://github.com/XelaNull/FS25_UsedPlus/blob/master/CHANGELOG.md)
