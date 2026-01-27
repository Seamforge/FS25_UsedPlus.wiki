# Vehicle DNA

Every vehicle in UsedPlus has a hidden **DNA value** (0.0-1.0) assigned when it spawns. This value **never changes** and determines the vehicle's long-term behavior.

## DNA Ranges

| DNA | Type | Description |
|-----|------|-------------|
| 0.00-0.29 | **Lemon** | Built on a Monday. Repairs make it worse. |
| 0.30-0.69 | **Average** | Normal vehicle. Standard degradation. |
| 0.70-0.89 | **Workhorse** | Reliable performer. Minimal degradation. |
| 0.90-1.00 | **Legendary** | Perfect build. Immune to repair degradation. |

## How DNA Affects Your Vehicle

### Repair Degradation (Reliability Ceiling)

Every repair lowers your vehicle's maximum reliability ceiling - but DNA determines how much:

| DNA Type | Ceiling Loss Per Repair |
|----------|------------------------|
| Lemon | **1.0%** (2% for extensive repairs) |
| Average | **0.5%** (1% for extensive) |
| Workhorse | **0.25%** (0.4% for extensive) |
| Legendary | **0%** (immune!) |

### The Lemon Death Spiral

A lemon (DNA 0.15) starts at 100% max reliability ceiling:
- After 10 repairs: 90% ceiling
- After 25 repairs: 75% ceiling
- After 50 repairs: 50% ceiling
- Eventually: Can never be repaired above 30%

**Get rid of lemons early.** The longer you keep them, the worse they get.

### The Legendary Immortal

A legendary (DNA 0.95) with proper maintenance:
- **Never loses reliability ceiling**
- Can run for 100,000+ hours at peak performance
- Worth paying a premium for

## Finding Out DNA

DNA is hidden - you can't see the number directly. But you can get hints:

### Vehicle Inspection

When you [[inspect a used vehicle|Used Marketplace]], the mechanic gives quotes that hint at DNA:

| DNA Range | Example Quote |
|-----------|---------------|
| 0.00-0.09 (Catastrophic) | *"I'd burn some sage before driving this one off the lot..."* |
| 0.10-0.19 (Terrible) | *"The gremlins have set up permanent residence in this one."* |
| 0.20-0.29 (Poor) | *"She's been ridden hard and put away wet, I'm afraid."* |
| 0.30-0.39 (Below Average) | *"Nothing a little TLC couldn't improve... eventually."* |
| 0.40-0.59 (Average) | *"About what you'd expect from the factory."* |
| 0.60-0.69 (Above Average) | *"Someone took care of this one. You can tell."* |
| 0.70-0.79 (Good) | *"This is what we call a 'keeper' in the business."* |
| 0.80-0.89 (Excellent) | *"Built on a Friday when everyone was happy, I reckon."* |
| 0.90-0.94 (Outstanding) | *"In 30 years, I've seen maybe a dozen this well built."* |
| 0.95-1.00 (Legendary) | *"If machines had souls, this one's is blessed by the farming gods."* |

**There are 50 unique quotes** - 5 per DNA tier.

## DNA and Seller Personality

In the [[Used Marketplace]], seller personality is tied to DNA:

| DNA | Seller Type | Behavior |
|-----|-------------|----------|
| 0.00-0.20 | **Desperate** | Knows it's a lemon, wants to unload |
| 0.20-0.40 | **Motivated** | Suspects issues, willing to deal |
| 0.40-0.60 | **Reasonable** | Doesn't know either way |
| 0.60-0.80 | **Firm** | Knows it runs well |
| 0.80-1.00 | **Immovable** | Has a workhorse, won't negotiate |

## DNA and Mod Integration

### Real Vehicle Breakdowns (RVB)

DNA affects RVB part lifetimes:

| DNA Type | Part Lifetime Multiplier |
|----------|-------------------------|
| Lemon | 0.6x (parts fail faster) |
| Average | 1.0x (normal) |
| Workhorse | 1.4x (parts last longer) |
| Legendary | 1.4x |

### Use Up Your Tyres (UYT)

DNA affects tire wear rates:

| DNA Type | Wear Multiplier |
|----------|----------------|
| Lemon | 1.4x (wears faster) |
| Average | 1.0x |
| Workhorse | 0.6x (wears slower) |

## Strategy Tips

1. **Always inspect before buying used** - The inspection fee is worth avoiding a lemon
2. **New vehicles are random** - You might get a lemon from the dealer too
3. **Legendaries are rare** - Don't expect to find many
4. **Sell lemons early** - Before the death spiral sets in
5. **Keep workhorses forever** - They're worth maintaining

---

**Related:**
- [[Used Marketplace]]
- [[Inspection System]]
- [[Service Truck]] - Can restore reliability ceiling
