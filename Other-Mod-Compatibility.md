# Other Mod Compatibility

> **UsedPlus plays nice with economy mods. Here's how.**

## Overview

UsedPlus integrates or coexists with popular FS25 economy mods. Some are **cooperative** (enhance each other), others are **deferential** (UsedPlus disables features to avoid conflicts).

---

## AdvancedMaintenance (AM)

**Type**: Cooperative (chain integration)

**How It Works**:
- AM tracks engine damage from lack of oil changes
- UsedPlus [[Malfunctions|malfunctions]] can trigger AM damage
- Damage chains: UsedPlus warning → ignored → AM engine damage

**Settings**: AM Integration (ON/OFF, default ON)

When enabled:
- Engine malfunctions feed AM damage model
- Oil intervals affect UsedPlus reliability
- Combined maintenance tracking

**Why**: More realistic consequences. Neglect warnings → engine seizure.

---

## HirePurchasing (HP)

**Type**: Deferential (UI hide + data display)

**How It Works**:
- HP is dedicated financing mod (more features than UsedPlus)
- UsedPlus hides Finance button when HP detected
- UsedPlus credit score displayed in HP dialogs

**Settings**: HP Integration (ON/OFF, default ON)

When enabled:
- UsedPlus Finance button hidden
- HP handles all financing
- UsedPlus credit score visible in HP
- Marketplace still works

**Why**: HP is superior for financing. UsedPlus focuses on marketplace + credit.

---

## BuyUsedEquipment (BUE)

**Type**: Deferential (feature disable)

**How It Works**:
- BUE is dedicated used equipment mod
- UsedPlus hides Search button when BUE detected
- Financing/leasing still works

**Settings**: BUE Integration (ON/OFF, default ON)

When enabled:
- UsedPlus Search button hidden
- BUE handles used search
- Credit + financing apply to BUE purchases
- Trade-ins still work

**Why**: BUE has larger database. UsedPlus adds credit + DNA.

---

## EnhancedLoanSystem (ELS)

**Type**: Deferential (feature disable + data display)

**How It Works**:
- ELS is comprehensive loan mod
- UsedPlus disables loans when ELS detected
- ELS can display UsedPlus credit score

**Settings**: ELS Integration (ON/OFF, default ON)

When enabled:
- UsedPlus loans disabled
- Credit score visible in ELS
- Vehicle features (DNA, trade-ins) still work

**Why**: ELS has better loans. UsedPlus adds credit + DNA.

---

## Compatibility Matrix

| Feature | UsedPlus Solo | + HP | + BUE | + ELS | + AM |
|---------|--------------|------|-------|-------|------|
| Vehicle Financing | ✅ | ❌ HP | ✅ | ✅ | ✅ |
| Cash Loans | ✅ | ✅ | ✅ | ❌ ELS | ✅ |
| Used Search | ✅ | ✅ | ❌ BUE | ✅ | ✅ |
| Credit Score | ✅ | ✅ Show | ✅ | ✅ Show | ✅ |
| DNA | ✅ | ✅ | ✅ | ✅ | ✅ |
| Trade-Ins | ✅ | ✅ | ✅ | ✅ | ✅ |
| Malfunctions | ✅ | ✅ | ✅ | ✅ | ✅ Chain |

---

## Recommended Combinations

**Best Overall**:
UsedPlus + HP + RVB + UYT + AM
- Each mod does what it's best at
- Full integration

**Minimalist**:
UsedPlus Solo
- Everything built-in
- Simpler

**Used Vehicle Focus**:
UsedPlus + BUE
- Large used database
- DNA + credit + trade-ins

---

## Settings

All integration toggles in **Settings** → **Mod Compatibility**:

| Setting | Default | Purpose |
|---------|---------|---------|
| RVB Integration | ON | [[RVB-Integration]] synergy |
| UYT Integration | ON | [[UYT-Integration]] tire wear |
| AM Integration | ON | Engine damage chains |
| HP Integration | ON | Better financing |
| BUE Integration | ON | Larger used database |
| ELS Integration | ON | Better loans |

---

## Troubleshooting

**"Finance Button Missing"**
- HP integration enabled but HP not installed
- Fix: Install HP or disable HP Integration

**"Two Finance Buttons"**
- HP integration disabled with HP installed
- Fix: Enable HP Integration

**"Credit Score Not in HP"**
- HP needs v1.5+ to display UsedPlus data
- Check HP version

---

## Related Pages

- [[RVB-Integration]] - Real Vehicle Breakdowns
- [[UYT-Integration]] - Tire wear
- [[Settings-and-Configuration]] - Integration toggles
- [[FAQ]] - Common questions

---

**Recommended**: Use [[RVB-Integration]] + [[UYT-Integration]] for complete simulation.
