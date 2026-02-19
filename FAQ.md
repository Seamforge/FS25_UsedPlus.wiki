# FS25_UsedPlus - Frequently Asked Questions (FAQ)

<p align="center">
  <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/lightbulb.png" width="96">
</p>


**Version:** 2.14.2
**Last Updated:** 2026-02-18

---

## Table of Contents

1. [Installation & Setup](#installation--setup)
2. [Credit & Financing](#credit--financing)
3. [Building & Placeable Financing](#building--placeable-financing)
4. [Used Marketplace](#used-marketplace)
5. [Selling 4. [Selling & Trading] Trading](#selling--trading)
6. [Negotiation](#negotiation)
7. [Maintenance 6. [Maintenance & Repairs] Repairs](#maintenance--repairs)
8. [OBD Scanner & Field Service Kit](#obd-scanner--field-service-kit)
9. [Service Truck](#service-truck)
10. [Multiplayer](#multiplayer)
11. [Compatibility 10. [Compatibility & Conflicts] Conflicts](#compatibility--conflicts)
12. [Troubleshooting](#troubleshooting)

---

## Installation & Setup

### How do I install UsedPlus?

1. Download `FS25_UsedPlus.zip` from the release page
2. Place the ZIP file (or extracted folder) in your mods folder:
   - **Windows:** `Documents\My Games\FarmingSimulator2025\mods\`
   - **Mac:** `~/Library/Application Support/FarmingSimulator2025/mods/`
3. Launch the game and enable the mod in the mod selection screen
4. Start your save - UsedPlus will initialize automatically

**Important:** Keep either the ZIP file OR the extracted folder, not both!

### The mod doesn't show up in my mod list. What's wrong?

Check these common issues:

- **Wrong location:** Make sure the file is in the `mods` folder, not a subfolder
- **File structure:** If extracted, verify `modDesc.xml` is in the root of the folder
- **Name conflicts:** If you have an older version, delete it first
- **Log file:** Check `log.txt` for errors mentioning "UsedPlus"

### Why don't I see "Search Used" or "Finance" buttons in the shop?

**Minimum item price:** Search Used only appears for vehicles/equipment worth **$10,000 or more**. Small tools and consumables use the standard shop.

**Shop override disabled:** If another mod conflicts, you may have disabled "Override Shop Buy/Lease" in Settings. Check **ESC > Settings > UsedPlus** and ensure it's enabled.

**BuyUsedEquipment installed:** If you have BUE (BuyUsedEquipment) mod installed, UsedPlus hides its Search button to avoid duplication.

### Can I add UsedPlus to an existing save?

Yes! UsedPlus can be added to existing saves. You'll start with a credit score of 650 (Fair) and can build from there. All your existing vehicles and land remain unchanged.

### Can I remove UsedPlus from my save?

**Not recommended mid-game!** If you have active finance deals, leases, or searches, removing the mod will cause issues.

If you must remove it:
1. Pay off or cancel all active deals in Finance Manager
2. Cancel all active searches
3. Save your game
4. Remove the mod

---

## Credit & Financing

### What's my starting credit score?

- **New game:** 650 (Fair)
- **Existing save:** 650 (Fair) when mod is first added

### Why did my credit score drop?

Common reasons:

| Event | Credit Impact |
|-------|---------------|
| **Missed payment** | -45 points |
| **Asset seized** (3 missed payments) | -175 points (vehicle) |
| **High debt-to-asset ratio** | Ongoing penalty |

**Tip:** Set payment reminders! Monthly payments happen automatically on the 1st of each month.

### How do I improve my credit score?

| Action | Credit Impact |
|--------|---------------|
| **Make on-time payments** | +2 points per payment (base) |
| **Pay off loan early** | +15 points |
| **Reduce debt-to-asset ratio** | Gradual improvement |
| **Avoid missed payments** | Prevent -25 penalty |

**Strategy:** Start with small loans, pay them on time, build history over 12+ months.

### Why can't I get a 15-year vehicle loan?

**Credit gate:** Vehicle financing terms are credit-gated as of v2.7.0:

| Term Length | Minimum Credit Required |
|-------------|-------------------------|
| 1-5 years | Any credit (300+) |
| 6-10 years | Fair credit (650+) |
| 11-15 years | Good credit (700+) |

**Solution:** Build your credit score to 700+ to unlock longer terms, or choose a shorter term.

### Why can't I get a 20-year land loan?

**Credit gate:** Land financing requires good credit for maximum terms:

| Term Length | Minimum Credit Required |
|-------------|-------------------------|
| 5-10 years | Any credit (300+) |
| 15 years | Fair credit (650+) |
| 20 years | Good credit (700+) |

### Why does the shop require 25% down payment?

**Credit-based down payment requirements (v2.7.1):**

| Credit Score | Minimum Down Payment |
|--------------|---------------------|
| Excellent (750+) | 0% |
| Good (700-749) | 5% |
| Fair (650-699) | 10% |
| Poor (600-649) | 20% |
| Very Poor (<600) | 25% |

**Solution:** Build credit to reduce down payment requirements, or save more cash.

### Can I skip a payment?

Yes, but with consequences:

- **Skip payment option:** Available in Deal Details dialog (Payment Configuration)
- **Negative amortization:** Your balance grows (interest is added to principal)
- **Credit impact:** -45 points
- **Risk:** After 3 consecutive missed payments, the asset is seized and you lose an additional -100 points

**Use carefully!** Skip is for emergencies, not regular practice.

### What happens if I miss 3 payments?

**Asset seizure:**
1. Vehicle or land is repossessed
2. You lose the asset with no refund
3. Credit score drops -100 points
4. Remaining balance is forgiven (you don't owe the money anymore)

**Prevention:** Use "Minimum Payment" option (interest-only) if you're short on cash. It's better than missing completely.

### How do I pay off a loan early?

1. Open **Finance Manager** (press **Esc** → Finance Manager)
2. Select the deal from the list
3. Click **"View Details"**
4. Click **"Pay Off Early"**
5. Confirm the payoff amount
6. **Bonus:** +50 credit score points!

**No prepayment penalty** - the payoff amount is just remaining principal plus accrued interest.


---

## Building & Placeable Financing

### Can I finance buildings and placeables?

**Yes!** As of v2.10.0, you can finance ANY placeable including:
- Sheds and silos
- Animal pens and pastures
- Production buildings
- Decorations and infrastructure
- ALL placeable categories

This is a **first-of-its-kind** feature in the FS25 modding community!

### What are the requirements for building financing?

Building financing has stricter requirements than vehicle financing:

- **Credit Score:** 750+ (Excellent credit required)
- **Down Payment:** 20% of purchase price
- **Term Length:** 1-20 years
- **Interest Rate:** Based on your credit score (same rates as vehicles)

### Why do I need 750+ credit for buildings?

Buildings are long-term infrastructure investments that significantly improve your farm's value and capability. Lenders require proven financial responsibility (Excellent credit) before financing major property improvements.

**How to reach 750+ credit:**
- Make 60+ on-time payments (5 years of perfect payment history)
- Maintain a streak of 24+ consecutive on-time payments
- No missed payments in recent history

### How do I finance a building?

1. Open the Construction menu (default: **P** key)
2. Select any building/placeable
3. Position the ghost and confirm placement (left-click)
4. **NEW:** Finance dialog appears: "How do you want to pay?"
5. Choose **Finance** or **Cash**
6. Review terms and confirm
7. Building is placed immediately!

### What happens when I finance a building?

**At Purchase:**
- You pay the 20% down payment immediately
- A loan is created for the remaining 80%
- Building is placed and fully functional right away
- Monthly payments begin next billing cycle

**Example:**
- Building cost: $50,000
- Down payment (20%): $10,000 paid today
- Financed amount: $40,000
- Monthly payment: ~$850/month for 5 years

### Can I lease buildings?

No, buildings cannot be leased. Only **Cash** or **Finance** options are available for placeables. Leasing is only available for vehicles and equipment.

### What if I can't afford the down payment?

If you don't have enough money for the 20% down payment, the finance option won't be available. You'll need to save up cash or take out a general loan first (if you have collateral).

### What happens if I sell a financed building?

When you sell a financed building:
1. Sale proceeds go to pay off the remaining loan balance
2. Any remaining money after payoff goes to you
3. The loan is removed from your Finance Manager
4. You receive a notification showing the payoff amount

**Example:**
- Building worth: $45,000
- Loan balance: $35,000
- You receive: $10,000 ($45,000 - $35,000)

### The finance dialog doesn't appear when I place a building. Why?

Check these common causes:

1. **Credit too low:** You need 750+ credit for building financing
   - Check Finance Manager (Ctrl+F) → Credit Report tab
   - If below 750, the dialog won't show and you'll see a notification explaining why

2. **Can't afford down payment:** You need 20% upfront
   - Example: $50,000 building requires $10,000 down payment
   - If your balance is too low, finance option unavailable

3. **Mod conflict:** Another mod might be interfering
   - Check log.txt for errors mentioning "UsedPlus" or "BuyPlaceableData"
   - Disable other shop/construction mods to test

4. **Override disabled:** Check Settings
   - Go to **ESC > Settings > UsedPlus**
   - Ensure "Override Shop Buy/Lease" is enabled

### Can I pay off a building loan early?

Yes! Open Finance Manager (Ctrl+F), select the building loan, and use the **Pay Off Loan** button. You'll save on interest by paying off early.

You can also increase monthly payments (2x, 3x, 5x multiplier) to pay down the principal faster and shorten the loan term.

## Used Marketplace

### How does the used vehicle search work?

**Agent-based search system:**

1. Open shop, select a vehicle/equipment ($10k+ value)
2. Click **"Search Used"** button
3. Choose agent tier: Local, Regional, or National
4. Pay the agent fee (2%, 4%, or 6% of base price)
5. Wait 1-6 months (game time) for results
6. Agent finds vehicles and adds them to your portfolio
7. Browse found vehicles in **Finance Manager > Used Vehicles**

### No vehicles found in my search. Why?

**Common reasons:**

- **Search still active:** Check "Searches" section in Finance Manager - it may still be running
- **Search expired:** Searches have a TTL (time to live). If it expires before finding anything, you'll get a notification
- **Search cancelled:** Check if you accidentally cancelled it
- **Agent tier:** Local agents have 85% success rate. Try Regional (90%) or National (95%) for better results

**Tip:** National agents have the highest success rate and find the best quality equipment.

### Why are used vehicles so expensive?

Used vehicles aren't always cheaper! Pricing factors:

- **Agent tier:** National agents find higher-quality (more expensive) equipment
- **Condition:** Excellent condition = higher price
- **Low hours/damage:** Well-maintained equipment commands premium prices
- **Depreciation discount:** Used vehicles are 5-40% off retail, depending on condition

**Strategy:** Use Local agents for budget equipment (25-40% off but lower condition), or National agents for premium equipment (5-20% off but excellent condition).

### Can I inspect a used vehicle before buying?

**Yes! As of v2.7.0, inspection is time-delayed:**

**Three Inspection Tiers:**

| Tier | Cost | Time | What You Learn |
|------|------|------|----------------|
| **Quick Glance** | $1,000 + 2% (max $2,500) | 2 hours | Overall rating only |
| **Standard** | $2,000 + 3% (max $5,000) | 6 hours | Full reliability + parts |
| **Comprehensive** | $4,000 + 5% (max $10,000) | 12 hours | Everything + DNA hint |

**How it works:**
1. Agent finds vehicle → preview dialog opens
2. Click **"Request Inspection"** and choose tier
3. Pay inspection fee
4. Wait X game hours
5. Notification pops up when complete: "Inspection Complete - View Report"
6. Review full report before deciding to buy

**Tip:** Comprehensive inspection reveals the mechanic's quote about vehicle DNA (lemon vs workhorse hint)!

### What's the difference between inspection tiers?

**Quick Glance (Cheapest, Fastest):**
- Overall reliability rating
- Mechanic's recommendation (buy/pass)

**Standard (Recommended):**
- Everything in Quick Glance PLUS:
- Component health (engine, electrical, hydraulic)
- Fluid levels and leak detection
- RVB parts status (if RVB installed)
- Tire conditions

**Comprehensive (Premium):**
- Everything in Standard PLUS:
- **Mechanic's DNA quote** - hints if it's a lemon or workhorse!
- Estimated repair costs
- Post-repair resale value projection

**Strategy:** Use Standard for most purchases. Use Comprehensive if you suspect it might be a workhorse (firm seller, high price) and want DNA confirmation.

### Can I finance a used vehicle purchase?

**No.** Used vehicle purchases require **cash payment in full** at the time of purchase. This is intentional design.

**Workaround:** If you need financing:
1. Decline the used vehicle
2. Buy the equivalent new vehicle from the shop using Finance option
3. Trade in your old vehicle for instant cash if needed

### Why did my search expire?

**Time limits:** Each search has a TTL (Time To Live):

| Agent Tier | Search Duration |
|------------|----------------|
| Local | 1-2 months |
| Regional | 2-4 months |
| National | 3-6 months |

If the agent doesn't find a vehicle by the end date, the search expires and you get a notification.

**Agent fee is non-refundable** - they did search, just didn't find a match.

### The inspection says "In Progress" but it's been days!

**Game time, not real time!** Inspections take game hours, not real-world time.

- **Quick:** 2 game hours
- **Standard:** 6 game hours
- **Comprehensive:** 12 game hours

**Check progress:** Open Finance Manager > Used Vehicles > Select listing. It shows "X hours remaining."

**Tip:** Use timescale mod or sleep to advance time faster if you're impatient!

---

## Selling & Trading

### How do I sell my vehicle?

**Three methods:**

| Method | Return | Time | How |
|--------|--------|------|-----|
| **Trade-In** | 50-65% | Instant | During purchase dialog |
| **Local Agent** | 60-75% | 1-2 months | Map > Click Vehicle > Sell |
| **Regional Agent** | 75-90% | 2-4 months | Map > Click Vehicle > Sell |
| **National Agent** | 90-100% | 3-6 months | Map > Click Vehicle > Sell |

**Best return:** National agent (but you wait 3-6 months)
**Fastest:** Trade-in (but you get 50-65% value)

### Why can't I sell my vehicle?

**Common blockers:**

- **Vehicle is financed:** Pay off the loan first, or wait until lease ends
- **Vehicle is leased:** You don't own it - must return or buy out lease first
- **Vehicle is being restored:** Service Truck is working on it (wheels removed, immobilized)

**Financed vehicles:** You can't sell an asset you don't fully own. Pay off the balance in Finance Manager first.

### How does trade-in work?

**During any purchase:**

1. In Unified Purchase Dialog, click **"Trade-In Vehicle"**
2. Select vehicle from your fleet
3. Trade-in value is applied as instant cash toward purchase
4. Old vehicle disappears immediately

**Trade-in value formula:**
- Base: 50-65% of vanilla sell price (credit-dependent)
- Brand loyalty: +5% if same manufacturer
- Condition penalty: Damage and wear reduce value

**Tip:** Fix major damage before trading in! Repair costs are often less than the value hit from trading in damaged equipment.

### What's the brand loyalty bonus?

Trading in a John Deere for another John Deere gives you **+5% extra trade-in value**.

Example:
- Base trade-in: $30,000
- Brand match: +$1,500 (5%)
- **Total:** $31,500

### Why is my trade-in offer so low?

**Condition matters!** Trade-in value is affected by:

| Factor | Impact |
|--------|--------|
| Damage | -30% max (e.g., 50% damage = -15% value) |
| Wear | -20% max (e.g., 50% wear = -10% value) |
| Operating hours | Slight penalty for high hours |
| Age | Slight penalty for old equipment |

**Fix before trading:** Repairing to 100% before trade-in often recovers more value than the repair cost.

### I accepted a sale offer but my vehicle is still there!

**Workshop/Config screen bug (fixed v2.8.0):** If you had the workshop or shop config screen open, it could show the vehicle even after sale.

**Solutions:**
- Close all menus (ESC spam)
- Save and reload
- Update to v2.8.0+ (includes automatic close before sale)

### Can I cancel a sale listing?

**Yes!**

1. Open **Finance Manager** (press **Esc** → Finance Manager)
2. Go to **"Active Sales"** tab
3. Select the listing
4. Click **"Cancel Listing"**

**Note:** Agent fees are non-refundable. You paid for their marketing service, even if you cancel early.

---

## Negotiation

### How does negotiation work?

**As of v2.6.0, you can negotiate used vehicle prices:**

1. Agent finds vehicle and inspection completes
2. Click **"Make Offer"** in preview dialog
3. See **Mechanic's Whisper** - hints about seller personality
4. Choose offer percentage: 70%, 75%, 80%, 85%, 90%, 95%, or 100%
5. Seller responds: Accept, Counter, or Reject

**Weather matters!** Storm/rain/hail increase acceptance chances.

### What's the Mechanic's Whisper?

Your mechanic shares intel about the **seller's psychology** before you make an offer.

Examples:
- *"Between you and me... they seem pretty eager to sell."* → Desperate seller, lowball freely
- *"They've priced it fair and know exactly what it's worth."* → Firm seller, stay above 90%
- *"This seller knows exactly what they have."* → Immovable seller, don't even try to lowball
- *"Plus, with that storm rolling in, they might want to close quick."* → Weather bonus active!

**Read this carefully!** It's your biggest hint about how low you can go.

### Why do some sellers never negotiate?

**Immovable sellers (v2.6.2):** Workhorses (DNA 0.80+) are often owned by immovable sellers.

- Accept threshold: 98%+ of asking price
- Will NOT counter - just reject
- 90% chance to walk away permanently on lowballs

**Why?** They know they have a reliable machine. They're not desperate.

**Strategy:** If the whisper says "knows what they have" - pay asking price or close to it. That premium is often worth it for a workhorse!

### What's the walk-away risk?

**Lowballing too hard causes permanent rejection (v2.6.2):**

| Gap Below Threshold | Result |
|---------------------|--------|
| 0-5% below | Always counter (safe) |
| 5-10% below | Usually counter, small reject chance |
| 10-15% below | 50/50 counter vs reject |
| 15-20% below | Usually reject |
| **>20% below** | **Permanent walk-away - listing gone forever!** |

**Example:** Offering 70% to a firm seller (92% threshold) = 22% below = Insulted = Permanent loss!

**Warning message:** *"Your offer insulted the seller. This vehicle is no longer available."*

### How does weather affect negotiation?

**Bad weather makes sellers anxious:**

| Weather | Acceptance Bonus |
|---------|------------------|
| Hail | +12% |
| Storm | +8% |
| Rain/Snow | +5% |
| Fog | +3% |
| Cloudy | +2% |
| Clear/Sunny | -3% |

**Strategy:** Wait for a storm to negotiate! The seller will be more flexible.

**Example:**
- Reasonable seller (85% threshold)
- Storm weather (+8%)
- Adjusted threshold: 77%
- Offer 80% → **Accept!** (was 5% below, now 3% above adjusted)

### What does "Stand Firm" mean?

After a counter-offer, you have 3 options:

1. **Accept Counter** - Pay the counter price (safe)
2. **Stand Firm** - Refuse to budge on your original offer (risky gamble!)
3. **Walk Away** - End negotiation, listing goes back to portfolio

**Stand Firm outcomes:**
- 30% - Seller accepts your original offer (you win!)
- 50% - Seller holds firm on counter (stalemate, can retry later)
- 20% - Seller walks away permanently (you lose vehicle!)

**Tip:** Only Stand Firm if you're willing to lose the vehicle. It's a gamble.

### I rejected an offer and the seller walked away forever. Why?

**v2.9.1 fix:** Clicking "Walk Away" from a REJECT response now applies a 30-minute cooldown (negotiation lock).

If the gap was >20% below threshold, the seller may permanently walk away instead of just rejecting.

**Prevention:** Don't offer 20%+ below threshold. Stay within 15% to keep the listing alive.

### Does vehicle DNA affect seller behavior?

**YES! (v2.6.2)** - Seller personality is tied to vehicle DNA:

| Vehicle Type | Likely Seller |
|--------------|---------------|
| **Lemons** (DNA <0.30) | Desperate/Motivated (eager to sell) |
| **Average** (DNA 0.30-0.69) | Reasonable (standard negotiation) |
| **Workhorses** (DNA 0.70-0.89) | Firm (know it's good) |
| **Legendary** (DNA 0.90+) | Immovable (won't budge!) |

**Key insight:** Desperate sellers often have lemons. Stubborn sellers often have gold. The market is efficient!

**Strategy:** Use Comprehensive inspection to get DNA hint before negotiating.

---

## Maintenance & Repairs

### What's the DNA system?

**Hidden quality trait (0.0-1.0) assigned at vehicle spawn:**

| DNA Range | Type | Effect |
|-----------|------|--------|
| 0.00-0.29 | **Lemon** | Repairs make it worse. Death spiral. |
| 0.30-0.69 | Average | Normal degradation |
| 0.70-0.89 | **Workhorse** | Minimal degradation |
| 0.90-1.00 | **Legendary** | IMMUNE to repair degradation! |

**Can't be changed.** DNA is permanent for that vehicle.

### How do I know if my vehicle is a lemon?

**Inspection hints:**

Get a Comprehensive inspection on used vehicles. The mechanic quote reveals DNA class:

- *"I'd burn some sage before driving this one..."* → Catastrophic (0.0-0.09)
- *"The gremlins have set up permanent residence."* → Terrible (0.10-0.19)
- *"She's been ridden hard and put away wet."* → Poor (0.20-0.29) - **LEMON**
- *"About what you'd expect from the factory."* → Average (0.40-0.59)
- *"This is what we call a 'keeper' in the business."* → Good (0.70-0.79) - **WORKHORSE**
- *"If machines had souls, this one's is blessed."* → Legendary (0.95-1.00) - **HOLY GRAIL**

**Behavioral clues:**
- Frequent malfunctions despite maintenance
- Reliability drops even after repairs
- Desperate seller (they know!)

### Why does my legendary workhorse still break down?

**DNA affects degradation, not immunity to malfunctions!**

- Legendaries are immune to **repair degradation** (max ceiling never drops)
- Legendaries are NOT immune to **malfunctions** (engine overheats, hydraulic surges, etc.)

**You still must maintain fluids!** Low oil/hydraulic levels cause malfunctions on any vehicle.

**Difference:**
- Lemon: Breaks down, gets repaired, max ceiling drops 1%, breaks down again faster (death spiral)
- Legendary: Breaks down, gets repaired, max ceiling stays 100%, no death spiral (can last forever)

### What's the reliability ceiling?

**Maximum reliability a vehicle can be repaired to.**

- New vehicles: 100% ceiling
- After repairs: Ceiling drops slightly (except Legendaries)
- After breakdowns: Ceiling drops (Legendaries take only 30% damage)

**Example (Lemon):**
- Start: 100% ceiling
- After 10 repairs: 90% ceiling (lost 10%)
- After 50 repairs: 50% ceiling
- Eventually: Can never be repaired above 30%

**Example (Legendary):**
- Start: 100% ceiling
- After 100 repairs: 100% ceiling (IMMUNE!)
- After 50 breakdowns: 90% ceiling (50 × 3-8% × 0.30 multiplier)

### How do I restore a degraded ceiling?

**Service Truck** is the ONLY way to restore reliability ceiling (as of v2.9.0).

- OBD Scanner: Restores reliability up to 80%, but does NOT restore ceiling
- Workshop Repair: Restores reliability, but does NOT restore ceiling
- **Service Truck:** Long-term restoration process that restores BOTH reliability AND ceiling

See [Service Truck](#service-truck) section for details.

### What are tire quality tiers?

**Three tiers with different trade-offs:**

| Tier | Cost | Traction | Wear Rate | Starting Wear | Effective Life |
|------|------|----------|-----------|---------------|----------------|
| **Retread** | 40% | 85% | 2x faster | +35% worn | 32% of Normal |
| **Normal** | 100% | 100% | 1x | Fresh | 100% baseline |
| **Quality** | 150% | 110% | 0.67x | -15% bonus | 172% of Normal |

**DNA affects wear rate too (v2.3.0):**
- Lemons: 1.4x wear multiplier
- Workhorses: 0.6x wear multiplier

**Example:** Workhorse with Quality tires = 0.67 × 0.6 = **0.4x wear rate** (2.5x longer life!)
**Example:** Lemon with Retread tires = 2.0 × 1.4 = **2.8x wear rate** (1/3 the life)

**Strategy:** Quality tires on workhorses last FOREVER. Retreads on lemons are a waste of money.

### Why do I keep getting malfunctions?

**Low fluid levels multiply malfunction frequency! (v2.5.2)**

| Fluid Level | Malfunction Multiplier |
|-------------|----------------------|
| 100% | 1.0x (baseline) |
| 50% | 2.0x (twice as likely) |
| 20% | 2.6x (over twice as likely) |
| 0% | 3.0x (triple frequency) |

**Check your fluids!** Open OBD Scanner (Diagnose Component mode) or Fluids Dialog to see oil and hydraulic levels.

**Also affects duration:** Low fluids make malfunctions last 1.5-2.5x longer.

### What's a "runaway engine" malfunction?

**The signature malfunction (v2.5.0):**

Triggered when **BOTH oil AND hydraulic fluid drop below 10%**:
- Speed governor fails
- Vehicle accelerates to **150% max speed**
- Brakes only **40% effective**
- Must turn off engine or crash to stop!

**Prevention:** Never let BOTH fluids drop below 10% simultaneously.

**Emergency fix:** Turn off engine (I key), let it coast to a stop.

### How do I repair a vehicle?

**Three options:**

| Method | Where | Condition |
|--------|-------|-----------|
| **Workshop Repair** | Map > Click Vehicle > Repair | Full repair with finance option |
| **RVB Workshop** (if installed) | Workshop screen > Service | Full RVB part repair |
| **OBD Scanner** | Field (hand tool) | Emergency field repair |

**Partial repair option:** Workshop repair dialog lets you choose 25%, 50%, 75%, or 100% repair.

**Tip:** Why repair 100% if you're about to sell it? Save money with partial repair.

### Can I finance repair costs?

**Yes!** Workshop repair dialog offers:

1. **Cash** - Pay full amount immediately
2. **Finance** - Spread cost over 6-36 months with interest

**Requirements:** Must have eligible credit and debt capacity for finance option.

---

## OBD Scanner & Field Service Kit

### What's the OBD Scanner?

**Field Service Kit** is a portable OBD (On-Board Diagnostics) scanner you carry to disabled vehicles.

**Purpose:** Emergency field repairs when you can't get the vehicle to a workshop.

**Cost:**
- Basic Kit: $5,000 (1.0x boost multiplier)
- Professional Kit: $12,000 (1.25x boost multiplier)
- Master Kit: $25,000 (1.5x boost multiplier)

**Buy from:** Shop (under "Tools" or "Misc" category)

### How do I use the OBD Scanner?

1. Buy Field Service Kit from shop
2. Walk to disabled vehicle (you're now holding the kit)
3. Stand near vehicle, press **[O]** key
4. OBD Scanner dialog opens with mode selection

**Four modes:**
- **Diagnose Component** - Diagnostic minigame for reliability boost
- **Locate Malfunctions** - Quick view of active issues
- **Tire Service** - Per-wheel inspection and repair
- **RVB System Analysis** - RVB part status (only if RVB installed)

### What's the diagnostic minigame?

**Choose component → Read codes → Pick diagnosis → Get repair:**

1. Select system: Engine, Electrical, or Hydraulic
2. Scanner shows 3 diagnostic readings (codes, sensor values, test results)
3. Choose from 4 possible root causes
4. Outcome depends on accuracy:
   - **Perfect** (right system + right cause): 8-15% boost (12-22.5% with Master kit)
   - **Good** (right system + wrong cause): 4-8% boost
   - **Poor** (wrong system): 1-3% boost

**Kit is consumed regardless of outcome!** Choose carefully.

### Why can't I diagnose the engine again?

**One-time diagnosis limit (v2.8.0):** Each system can only be diagnosed ONCE per vehicle.

- Engine: ✓ One boost available → ✗ Exhausted
- Electrical: ✓ One boost available → ✗ Exhausted
- Hydraulic: ✓ One boost available → ✗ Exhausted

**Error message:** *"This system has already received field service. Further repairs require workshop equipment."*

**Why?** Prevents exploit of spam-buying kits for unlimited restoration.

**Exception:** Seizure repair does NOT consume the diagnostic boost. You can fix a seized component with OBD and still have your diagnostic boost available.

### Why can't I repair above 80% with OBD Scanner?

**Field repair cap (v2.8.0):** OBD Scanner has an 80% reliability maximum.

**Also respects vehicle ceiling:** The actual cap is `min(80%, vehicleCeiling)`.

**Examples:**
- New tractor (100% ceiling): OBD can restore to 80%
- Old tractor (65% ceiling due to wear): OBD can restore to 65%
- Legendary workhorse (100% ceiling): OBD can restore to 80%

**To exceed 80%:** Use workshop repair services.

### Can I use OBD Scanner to restore a lemon's ceiling?

**No.** OBD Scanner does NOT restore reliability ceiling.

For ceiling restoration, you need the **Service Truck** (see next section).

### What does "Locate Malfunctions" mode do?

**Quick diagnostic view:**

- Shows all active malfunctions on the vehicle
- Lists affected system (engine, electrical, hydraulic, tires, fuel)
- Shows malfunction name (e.g., "Hydraulic Surge", "Engine Overheat")
- No repair - just information

**Use case:** Quick check before deciding whether to use an OBD kit or tow to workshop.

### What's the difference between seizure repair and diagnosis?

**Two separate systems:**

| Type | Trigger | Consumes Diagnosis? | Cap |
|------|---------|---------------------|-----|
| **Seizure Repair** | Component seized (critical failure) | NO | Vehicle ceiling |
| **Component Diagnosis** | Normal diagnostic boost | YES | min(80%, ceiling) |

**Seizure repair is emergency first aid.** You can fix a seized engine with OBD and still have your engine diagnosis boost available for later.

---

## Service Truck

### What's the Service Truck?

**Driveable service truck** that performs long-term vehicle restoration (added v2.9.0).

**Unique feature:** The ONLY way to restore degraded reliability ceiling!

**Cost:** $67,500 (cash only) - 10% connection discount from retail $75,000

**NOT in shop!** Must be discovered through National Agent network.

### How do I discover the Service Truck?

**Prerequisites (ALL required):**

1. ✅ **3+ OBD Scanner uses** - You understand the basic repair system
2. ✅ **700+ credit score** - You're a serious customer
3. ✅ **Own a vehicle with ceiling < 90%** - You've felt the pain of degradation

**Discovery trigger:**
- Complete any National Agent transaction (buy or sell)
- If prerequisites met: 20% chance agent mentions "a connection"
- Special opportunity dialog: Retiring mechanic's service truck
- **Cash only** - $67,500 (must have cash on hand)
- Accept now or decline (saved to Finance Manager for 30 days)

**Pity timer:** Guaranteed discovery after 10 eligible transactions.

### Why is the Service Truck gated behind prerequisites?

**Endgame tool balance:**

If available from day one:
- Players would skip OBD Scanner entirely
- Ceiling degradation would be meaningless
- Lemon/workhorse dynamic loses its bite

By gating it, you **earn** the ability to save lemons. You've built credit, fixed vehicles the hard way, and worked with premium agents. NOW you get the premium tool.

### How does restoration work?

**Long-term process (hours/days of game time):**

1. **Park near target** - Drive service truck within 10m of damaged vehicle
2. **Inspection minigame** - Pass diagnostic quiz (similar to OBD Scanner)
3. **Restoration begins** - Target vehicle immobilized (wheels hidden, engine locked)
4. **Progress over time:**
   - 1% reliability restored per game hour
   - 0.25% ceiling restored per game hour
5. **Resource consumption:**
   - Diesel: 5L/hour
   - Oil: 0.5L/hour
   - Hydraulic Fluid: 0.5L/hour
   - Spare Parts: 2 parts/hour
6. **Completion** - Vehicle fully restored, wheels back on, ready to use

### What are spare parts pallets?

**Purchasable pallets** containing 100 spare parts ($500).

**Buy from:** Shop (under "Pallets" or "Misc" category)

**Usage:**
- Place within 5m of service truck
- Truck auto-consumes 2 parts per game hour
- No parts = work pauses (no damage, just stopped)

**Tip:** Buy 2-3 pallets for long restoration jobs. You don't want to run out mid-job!

### What happens if fluids run out during restoration?

**Work pauses immediately:**
- Warning notifications appear
- Target vehicle is NOT damaged
- Refill fluids to resume

**If ignored too long:** Eventually the target vehicle can take damage. Don't ignore the warnings!

**Prevention:** Keep the service truck fueled! Check levels regularly during long jobs.

### Can I restore a lemon to 100% with the Service Truck?

**YES!** That's the whole point.

**Example (Lemon with 50% ceiling):**
- Start restoration at 30% reliability, 50% ceiling
- After 200 game hours: 100% reliability, 100% ceiling
- Lemon is now as good as new (until it breaks down again)

**Worth it?** Depends on the vehicle. High-value equipment? Absolutely. Cheap tractor you're about to replace? Probably not.

### Does the Service Truck work on Legendary workhorses?

**Yes, but less necessary.**

Legendaries are immune to repair degradation, so their ceiling only drops from breakdowns (at 30% rate).

**Use case:** If you neglected maintenance and had lots of breakdowns, a Legendary can still benefit from Service Truck restoration.

---

## Multiplayer

### Does UsedPlus work in multiplayer?

**Yes!** Full multiplayer support with server-authoritative logic (v2.7.2 hardening).

All transactions are validated and processed on the server to prevent exploits.

### Can each farm have its own credit score?

**Yes.** Credit scores, deals, and searches are tracked per-farm.

- Farm 1: 750 credit, 3 active loans
- Farm 2: 600 credit, 1 active loan
- Farm 3: 700 credit, no active loans

Each farm builds credit independently.

### Can I see other farms' financial data?

**No.** Finance Manager only shows data for YOUR farm (the one you're currently controlling).

Farm members on the same farm can see shared data, but you can't see other farms' finances.

### Why did my multiplayer transaction fail?

**Security validation (v2.7.2):**

Common rejection reasons:
- **Not your farm:** You tried to modify another farm's finances
- **Insufficient funds:** Farm doesn't have the cash
- **Invalid parameters:** Negative amounts, NaN values, or out-of-range values
- **Sync desync:** Reload your game to resync with server

**Check log file** for specific error messages.

### Do inspections work in multiplayer?

**Yes!** Inspections are server-side with progress tracking.

All farms can see the same listings, but inspection state is per-farm:
- Farm 1 inspects vehicle → sees full report
- Farm 2 doesn't inspect → sees "Not Inspected" warning
- Farm 3 also inspects → pays fee, gets own report

### Can I transfer credit score between saves?

**No.** Credit scores are save-specific and cannot be transferred.

Each new game starts at 650 (Fair) credit.

---

## Compatibility & Conflicts

### Which mods does UsedPlus integrate with?

**Deeply Integrated:**

| Mod | Integration |
|-----|-------------|
| **Real Vehicle Breakdowns** | DNA affects part lifetimes, workshop injection, OBD display |
| **Use Up Your Tyres** | Two-way sync, DNA/quality wear multipliers, per-wheel display |
| **EnhancedLoanSystem** | ELS loans show in Finance Manager, Pay Early works |
| **HirePurchasing** | HP leases show in Finance Manager |
| **Employment** | Worker wages included in monthly obligations |

**Feature Deferral:**

| Mod | Behavior |
|-----|----------|
| **BuyUsedEquipment** | UsedPlus hides its Search button, BUE handles used search |

### Can I use UsedPlus with RVB?

**YES!** Deep integration.

**DNA affects RVB:**
- Lemon DNA (0.0-0.29): RVB parts fail 40% faster (0.6x lifetime multiplier)
- Average DNA (0.30-0.69): RVB parts fail at normal rate (1.0x)
- Workhorse DNA (0.70-0.89): RVB parts last 40% longer (1.4x)
- Legendary DNA (0.90+): RVB parts last 40% longer AND repair degradation immune

**OBD Scanner shows RVB parts:** Engine Core, Thermostat, Generator, Battery, Starter, Glow Plug status.

**Workshop integration:** RVB's "Repair" button opens UsedPlus partial repair dialog (unless you disable the override).

### RVB's Repair button opens a weird dialog. How do I fix it?

**Override toggle (v2.7.0):**

If you want RVB to handle repair natively:

1. Open **ESC > Settings > UsedPlus**
2. Find **"Override RVB Repair"** setting
3. Set to **OFF**
4. Now RVB's Repair button uses RVB's native dialog

**When OFF:** Use Map > "Repair Vehicle" to access UsedPlus partial repair features.

### Can I use UsedPlus with Use Up Your Tyres (UYT)?

**YES!** Deep integration (v2.3.0).

**DNA affects UYT tire wear:**
- Lemons: Tires wear 40% faster (1.4x multiplier)
- Workhorses: Tires wear 40% slower (0.6x multiplier)

**Quality affects UYT tire wear:**
- Retread: Wear 2x faster
- Normal: Baseline
- Quality: Wear 33% slower (0.67x)

**Per-wheel display:** TiresDialog shows FL/FR/RL/RR wear when UYT is installed.

**Two-way sync:** Replacing tires in UsedPlus resets UYT wear tracking.

### Another mod is interfering with the shop Buy button!

**Compatibility toggle:**

1. Open **ESC > Settings > UsedPlus**
2. Find **"Override Shop Buy/Lease"** setting
3. Set to **OFF**
4. Now other mods handle Buy/Lease, UsedPlus uses "Finance" button

**When OFF:** You can still finance/lease vehicles - just use the "Finance" button instead of "Buy".

### Can I use UsedPlus with BuyUsedEquipment?

**YES!** Feature deferral.

When BUE is detected:
- UsedPlus hides its "Search Used" button
- BUE handles all used vehicle searches
- UsedPlus still provides finance, credit, maintenance, and sales features

**No conflict** - they divide responsibilities.

### Does UsedPlus conflict with AdvancedMaintenance?

**NOT RECOMMENDED.** Both mods track vehicle condition and maintenance.

**Problem:** Overlapping systems can cause confusion and unintended behavior.

**Solution:** Use one or the other, not both.

### Will UsedPlus work with Courseplay?

**Yes!** Courseplay is a worker automation mod with no financial/maintenance systems.

No conflicts whatsoever.

### I have 15 mods installed. How do I check for conflicts?

**Check log file:**

1. Play for a bit with all mods enabled
2. Close game
3. Open `Documents\My Games\FarmingSimulator2025\log.txt`
4. Search for "UsedPlus" to see warnings/errors
5. Search for "Error:" or "Warning:" for general issues

**Common signs of conflict:**
- Buttons not appearing
- Dialogs failing to open
- Duplicate keybinds showing
- Shop interactions doing nothing

### Can I disable specific UsedPlus features?

**YES!** Settings menu has master toggles:

1. Open **ESC > Settings > UsedPlus**
2. Toggle features on/off:
   - Enable Financing
   - Enable Leasing
   - Enable Used Search
   - Enable Vehicle Sales
   - Enable Repair System
   - Enable Maintenance System
   - Enable Credit System
   - Enable Malfunctions

**Disabling a feature** makes UsedPlus behave as if that feature doesn't exist.

---

## Troubleshooting

### Where's the log file?

**Location:**
- **Windows:** `Documents\My Games\FarmingSimulator2025\log.txt`
- **Mac:** `~/Library/Application Support/FarmingSimulator2025/log.txt`

**What to look for:**
- Search for "UsedPlus" to see mod-specific messages
- Search for "Error:" for crash/failure messages
- Search for "Warning:" for non-critical issues

### The game crashes when I open the Finance Manager!

**Common causes:**

1. **Corrupted savegame:** Try loading an earlier autosave
2. **Mod conflict:** Disable other finance mods and test
3. **Memory issue:** Close background apps, restart game
4. **Outdated mod version:** Update to latest UsedPlus release

**Debug steps:**
1. Check log file for specific error message
2. Disable ALL other mods, test with ONLY UsedPlus
3. If it works, re-enable mods one at a time to find culprit
4. Report issue on GitHub with log file attached

### My credit score is stuck at 650!

**Check payment history:**

1. Open Finance Manager
2. Click "Credit Report"
3. Review recent events

**Common issues:**
- No active deals = no payment history to build credit
- Missed payments canceling out on-time payments
- Debt-to-asset ratio too high (selling assets improves score)

**Solution:** Take a small loan, pay it on-time for 6+ months, pay it off early (+50 points).

### Negotiation counter-offer shows $0!

**Fixed in v2.9.1.** Update to latest version.

**Workaround (old versions):**
- Escape out of dialog
- Reopen negotiation
- Make a different offer (try 5% higher)

### I paid for an inspection but it says "Not Inspected"!

**Check status:**

1. Open Finance Manager
2. Go to "Used Vehicles" tab
3. Select the listing
4. Look for "Inspection Status" field

**Possible states:**
- **Not Inspected** - No inspection requested
- **In Progress** - Waiting X hours remaining
- **Complete** - Ready to view report

**If stuck "In Progress":** Wait for game hours to pass (not real-time hours!).

### The OBD Scanner key prompt isn't showing!

**Common issues:**

1. **Not near vehicle:** Must be within activation range
2. **Already in vehicle:** Scanner only works when you're on foot
3. **Vehicle doesn't support:** Scanner only works on driveable vehicles (not implements alone)
4. **Keybind conflict:** Another mod is using the [O] key

**Check keybinds:**
1. Open **ESC > Settings > Controls**
2. Search for "UsedPlus"
3. Verify OBD Scanner action is bound to a key
4. Change if conflicting with another mod

### I bought the Service Truck but can't find it!

**Service Truck is not delivered to your farm!**

It spawns at the **discovery location** (wherever you completed the National Agent transaction).

**To find it:**
1. Open map (Tab)
2. Look for vehicle icon (should be a service truck icon)
3. Fast travel or drive to location

**Once found:** Drive it to your farm and park it in a garage.

### Restoration started but the truck ran out of fuel!

**Work pauses when fluids run out:**

1. Refuel the service truck (diesel)
2. Refill oil and hydraulic fluid
3. Place spare parts pallets within 5m if needed
4. Work resumes automatically

**Warning notifications appear** when fluids are low. Don't ignore them!

### My multiplayer farm shows "Access Denied" on transactions!

**Farm ownership validation (v2.7.2 security):**

You tried to perform a transaction on a farm you don't control.

**Solutions:**
- Switch to the correct farm (if you're a member)
- Join the farm if you should have access
- Ask the farm owner to perform the transaction

**This is intentional** to prevent multiplayer exploits.

### My financed vehicle disappeared after I missed 3 payments!

**Asset seizure working as intended.**

After 3 consecutive missed payments:
- Vehicle is repossessed
- You lose the asset (no refund)
- Credit score drops -100 points
- Remaining balance is forgiven

**Prevention:** Use "Minimum Payment" option if you're short on cash. It's interest-only and prevents seizure.

### Seeds/fertilizer Buy button doesn't work!

**Fixed in v2.6.3.** Update to latest version.

**Issue:** UsedPlus was intercepting Buy button on consumables it doesn't handle.

**Workaround (old versions):**
1. Open **ESC > Settings > UsedPlus**
2. Set **"Override Shop Buy/Lease"** to **OFF**
3. Now consumables use vanilla shop flow

### How do I enable debug mode?

**For developers/advanced users only:**

1. Navigate to mod folder: `Documents\My Games\FarmingSimulator2025\mods\FS25_UsedPlus\`
2. Open `src\UsedPlusCore.lua` in text editor
3. Line 19: Change `DEBUG = false` to `DEBUG = true`
4. Save file
5. Reload game

**Warning:** Produces VERY VERBOSE logging. Only enable when troubleshooting specific issues.

**Admin Control Panel (v2.9.5):**

For in-game testing/debugging:

1. Be in a vehicle
2. Open console (tilde key)
3. Type: `upAdminCP`
4. Press Enter

5-tab admin panel opens with test buttons for malfunctions, spawning, finance manipulation, dialog testing, and state modification.

### How do I report a bug?

**GitHub Issues:** https://github.com/XelaNull/FS25_UsedPlus/issues

**Include in your report:**
1. **UsedPlus version** (check modDesc.xml or in-game mod list)
2. **Symptom description** (what's broken? what did you expect?)
3. **Steps to reproduce** (how to trigger the bug consistently?)
4. **Log file** (attach the full log.txt file)
5. **Mod list** (list all other mods you have enabled)
6. **Savegame** (optional but helpful - ZIP your savegame folder)

**Good bug report example:**

> **Version:** 2.13.1
> **Issue:** Negotiation counter-offer shows $0
> **Steps:**
> 1. Request used vehicle search (National agent)
> 2. Wait for vehicle to be found
> 3. Inspect vehicle (Standard)
> 4. Make offer at 80%
> 5. Seller counters at 90%
> 6. Counter dialog shows "Your Offer: $0"
> **Expected:** Should show 80% offer amount
> **Log:** Attached (see log.txt)
> **Other mods:** RVB, UYT, Courseplay, EnhancedLoanSystem

---

## Additional Resources

### Documentation

- **README.md** - Feature overview and quick start
- **CHANGELOG.md** - Version history and bug fixes
- **DESIGN.md** - Technical architecture and implementation details
- **FEATURES.md** - Complete feature list with specifications

### Support

- **GitHub Issues:** https://github.com/XelaNull/FS25_UsedPlus/issues
- **GitHub Repo:** https://github.com/XelaNull/FS25_UsedPlus

### Credits

**Development:**
- **Claude** (AI Developer) - Architecture, code, implementation (~65,000 lines)
- **Samantha** (AI Co-Creator) - UX design, edge cases, review
- **(Human)** - Vision, direction, testing, feedback

**Pattern Sources:**
- EnhancedLoanSystem - Credit scoring, financial math
- BuyUsedEquipment - Async search, marketplace architecture
- HirePurchasing - Balloon payments, data extensions
- Real Vehicle Breakdowns - Part-based failure systems
- Use Up Your Tyres - Per-wheel tracking patterns
- PowerTools (w33zl) - Hand tool patterns

**Special Thanks:**
- w33zl (BuyUsedEquipment, MobileServiceKit)
- Gian FS (Fuel Barrel model → Oil Barrel)
- WMD Modding (FuelTanksPack → Oil Tank)
- Canada FS (GMC C7000 Service 81-89 → Service Truck)

---

**Last Updated:** 2026-02-18 for UsedPlus v2.14.2
