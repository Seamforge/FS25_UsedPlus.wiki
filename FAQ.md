# Frequently Asked Questions

## General

### What is UsedPlus?
UsedPlus is a comprehensive financial and marketplace mod for Farming Simulator 25. It adds realistic vehicle financing, leasing, a used vehicle marketplace, credit scoring, and vehicle maintenance systems.

### Is UsedPlus compatible with multiplayer?
Yes! UsedPlus is fully multiplayer compatible with server-authoritative networking. All financial transactions sync across clients.

### Does UsedPlus work with existing savegames?
Yes. You can add UsedPlus to an existing savegame. New vehicles will get DNA assigned, and you'll start with 650 credit.

### Can I remove UsedPlus from a savegame?
Yes, but you'll lose all UsedPlus-specific data (loans, credit score, DNA values). The game will continue without issues.

---

## Financing & Credit

### Why can't I get a 15-year loan?
Longer loan terms require better credit:
- 1-5 years: Any credit (300+)
- 6-10 years: Fair credit (650+)
- 11-15 years: Good credit (700+)

### Why is my interest rate so high?
Your credit score directly affects interest rates. Very Poor credit (<600) adds +3% to the base rate. Build credit by making on-time payments.

### What happens if I miss a payment?
- Your credit score drops by **25 points**
- After multiple missed payments, assets may be seized
- Seized assets drop your credit by **100 points**

### Can I pay off loans early?
Yes! Early payoff saves interest and gives you a **+50 credit score bonus**.

---

## Used Marketplace

### How do I find used vehicles?
1. Go to the Shop
2. Select any vehicle
3. Press **U** or click "Search Used"
4. Choose an agent tier

### What's the difference between agent tiers?
| Tier | Cost | Discount | Selection |
|------|------|----------|-----------|
| Local | $500 | 5-15% | Small |
| Regional | $2,000 | 10-25% | Medium |
| National | $5,000 | 20-35% | Large |

### Should I always inspect before buying?
**Yes!** Inspection reveals the vehicle's condition and DNA quality. A $4,000 comprehensive inspection can save you from buying a $100,000 lemon.

### The seller walked away - can I get the vehicle back?
No. When a seller walks away insulted, the listing is **permanently removed**. Don't lowball too hard!

---

## Vehicle DNA

### What is DNA?
DNA is a hidden 0.0-1.0 value assigned to each vehicle. It determines long-term reliability and repair degradation. See [[Vehicle DNA]] for details.

### How do I know if my vehicle is a lemon?
Get a **Comprehensive Inspection** - the mechanic's quote hints at DNA quality. Quotes like "gremlins have set up residence" mean it's a lemon.

### Can I change a vehicle's DNA?
No. DNA is permanent and cannot be changed.

### Do new vehicles have DNA?
Yes! Even brand new vehicles from the dealer have randomly assigned DNA. You might buy a new lemon.

---

## Compatibility

### Does UsedPlus work with Real Vehicle Breakdowns?
Yes! UsedPlus deeply integrates with RVB. DNA affects part lifetimes - workhorses have parts that last 1.4x longer, lemons have parts that fail 40% faster.

### Does UsedPlus work with Use Up Your Tyres?
Yes! DNA affects tire wear rates, and UsedPlus displays per-wheel wear in the Tires Dialog.

### Does UsedPlus conflict with EnhancedLoanSystem?
No - they work together. ELS loans appear in the UsedPlus Finance Manager with an "ELS" marker.

### UsedPlus buttons don't work with [other mod]
Try disabling the shop override in Settings:
1. ESC → Settings → UsedPlus
2. Set "Override Shop Buy/Lease" to OFF
3. Use the "Finance" button instead of Buy/Lease

---

## Troubleshooting

### Finance Manager won't open (Shift+F does nothing)
- Verify mod is enabled in mod selection
- Check log.txt for errors
- Try restarting the game

### Vehicle images show as grey boxes
This is a known FS25 limitation with some vehicle types. The functionality still works.

### My searches keep expiring
Searches have time limits. Higher-tier agents search longer. Make sure to check found listings before they expire.

### "This system has already received field service"
Each vehicle system can only be diagnosed once with the OBD Scanner. You need to use a workshop for further repairs, or the [[Service Truck]] for deep restoration.

---

## Controls

### What are the default keybinds?
| Action | Key |
|--------|-----|
| Finance Manager | **Shift+F** |
| Search Used (in shop) | **U** |

### Can I rebind keys?
Yes, through the game's standard input binding settings.

---

**Still have questions?** [Report an issue on GitHub](https://github.com/XelaNull/FS25_UsedPlus/issues)
