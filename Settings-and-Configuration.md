# Settings and Configuration

Access UsedPlus settings via **ESC → Settings → UsedPlus**

## General Settings

| Setting | Options | Description |
|---------|---------|-------------|
| **Override Shop Buy/Lease** | On/Off | When ON, Buy/Lease buttons open UsedPlus dialog. Turn OFF if conflicts with other mods. |
| **Override RVB Repair** | On/Off | When ON, RVB's Repair button uses UsedPlus partial repair. Only shows if RVB installed. |

## Feature Toggles

| Setting | Default | Description |
|---------|---------|-------------|
| **Enable Financing** | On | Allow vehicle financing |
| **Enable Leasing** | On | Allow vehicle leasing |
| **Enable Land Finance** | On | Allow land financing |
| **Enable Land Lease** | On | Allow land leasing |
| **Enable Credit System** | On | Enable credit scoring (OFF = no credit checks) |
| **Enable Repair System** | On | Enable partial repair/repaint |
| **Enable Vehicle Sales** | On | Enable agent-based vehicle sales |

## Difficulty Settings

| Setting | Range | Default | Description |
|---------|-------|---------|-------------|
| **Paint Cost Multiplier** | 0.25x - 2.0x | 1.0x | Adjust repaint pricing |
| **Malfunction Frequency** | 25% - 200% | 100% | How often malfunctions occur |
| **Base Search Success %** | 25% - 100% | 60% | Base chance of finding used vehicles |
| **Base Trade-In %** | 40% - 70% | 50% | Base trade-in value percentage |

## Difficulty Presets

Quick presets that adjust multiple settings at once:

| Preset | Interest | Costs | Malfunctions |
|--------|----------|-------|--------------|
| **Easy** | Lower | Reduced | 25% frequency |
| **Normal** | Standard | Standard | 100% frequency |
| **Challenging** | Higher | Increased | 125% frequency |
| **Hardcore** | Highest | Maximum | 200% frequency |

## Mod Compatibility Toggles

These settings only appear when the corresponding mod is detected:

| Setting | Mod | Description |
|---------|-----|-------------|
| **RVB Integration** | Real Vehicle Breakdowns | DNA affects part lifetimes |
| **UYT Integration** | Use Up Your Tyres | DNA affects tire wear |
| **AM Integration** | AdvancedMaintenance | Engine damage chaining |
| **HP Integration** | HirePurchasing | Show/hide Finance button |
| **BUE Integration** | BuyUsedEquipment | Show/hide Search button |
| **ELS Integration** | EnhancedLoanSystem | Enable/disable loan tracking |

Disabling an integration makes UsedPlus behave as if that mod isn't installed.

---

## Console Commands

For advanced users and testing. Open console with **~** (tilde).

### Finance Commands
| Command | Description |
|---------|-------------|
| `upFinance` | Open Finance Manager |
| `upCredit` | Show current credit score |
| `upSetCredit <score>` | Set credit score (admin only) |

### Debug Commands
| Command | Description |
|---------|-------------|
| `upDebug` | Toggle debug mode |
| `upStatus` | Show UsedPlus status |
| `upAdminCP` | Open Admin Control Panel (requires admin + vehicle) |

### Vehicle Commands
| Command | Description |
|---------|-------------|
| `upShowDNA` | Show DNA of current vehicle |
| `upSetDNA <value>` | Set DNA of current vehicle (admin only) |
| `upReliability` | Show reliability of current vehicle |

---

**See Also:**
- [[Console Commands]] for full command reference
- [[FAQ]] for troubleshooting
