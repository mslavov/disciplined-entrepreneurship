# Disciplined Entrepreneurship: Step Dependencies & Iteration Loops

This document explains how the 24 steps connect, which must be sequential, and when to iterate back to earlier steps.

---

## Core Framework Principle

**"Sequential but not linear"** - Steps should generally be completed in order, but you will revisit and revise earlier steps as you learn more.

---

## The Six Themes and Their Steps

```
THEME 1: WHO IS YOUR CUSTOMER?
├── Step 1: Market Segmentation
├── Step 2: Select Beachhead Market
├── Step 3: Build End User Profile
├── Step 4: Calculate Beachhead TAM
└── Step 5: Profile the Persona

THEME 2: WHAT CAN YOU DO FOR YOUR CUSTOMER?
├── Step 6: Full Life Cycle Use Case
├── Step 7: High-Level Product Specification
├── Step 8: Quantify Value Proposition
├── Step 9: Identify Next 10 Customers
├── Step 10: Define Your Core
└── Step 11: Chart Competitive Position

THEME 3: HOW DOES CUSTOMER ACQUIRE YOUR PRODUCT?
├── Step 12: Determine DMU
└── Step 13: Map Acquisition Process

THEME 4: HOW DO YOU MAKE MONEY?
├── Step 14: Calculate Follow-on TAM
├── Step 15: Design Business Model
├── Step 16: Set Pricing Framework
├── Step 17: Calculate LTV
├── Step 18: Map Sales Process
└── Step 19: Calculate COCA

THEME 5: HOW DO YOU DESIGN AND BUILD?
├── Step 20: Identify Key Assumptions
├── Step 21: Test Key Assumptions
├── Step 22: Define MVBP
└── Step 23: Show Dogs Eat Dog Food

THEME 6: HOW DO YOU SCALE?
└── Step 24: Develop Product Plan
```

---

## Critical Sequential Dependencies

### Foundation Chain (Steps 1-5)

These steps MUST be completed in sequence:

```
Step 1 (Segmentation) ──▶ Step 2 (Beachhead) ──▶ Step 3 (End User) ──▶ Step 4 (TAM) ──▶ Step 5 (Persona)
```

**Rationale:**
- You can't select a beachhead without first identifying market segments
- You can't profile an end user without knowing which market
- TAM requires knowing your specific target market
- Persona is a detailed version of the end user from a specific market

---

### Value Proposition Chain (Steps 5-11)

```
Step 5 (Persona)
    │
    ├──▶ Step 6 (Life Cycle Use Case)
    │         │
    │         └──▶ Step 7 (Product Spec)
    │                    │
    │                    └──▶ Step 8 (Value Prop)
    │
    └──▶ Step 9 (Next 10 Customers) ◀──┐
              │                        │
              └─── validates ──────────┘

Step 10 (Core) ──▶ Step 11 (Competitive Position)
```

**Rationale:**
- Persona must be defined before mapping their experience
- Product spec flows from understanding the use case
- Value proposition quantifies what the product spec delivers
- Next 10 Customers validates that your persona isn't unique

---

### Customer Acquisition Chain (Steps 5, 12-13)

```
Step 5 (Persona)
    │
    └──▶ Step 12 (DMU) ──▶ Step 13 (Acquisition Process)
```

**Rationale:**
- DMU identifies WHO makes buying decisions (may differ from end user)
- Acquisition process maps HOW those people make decisions

**Important:** The DMU often includes people other than the persona. The end user (persona) may not be the economic buyer.

---

### Unit Economics Chain (Steps 15-19)

```
Step 15 (Business Model)
    │
    └──▶ Step 16 (Pricing)
              │
              └──▶ Step 17 (LTV)
                        │
Step 13 (Acquisition) ──┴──▶ Step 18 (Sales Process)
                                    │
                                    └──▶ Step 19 (COCA)
                                              │
                                              ▼
                                    LTV:COCA Ratio Check
                                    (Must be ≥ 3:1)
```

**Rationale:**
- LTV calculation requires business model and pricing first
- COCA calculation requires understanding the sales process
- LTV must be calculated before COCA to know what you can afford to spend

---

### Validation Chain (Steps 20-23)

```
Step 20 (Identify Assumptions)
    │
    └──▶ Step 21 (Test Assumptions)
              │
              └──▶ Step 22 (Define MVBP)
                        │
                        └──▶ Step 23 (Dogs Eat Dog Food)
```

**Rationale:**
- You can't test assumptions without first identifying them
- MVBP integrates your most important validated assumptions
- Step 23 proves customers will actually pay

---

## Parallel Opportunities

### Steps That Can Run in Parallel (With Caution)

**Steps 10-11: Core and Competitive Position**
- These inform each other
- Can work on them in the same session
- But having Core clarity first makes positioning easier

**Step 14: Follow-on Markets TAM**
- Designed as a brief "sightline raising" exercise
- Can be done as a sidebar during Steps 12-13
- Should NOT distract from beachhead focus

### Warning: Do NOT Run These in Parallel

- **Multiple beachhead markets** - Focus is critical
- **Steps 1-5** - Must be sequential to build on each other
- **Unit economics (15-19)** - Each depends on the previous

---

## Major Iteration Loops

### Loop 1: Persona Validation (Steps 5-9)

```
┌─────────────────────────────────────────┐
│                                         │
▼                                         │
Step 5 (Persona) ──▶ Steps 6-8 ──▶ Step 9 (Next 10)
                                          │
                                          │ If Next 10 reveals
                                          │ persona isn't representative
                                          │
                                          └───── Revise Persona
```

**When to iterate:** If you can't find 10 customers who match your persona and have the same pain, revise your persona or beachhead.

---

### Loop 2: Acquisition Reality Check (Steps 12-13)

```
┌─────────────────────────────────────────────────────┐
│                                                     │
▼                                                     │
Steps 1-11 ──▶ Step 12 (DMU) ──▶ Step 13 (Acquisition)
                                          │
                                          │ If sales cycle too long
                                          │ or market inaccessible
                                          │
                                          └───── Revisit Beachhead
                                                 or Persona
```

**When to iterate:** If the acquisition process reveals your target market is too difficult to access (long sales cycle, can't reach decision makers, regulatory barriers).

---

### Loop 3: Unit Economics Viability (Steps 15-19)

```
┌─────────────────────────────────────────────────────┐
│                                                     │
▼                                                     │
Step 15 (Model) ──▶ Step 16 (Pricing) ──▶ Step 17 (LTV)
                                               │
Step 18 (Sales) ──▶ Step 19 (COCA) ◀───────────┘
         │
         ▼
    LTV:COCA < 3:1 ?
         │
         ├── YES ──▶ Revise Business Model, Pricing, or Sales Process
         │
         └── NO ──▶ Continue to Step 20
```

**When to iterate:** If your LTV:COCA ratio is below 3:1, you must revisit:
- Business model (different revenue model?)
- Pricing (can you charge more?)
- Sales process (can you lower acquisition cost?)
- Or even beachhead market (is there a better segment?)

---

### Loop 4: MVBP Feedback Loop (Steps 22-23)

```
Step 22 (MVBP Definition)
         │
         ▼
    Build MVBP
         │
         ▼
Step 23 (Customer Feedback) ◀──────────┐
         │                             │
         ├── Customers pay & get value │
         │         │                   │
         │         ▼                   │
         │    Continue to Step 24      │
         │                             │
         └── Issues identified ────────┘
              (Iterate on MVBP)
```

**MVBP Requirements:**
1. Customer gets value
2. Customer pays
3. Enables feedback loop for iteration

---

### Loop 5: Crisis/Pivot Loop (Any Step)

Major market changes or fundamental discoveries may require returning to Step 1:

```
Any Step
    │
    │ Major discovery:
    │ - Market doesn't exist
    │ - Can't build the product
    │ - Fundamental assumption wrong
    │
    └──▶ Return to Step 1 and redefine customer segments
```

---

## When to Revisit Each Step

| Step | Trigger for Revision |
|------|---------------------|
| 1 | Market opportunity not viable |
| 2 | Can't access market, competition too strong |
| 3 | End users differ from expectations |
| 4 | TAM too small or too large |
| 5 | Next 10 Customers don't match persona |
| 6 | Customer workflow different than expected |
| 7 | Can't build planned features, or not valued |
| 8 | Value proposition doesn't resonate |
| 9 | Can't find 10 similar customers |
| 10 | Core isn't actually defensible |
| 11 | Not differentiated on key priorities |
| 12 | DMU more complex than expected |
| 13 | Sales cycle too long, hidden obstacles |
| 14 | No viable follow-on markets |
| 15 | Business model doesn't work |
| 16 | Customers won't pay your price |
| 17 | LTV too low |
| 18 | Can't execute sales process |
| 19 | COCA too high (LTV:COCA < 3:1) |
| 20-21 | Key assumptions proven false |
| 22 | MVBP doesn't deliver value |
| 23 | Customers won't pay |
| 24 | No path to scale |

---

## Execution Order Summary

### Strict Sequential (Do in Order)
1. Steps 1-5 (Customer Foundation)
2. Steps 6-8 (Value Proposition Foundation)
3. Steps 12-13 (Acquisition Understanding)
4. Steps 15-19 (Unit Economics)
5. Steps 20-23 (Validation)
6. Step 24 (Scaling Plan)

### Can Run Alongside
- Step 9 can run alongside Steps 6-8 (validation in parallel with development)
- Steps 10-11 can be done in the same session
- Step 14 is a brief sidebar, doesn't block other work

### Key Checkpoints

**After Step 5:** Do you have a clear persona with prioritized purchasing criteria?

**After Step 9:** Can you find 10 customers who look like your persona?

**After Step 13:** Is the sales cycle reasonable? Can you access decision makers?

**After Step 19:** Is LTV:COCA ≥ 3:1?

**After Step 23:** Are customers actually paying?

---

## Framework Execution Flow

```
START
  │
  ▼
Steps 1-5: Customer Discovery
  │
  │ Checkpoint: Clear persona with priorities?
  │   NO ──▶ Iterate
  │
  ▼
Steps 6-11: Value Proposition
  │
  │ Checkpoint: 10+ customers validate?
  │   NO ──▶ Revise persona or beachhead
  │
  ▼
Steps 12-13: Acquisition Understanding
  │
  │ Checkpoint: Accessible market?
  │   NO ──▶ Consider different beachhead
  │
  ▼
Steps 14-19: Business Model & Economics
  │
  │ Checkpoint: LTV:COCA ≥ 3:1?
  │   NO ──▶ Revise model, pricing, or process
  │
  ▼
Steps 20-23: Validation & MVBP
  │
  │ Checkpoint: Customers pay and get value?
  │   NO ──▶ Iterate on MVBP or earlier steps
  │
  ▼
Step 24: Product Plan & Scale
  │
  ▼
REPEAT for each new market (faster each time)
```

---

## Key Principles

1. **Customer first, always** - Every step starts from customer understanding
2. **Iterate constantly** - Expect to revise earlier steps as you learn
3. **Focus over breadth** - Resist the temptation to pursue multiple markets
4. **Unit economics must work** - LTV:COCA ratio is a critical checkpoint
5. **Prove before scaling** - Steps 20-23 validate before Step 24 plans growth

---

## Sources

- Disciplined Entrepreneurship: 24 Steps to a Successful Startup (Bill Aulet)
- [d-eship.com/about/framework](https://www.d-eship.com/about/framework/)
- [MIT Sloan - 6 Questions for Startup Success](https://mitsloan.mit.edu/ideas-made-to-matter/disciplined-entrepreneurship-6-questions-startup-success)
