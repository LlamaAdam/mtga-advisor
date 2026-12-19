# Miku / Trostani — first flow reports (2026-12-19)

24 games per deck on the patched Forge (per-turn hand, mana and card
logging), each deck alone against three filler seats (Muxus goblins
twice, Ezuri elves once). CI run `sim-flow`, head `d357374`. Raw reports
are beside this file. Win counts here are NOT an A/B (different games,
no head-to-head); read them only as context.

| | Current | Batch 1 | Target list |
|---|---|---|---|
| Wins of 24 | 10 | 17 | 15 |
| Lands on battlefield, turn 5 | 4.67 | 4.79 | 6.00 |
| Lands on battlefield, turn 8 | 6.50 | 6.10 | 8.21 |
| Land drop missed on turn 5 (games of 24) | 8 | 11 | 8 |
| Commander first cast (avg turn) | 5.95 | 6.22 | 5.00 |
| Cards in hand at turn 9 | 2.0 | 3.8 | 2.5 |
| Mana unused at turn 9 | 5.9 | 1.5 | 4.5 |

## What the logs say

1. **The decks are a land behind by turn 5 and nearly two behind by
   turn 8.** Every missed land drop was "no land in hand" (the pilot
   never held one back), and it starts on turn 4 in a third of games.
   The target list misses drops just as often but is at 6.0 lands on
   turn 5 against 4.7, because its ramp spells put lands onto the
   battlefield. This is the clearest flow problem, and it matches the
   handoff's own batch order (ramp next).
2. **The commander comes down a turn later than in the target list**
   (turn 6 against turn 5 for a four-mana commander).
3. **Current runs out of cards; Batch 1 does not.** By turn 9 Current
   holds 2 cards with almost 6 mana unused. Batch 1 holds about 4 and
   leaves 1.5 unused. That is the measurable effect of the batch.
4. **The target list floods late** (12+ lands and 13 mana unused by
   turn 12 in the few games that go that long).

## What the pilot did with specific cards (Batch 1, 24 games)

| Card | Times seen | Times cast | Turns held while affordable |
|---|---|---|---|
| Exalted Sunborn | 11 | 11 | 1 |
| Ocelot Pride | 5 | 4 | 6 |
| Ojer Taq, Deepest Foundation | 4 | 3 | 4 |
| Angelic Accord | 4 | 1 | 13 |
| Anointed Procession | 8 | 5 | 27 |
| Parallel Lives | 5 | 2 | 25 |
| Halo Fountain | 5 | 2 | 22 |
| Second Harvest | 4 | 0 | 24 |
| Phyrexian Processor | 4 | 0 | 25 |
| Seedborn Muse | 7 | 4 | 23 |

- Three of the four batch-1 adds are cast promptly, so the sim does
  exercise them.
- **Angelic Accord was cast once in four sightings.** Forge's own script
  flags it as poorly piloted. The sim therefore cannot judge the
  contested Accord-for-Lathiel swap; that one is for real games.
- **The pilot sits on the token doublers.** Anointed Procession and
  Parallel Lives were held for 25+ affordable turns each and often not
  cast. Second Harvest and Phyrexian Processor were never cast. The sim
  is undervaluing the deck's engine, so its win rates understate what a
  human gets from these cards.
- Heroic Intervention, Rootborn Defenses and Grand Crescendo top the
  "held" list in every deck. That is correct play (protection held for
  a wipe), not a stall.

## Caveats

- 24 games per deck; land and mana averages are stable enough to read,
  per-card rows with 4-8 sightings are thin.
- "Affordable" uses Forge's own mana estimate, which overcounts some
  producers, so the held-while-affordable column errs high.
- Opponents are two fixture lists, not a Bracket 3 pool.
