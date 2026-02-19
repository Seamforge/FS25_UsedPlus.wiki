
<p align="center">
  <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/inspect.png" width="96">
</p>



> *"In 30 years, I've seen maybe a dozen this well built."*
>
> *"I'd burn some sage before driving this one off the lot."*

Every vehicle in UsedPlus has a hidden quality score - a kind of **genetic code** - that determines whether you've bought a legendary workhorse or a cursed lemon. You can't see the number, but over time, you'll learn to read the signs.

---

## Table of Contents

1. [What is Vehicle DNA?](#what-is-vehicle-dna)
2. [The Four Tiers](#the-four-tiers)
3. [How DNA is Assigned](#how-dna-is-assigned)
4. [What DNA Affects](#what-dna-affects)
5. [Discovering DNA](#discovering-dna)
6. [Reliability Impact](#reliability-impact)
7. [Seller Behavior](#seller-behavior)
8. [RVB Integration](#rvb-integration)
9. [Mechanic Quotes](#mechanic-quotes)
10. [Tips & Strategies](#tips--strategies)

---

## What is Vehicle DNA?

**Vehicle DNA** is a hidden quality score ranging from **0.0 (worst) to 1.0 (best)** assigned to every vehicle in the game. It represents the inherent build quality of that specific machine - how well it was assembled at the factory, how tight the tolerances are, whether it got the good batch of parts or the Friday-afternoon rejects.

### Key Properties

- **Hidden**: You never see the exact number
- **Permanent**: Set when the vehicle is created, never changes
- **Impactful**: Affects reliability degradation, seller behavior, RVB part lifetimes, and more
- **Discoverable**: Clues appear through inspections, ownership experience, and seller psychology

Think of it like this: two identical tractors roll off the assembly line. One has DNA 0.95 (legendary), the other has DNA 0.15 (lemon). On day one, they look the same, perform the same, cost the same. But over 5,000 hours? The legendary workhorse still runs like new. The lemon has visited the shop 30 times and keeps getting worse.

---

## The Four Tiers

While DNA is technically a continuous scale (0.0-1.0), it's helpful to think in four categories:

| Tier | DNA Range | What You Got |
|------|-----------|--------------|
| 🍋 **Lemon** | 0.00-0.29 | The money pit. Each repair makes it worse. Death spiral. |
| 🔧 **Average** | 0.30-0.69 | Standard build. Normal degradation. What most players expect. |
| 💪 **Workhorse** | 0.70-0.89 | Quality build. Minimal degradation. Treats you right if you treat it right. |
| ⭐ **Legendary** <img src="https://raw.githubusercontent.com/XelaNull/FS25_UsedPlus/master/gui/icons/quality_star.png" width="20" align="absmiddle"> | 0.90-1.00 | The unicorn. Immune to repair degradation. Can last forever with proper care. |

### The Death Spiral (Lemons)

A lemon doesn't just break down more often - **it gets WORSE every time you repair it**.

Example: A tractor starts with a 100% reliability ceiling. After 10 repairs:
- **Lemon (DNA 0.15)**: Ceiling now 91% - can't repair above 91% anymore
- **Average (DNA 0.50)**: Ceiling now 95% - still pretty good
- **Legendary (DNA 0.95)**: Ceiling still 100% - **immune to degradation**

After 50 repairs:
- **Lemon**: Ceiling 50% - basically junk
- **Average**: Ceiling 75% - getting tired
- **Legendary**: Ceiling 100% - **still perfect**

Lemons spiral downward. No matter how much you repair them, they can never reach their original condition. Eventually, you're stuck with a 30% ceiling and constant breakdowns.

### The Immortal (Legendaries)

Here's where it gets interesting.

A **legendary workhorse** (DNA ≥ 0.90) is **immune to repair degradation**. Its reliability ceiling never drops. If you maintain it properly - keep fluids topped up, fix things before they catastrophically fail - that tractor can run for **100,000 hours** and still be at peak performance.

No exaggeration. If you never let it break down, a legendary tractor **literally lasts forever**.

This creates one of the mod's most powerful asymmetries: that "great deal" lemon becomes exponentially more expensive to own, while that expensive workhorse becomes cheaper every year you keep it.

---

## How DNA is Assigned

### New Vehicles (Dealership Purchase)

When you buy brand-new from the shop:

- **Range**: 0.30 to 1.0 (dealerships don't sell obvious lemons)
- **Average**: ~0.60 (slight quality bias)
- **Distribution**: Bell curve centered around 0.6

You're getting factory-fresh equipment, but there's still variance. Some roll off the line better than others.

### Used Vehicles (Marketplace)

DNA is **correlated with the quality tier you search for**:

| Quality Tier | DNA Range | Avg DNA | Lemon Chance | Workhorse Chance |
|--------------|-----------|---------|--------------|------------------|
| **Poor** | 0.00-0.70 | ~0.30 | ~45% 🍋🍋 | ~0% |
| **Any** | 0.00-0.85 | ~0.40 | ~35% 🍋 | ~5% |
| **Fair** | 0.15-0.85 | ~0.50 | ~20% | ~10% |
| **Good** | 0.30-0.95 | ~0.60 | ~5% | ~20% ⭐ |
| **Excellent** | 0.50-1.00 | ~0.75 | ~0% | ~40% ⭐⭐ |

**Key Insight**: Sellers know when they have a lemon. They price accordingly. A "Poor" quality vehicle is cheap for a reason - probably bad DNA. An "Excellent" vehicle costs more because it's likely a hidden gem.

But there's variance! You CAN find a workhorse in the "Poor" tier (DNA 0.65) - someone didn't know what they had. You CAN get a lemon in "Fair" tier (DNA 0.20) - it looked okay but has issues.

Gambling on "Poor" quality is literally gambling on DNA.

---

## What DNA Affects

### 1. Reliability Ceiling Degradation

**The primary effect.** Each time you repair a vehicle, its maximum achievable reliability drops slightly. The worse the DNA, the faster it degrades.

| DNA Type | Degradation per Repair | After 50 Repairs |
|----------|------------------------|------------------|
| Lemon | ~1% | Ceiling at 50% |
| Average | ~0.5% | Ceiling at 75% |
| Workhorse | ~0.25% | Ceiling at 87.5% |
| **Legendary** | **0%** | **Ceiling still 100%** |

This compounds over hundreds of hours. A lemon becomes unrepairable. A legendary stays pristine.

### 2. Seller Personality (Negotiations)

**The first clue you'll notice.** When buying used, the seller's willingness to negotiate is tied to DNA:

| DNA Range | Seller Type | Behavior |
|-----------|-------------|----------|
| 0.00-0.29 | **Desperate** | Accepts 65%+ of asking price. Eager to unload. |
| 0.30-0.49 | Motivated | Accepts 75%+. Some wiggle room. |
| 0.50-0.69 | Reasonable | Accepts 85%+. Standard negotiation. |
| 0.70-0.89 | Firm | Accepts 92%+. Don't lowball. |
| 0.90-1.00 | **Immovable** | Accepts 98%+. They know what they have. |

**This is HUGE.** If a seller is desperate, that's a red flag. If they're immovable and won't budge on price, that's often a green flag.

### 3. RVB Part Lifetimes (Real Vehicle Breakdowns mod)

If you have RVB installed, DNA affects part durability:

| DNA Type | Part Lifetime Multiplier |
|----------|--------------------------|
| Lemon | **0.6x** (parts fail 40% faster) |
| Average | 1.0x (normal) |
| Workhorse | **1.4x** (parts last 40% longer) |
| Legendary | 1.4x **+ immune to repair wear** |

A lemon's engine, transmission, and hydraulics fail faster. A workhorse's parts last significantly longer. Over 1000 hours, this is the difference between 5 breakdowns and 15 breakdowns.

### 4. RVB Repair/Breakdown Degradation

When RVB parts fail or get repaired:

- **Lemons**: Take full degradation damage (parts lose 2% lifetime per repair, 8% per breakdown)
- **Average**: Take normal damage (1% per repair, 5.5% per breakdown)
- **Legendaries**: Take **reduced** damage (0% per repair if DNA ≥ 0.90, only 30% breakdown damage if DNA ≥ 0.95)

This creates a **vicious cycle** for lemons (break down → repair → degrade → break down faster) and a **virtuous cycle** for legendaries (rarely break → minimal wear → last forever).

### 5. Tire Wear Rate (Use Up Your Tyres mod)

If you have UYT installed:

| DNA Type | Tire Wear Multiplier |
|----------|----------------------|
| Lemon | 1.4x (wear 40% faster) |
| Average | 1.0x |
| Workhorse | 0.6x (wear 40% slower) |

Combined with tire quality tiers (Retread 2x, Normal 1x, Quality 0.67x), this means:

- **Lemon + Retread tires**: 2.0 × 1.4 = **2.8x wear rate** (tire hell)
- **Workhorse + Quality tires**: 0.67 × 0.6 = **0.4x wear rate** (tires last forever)

---

## Discovering DNA

You'll never see "DNA: 0.73" on a stats screen. Instead, you piece it together from clues.

### Before Buying

#### 1. Seller Behavior (Negotiation Screen)

**Before you make an offer**, the mechanic gives you a psychological assessment:

- *"They seem pretty eager to sell..."* → Desperate (likely lemon)
- *"Seems like a reasonable person"* → Reasonable (average DNA)
- *"This seller knows exactly what they have"* → Immovable (likely workhorse)

If they won't negotiate? That's often a GOOD sign. They're confident in the quality.

#### 2. Inspection Report Quote (Post-Inspection)

After paying for an inspection, the mechanic gives you **one quote** from a pool of 50 possibilities, grouped by DNA tier. Examples:

| DNA Tier | Example Quote |
|----------|---------------|
| Catastrophic (0.00-0.09) | *"I'd burn some sage before driving this one off the lot."* |
| Terrible (0.10-0.19) | *"If machines could be cursed, this one surely is."* |
| Poor (0.20-0.29) | *"She'll run, but don't expect her to thank you for it."* |
| Below Average (0.30-0.39) | *"She's about as reliable as a screen door on a submarine."* |
| Average (0.50-0.59) | *"She'll give you fair service for fair treatment."* |
| Above Average (0.60-0.69) | *"Whoever put this together knew what they were doing."* |
| Good (0.70-0.79) | *"This one came out of the factory right."* |
| Excellent (0.80-0.89) | *"Now THIS is how they should all be built."* |
| Outstanding (0.90-0.94) | *"In 30 years, I've seen maybe a dozen this well built."* |
| **Legendary (0.95-1.00)** | *"This one here's got more soul than a Sunday gospel choir."* |

Pay attention to the **tone**:
- Superstitious language ("cursed", "burn sage", "bad juju") → **RUN AWAY**
- Technical language ("tolerances", "factory right") → Neutral to positive
- Enthusiastic praise ("keeper", "hold onto this one") → **BUY IT**

### After Buying

#### 3. Ownership Experience

The ultimate test. Over hundreds of hours:

- **Does it keep breaking down?** → Probably a lemon
- **Does each repair make things worse?** → Definitely a lemon
- **Has it run 5,000 hours with minimal issues?** → You got a workhorse
- **Can you repair it to 95%+ even after 50 repairs?** → You got a legendary

#### 4. Repair Ceiling Tracking

Watch the **maximum achievable reliability** after repairs:

```
Year 1, Repair #5:  Engine maxes out at 98% → Good start
Year 2, Repair #10: Engine maxes out at 96% → Slight drop
Year 3, Repair #15: Engine maxes out at 92% → Worrying
Year 4, Repair #20: Engine maxes out at 85% → This is a lemon
```

If the ceiling stays above 95% even after 20+ repairs → **You have a legendary**.

---

## Reliability Impact

DNA affects **how fast vehicles degrade**, not whether they break. Even a legendary workhorse will malfunction if you neglect fluids!

### Malfunction Frequency by DNA Tier

Lemons don't necessarily break MORE often from the start. They break MORE OFTEN OVER TIME because:

1. Each repair lowers their max reliability ceiling
2. Lower ceiling = more frequent malfunctions
3. More malfunctions = more repairs
4. More repairs = lower ceiling
5. **Death spiral**

Example timeline for a lemon vs legendary (same maintenance):

| Hours | Lemon Ceiling | Lemon Malfunctions | Legendary Ceiling | Legendary Malfunctions |
|-------|---------------|-------------------|-------------------|------------------------|
| 0-500 | 100% | 2 | 100% | 1 |
| 500-1000 | 98% | 3 | 100% | 1 |
| 1000-2000 | 93% | 6 | 100% | 2 |
| 2000-5000 | 81% | 18 | 100% | 4 |
| 5000+ | 65% | **Constant problems** | 100% | **Rare issues** |

By 5000 hours, the lemon is in the shop every other week. The legendary still runs like new.

### The Fluid System Multiplier

DNA is separate from maintenance. A legendary workhorse with **low oil** will still:

- Overheat
- Misfire
- Eventually seize

But when you repair it, the ceiling stays at 100%. A lemon with perfect fluids still degrades every repair.

**Key Lesson**: DNA determines long-term durability. Maintenance determines short-term reliability. You need BOTH.

---

## Seller Behavior

### Why Desperate Sellers are Red Flags

When you find a used vehicle with a desperate seller:

- They accept lowball offers (65% of asking)
- They're eager to close the deal
- They won't counter-offer aggressively

**Question**: Why are they so eager to sell?

**Answer**: Because they KNOW it's a lemon. They've owned it for 2 years, repaired it 15 times, and watched the reliability ceiling drop from 100% to 85%. They're cutting their losses.

You're getting a "great deal" on a money pit.

### Why Immovable Sellers are Green Flags

When a seller won't budge below 98% of asking:

- They're confident in the quality
- They've owned it for years with minimal issues
- They know other buyers will pay full price

**Question**: Why won't they negotiate?

**Answer**: Because it's a workhorse (DNA 0.80+), possibly legendary (0.90+). They've repaired it 30 times and the ceiling is still 98%. They know what they have and they're not desperate.

You're paying a premium for a machine that will outlast three lemons.

### The Correlation Table

| Seller Type | DNA Range | Acceptance Threshold | Typical Outcome |
|-------------|-----------|----------------------|-----------------|
| Desperate | 0.00-0.29 | 65%+ | Lemon - avoid unless you enjoy pain |
| Motivated | 0.30-0.49 | 75%+ | Below average - gamble |
| Reasonable | 0.50-0.69 | 85%+ | Average - safe bet |
| Firm | 0.70-0.89 | 92%+ | Workhorse - worth the premium |
| Immovable | 0.90-1.00 | 98%+ | **Legendary - pay asking price** |

**Strategy**: Don't always go for the "best deal". Sometimes paying 95% of asking for an immovable seller is smarter than paying 70% for a desperate seller.

---

## RVB Integration

When Real Vehicle Breakdowns (RVB) is installed, DNA creates a **unified progressive degradation system** across both mods.

### Phase 1: Initial DNA Multiplier

When you purchase a used vehicle, DNA affects starting RVB part lifetimes:

```
Lemon (DNA 0.0):     Parts spawn at 60% of normal lifetime
Average (DNA 0.5):   Parts spawn at 100% of normal lifetime
Workhorse (DNA 1.0): Parts spawn at 140% of normal lifetime
```

This means a lemon's transmission might be rated for 600 hours instead of 1000 hours. A workhorse's transmission might last 1400 hours.

### Phase 2: Repair Degradation

Every time you repair (vanilla workshop OR RVB service):

- **Legendary (DNA ≥ 0.90)**: IMMUNE - parts don't lose lifetime
- **Workhorse (DNA 0.80)**: -0.4% lifetime per repair
- **Average (DNA 0.50)**: -1.0% lifetime per repair
- **Lemon (DNA 0.0)**: -2.0% lifetime per repair

After 50 repairs:
- **Lemon**: Parts at 44% of original lifetime (spiraling toward failure)
- **Average**: Parts at 61% of original lifetime (normal wear)
- **Legendary**: Parts at 89% of original lifetime (minimal degradation)

### Phase 3: Breakdown Degradation

When an RVB part actually FAILS (not just repaired preventatively):

- **Everyone takes damage**, but lemons take more
- **Legendary (DNA ≥ 0.95)**: Takes only 30% of normal breakdown damage

After 5 major breakdowns:
- **Lemon**: -34% part lifetime (compounding the death spiral)
- **Average**: -25% part lifetime
- **Legendary**: -11% part lifetime (resilient)

### The Immortal Legendary

Here's the kicker:

A **legendary workhorse (DNA ≥ 0.95)** that **never breaks down** loses **ZERO RVB part lifetime**.

```
Year 1:  Transmission lifetime = 1400 hours (140% of base 1000)
Year 5:  Transmission lifetime = 1400 hours (maintained, no breakdowns)
Year 10: Transmission lifetime = 1400 hours (still perfect)
Year 50: Transmission lifetime = 1400 hours (literally immortal)
```

If you maintain it properly - keep fluids topped up, fix issues before they cascade - that legendary tractor can run for **real-world decades** and never need a rebuild.

This is the asymmetry that makes DNA so powerful: lemons spiral down, legendaries stay perfect.

---

## Mechanic Quotes

The inspection report includes **50 unique mechanic quotes** (5 per DNA tier) that hint at hidden quality. Mechanics never tell you the exact DNA number - they give you a colorful assessment.

### Quote Archetypes

Quotes come in three flavors:

1. **Technical** - Objective observations (*"Acceptable tolerances. Barely."*)
2. **Superstitious** - Mysterious warnings (*"This one's cursed, I tell ya."*)
3. **Country Wisdom** - Folksy sayings (*"Finer than frog hair split four ways."*)

### Reading Between the Lines

| Quote Theme | What It Means | DNA Range |
|-------------|---------------|-----------|
| **Supernatural dread** ("burn sage", "cursed", "bad juju") | **RUN.** This is a catastrophic lemon. | 0.00-0.19 |
| **Heavy skepticism** ("parts tractor", "screen door on submarine") | Major concerns. High lemon risk. | 0.20-0.39 |
| **Tepid neutrality** ("adequate", "she'll get the job done") | Meh. Average at best. | 0.40-0.59 |
| **Genuine approval** ("knew what they were doing", "good bones") | Quality build. Likely workhorse. | 0.60-0.79 |
| **Enthusiastic praise** ("keeper", "how they should all be built") | Excellent. Very likely workhorse. | 0.80-0.89 |
| **Rare reverence** ("a dozen this well built", "guardian angels") | **BUY IT.** This is legendary. | 0.90-1.00 |

### Example Quotes by Tier

#### Catastrophic Lemons (0.00-0.09)

> *"I'd burn some sage before driving this one off the lot."*

> *"This thing's got more bad juju than a broken mirror factory."*

> *"I'm genuinely surprised this made it to the lot."*

**Translation**: This machine is fundamentally broken. Walk away.

#### Terrible Lemons (0.10-0.19)

> *"If machines could be cursed, this one surely is."*

> *"My cousin had one like this. Used it for a chicken coop after."*

**Translation**: Severe quality issues. Expect constant problems.

#### Poor Quality (0.20-0.29)

> *"She'll run, but don't expect her to thank you for it."*

> *"Some tractors attract trouble like a lightning rod. This is one of 'em."*

**Translation**: It functions, but you'll regret owning it.

#### Below Average (0.30-0.39)

> *"She's about as reliable as a screen door on a submarine."*

> *"Not saying it's haunted, but I wouldn't leave it running alone at night."*

**Translation**: Mediocre build. Below-average DNA. Gamble.

#### Average (0.50-0.59)

> *"Right down the middle. Nothing remarkable, nothing concerning."*

> *"She'll give you fair service for fair treatment."*

**Translation**: Standard factory quality. What most vehicles are.

#### Above Average (0.60-0.69)

> *"Whoever put this together knew what they were doing."*

> *"Some machines just want to work. This one's got that spirit in her."*

**Translation**: Decent quality. Starting to enter workhorse territory.

#### Good Quality (0.70-0.79)

> *"This one came out of the factory right."*

> *"Now that's the kind of iron my grandpappy would've been proud to park in the barn."*

**Translation**: Quality build. Solid workhorse.

#### Excellent Quality (0.80-0.89)

> *"Now THIS is how they should all be built."*

> *"Finer than frog hair split four ways - and that's sayin' somethin'."*

**Translation**: Exceptional build. Strong workhorse, possible legendary.

#### Outstanding (0.90-0.94)

> *"In 30 years, I've seen maybe a dozen this well built."*

> *"If I believed in lucky stars, I'd say this one was born under a whole constellation."*

**Translation**: Rare quality. Almost certainly legendary.

#### Legendary (0.95-1.00)

> *"This one here's got more soul than a Sunday gospel choir."*

> *"Hold onto this one. You won't find another like it."*

> *"This one's got guardian angels working overtime in the engine bay."*

**Translation**: **This is a unicorn. Buy it and never sell it.**

---

## Tips & Strategies

### For Buyers

#### 1. Don't Chase the Cheapest Deal

A "Poor" quality vehicle at 60% off might seem like a steal, but:

- 45% chance it's a lemon (DNA < 0.30)
- Repair costs will be 13-20% of new price
- Ceiling will degrade rapidly
- Resale value will tank

**Better strategy**: Pay 80% for "Good" quality. Only 5% lemon chance, minimal repairs, holds value.

#### 2. Read the Seller's Body Language

Before making an offer, check the mechanic's whisper:

- *"They seem eager to sell"* → Offer 70% and expect acceptance → **RED FLAG**
- *"They know what they have"* → Offer 95% or walk → **GREEN FLAG**

If they're desperate, there's usually a reason. If they're stubborn, they're usually confident.

#### 3. Pay for Inspections

The $2,000-$5,000 inspection fee is **always worth it**. The mechanic's quote alone can save you $50,000:

- Superstitious language = avoid
- Neutral language = average
- Enthusiastic praise = buy immediately

#### 4. Wait for Storms

Weather affects seller psychology. Negotiate during:

- **Hail**: +12% acceptance bonus
- **Storm**: +8% acceptance bonus
- **Rain**: +5% acceptance bonus

A firm seller (92% threshold) during a hailstorm accepts at 80%. Use this to get workhorses at a discount.

#### 5. Search "Good" or "Excellent" for Workhorses

| Quality Tier | Workhorse Chance (DNA > 0.70) |
|--------------|-------------------------------|
| Poor | ~0% |
| Any | ~5% |
| Fair | ~10% |
| **Good** | **~20%** ⭐ |
| **Excellent** | **~40%** ⭐⭐ |

If you want a long-term keeper, search "Excellent" and pay the premium. 40% workhorse chance is worth the extra cost.

**Yes, you'll pay 80-90% of new price**, but you're essentially buying **insurance against the lemon lottery**. The 10-20% premium buys you:

- Peace of mind (near-zero lemon risk)
- Minimal repair costs (0-6% damage)
- Long-term value (workhorses hold resale value)
- Fewer shop visits (less downtime)

Think of it this way: a $90k "Excellent" tractor that lasts 10,000 hours costs $9/hour. A $50k "Poor" lemon that needs $40k in repairs over 3,000 hours costs $30/hour. The cheap one is actually 3x more expensive to own.

### For Sellers

#### 6. Repair Legendaries, Sell Lemons

If you discover you have a legendary (ceiling still 100% after 20+ repairs):

- **Keep it.** This machine will last your entire playthrough.
- Invest in maintenance
- Never sell unless you're upgrading to a bigger legendary

If you discover you have a lemon (ceiling dropping fast):

- **Sell it ASAP.** Before the ceiling drops below 70%.
- Use National Agent for best price
- Don't repair it first - not worth it

#### 7. Track Ceiling Degradation

After every 5 repairs, check the maximum achievable reliability:

```
Repair #5:  Max 98% → Probably workhorse
Repair #10: Max 96% → Workhorse confirmed
Repair #15: Max 94% → Still good
Repair #20: Max 92% → Starting to show age (or lemon)
Repair #25: Max 87% → Lemon confirmed, consider selling
```

If the ceiling drops below 90% within 20 repairs → **you have a lemon**.

#### 8. Breed a Fleet of Legendaries

Once you identify a legendary, **never sell it**. Over time, you can assemble a fleet of 3-4 legendaries that:

- Never degrade (ceiling immune)
- Last 100,000+ hours each
- Require minimal maintenance
- Hold 90%+ resale value even when "old"

This is the endgame: a farm of immortal workhorses that outlast empires.

### For Long-Term Players

#### 9. The "Proven Workhorse" Strategy

Buy "Poor" or "Any" quality (cheap), run it for 1000 hours, track the ceiling:

- If ceiling stays above 95% → **You found a hidden gem.** Keep it forever.
- If ceiling drops below 85% → **Lemon.** Sell immediately.

This is high-risk, high-reward. You might waste $20k on repairs only to discover a lemon. Or you might find a legendary for 50% off.

#### 10. Use RVB Fault Patterns as Confirmation

If you have RVB installed, fault frequency confirms DNA:

- **Constant faults** (every 200-300 hours) → Lemon
- **Occasional faults** (every 800-1000 hours) → Average
- **Rare faults** (every 1500+ hours) → Workhorse

After 3-4 faults, you'll know if you got lucky or not.

#### 11. The "Retirement Fund" Tractor

When you find a legendary, treat it like an investment:

- Maintain fluids religiously
- Fix issues immediately (prevent breakdowns)
- Never let it catastrophically fail

That legendary with DNA 0.98 will still be worth 85% of new price after 10,000 hours. You can sell it for nearly what you paid, even a decade later.

Lemons lose 50% value in the first 2000 hours. Legendaries lose 10% value in 10,000 hours.

---

## Hidden Quality Reveals

Here are the subtle hints the game gives you about DNA:

| Observation | DNA Interpretation |
|-------------|-------------------|
| Seller accepts 70% offer immediately | Desperate → DNA likely 0.00-0.29 (lemon) |
| Seller rejects 95% offer | Immovable → DNA likely 0.90-1.00 (legendary) |
| Mechanic says "burn sage" | Catastrophic → DNA 0.00-0.09 (run away) |
| Mechanic says "guardian angels" | Legendary → DNA 0.95-1.00 (BUY IT) |
| Ceiling drops 5% after 10 repairs | Lemon → DNA ~0.00-0.30 |
| Ceiling drops <1% after 20 repairs | Legendary → DNA ~0.90-1.00 |
| RVB faults every 300 hours | Lemon → DNA < 0.30 |
| RVB faults every 1500+ hours | Workhorse → DNA > 0.70 |
| Tire wear 2x faster than expected | Lemon DNA multiplier (if UYT installed) |
| Tire wear 40% slower than expected | Workhorse DNA multiplier (if UYT installed) |

Pay attention. The game is always telling you a story - you just have to listen.

---

## Final Thoughts

Vehicle DNA is the heart of UsedPlus's used marketplace. It transforms buying equipment from a simple transaction into a **strategic gamble** where observation, patience, and intuition matter.

Some players will chase the cheapest deals and end up with garages full of lemons. Others will pay premiums for "Excellent" quality and build fleets of immortal workhorses.

The beauty is: **you don't know until you've owned it for a while**.

That desperate seller might be unloading a hidden gem they didn't appreciate. That immovable seller might be overconfident about an average tractor. The mechanic's quote is a hint, not a guarantee.

Over time, you'll develop an instinct. You'll learn to read the signs. You'll know when to walk away and when to pay asking price.

And when you finally find that legendary workhorse - the one with DNA 0.97 that still runs like new after 5000 hours - you'll understand why the seller wouldn't budge on price.

Because you won't either.

---

*Last updated: 2026-01-27*
*Part of the FS25_UsedPlus mod documentation*
*For more information, see the [README](https://github.com/XelaNull/FS25_UsedPlus/blob/main/README.md) and [Workhorse/Lemon Scale](https://github.com/XelaNull/FS25_UsedPlus/blob/main/docs/WORKHORSE_LEMON_SCALE.md)*
