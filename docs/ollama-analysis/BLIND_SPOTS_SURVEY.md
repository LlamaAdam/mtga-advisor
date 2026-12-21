# Blind spots survey — what the tool cannot see that matters in play (2026-12-19)

Owner ask: "this seems like an obvious area of improvement we should have
worked on. Can you make a subagent to find other areas to work on?"
Read-only survey of commander-builder at `a0bf717` against the owner's
`deckbuilding_rules.yaml`. Findings are from reading source and docs; no
sims were run. Items marked unverified were not checked against live data.

## Every rule in his file vs the code

| Rule | Status | Why |
|---|---|---|
| bracket_legal | checked (adds); approximate (combos) | caps + fast mana enforced; combos only against a cached top-N list |
| no_land_for_spell | approximate | never cuts any land; no land-for-land path, no 39+ exception |
| protected_cards | checked | `Protect=` and `--protect-from` |
| no_gift_removal | blind | no detector for removal that gives the opponent something |
| no_sidegrades | blind, contradicted | the LLM advisor is told to return 4–8 adds and 4–8 cuts |
| engine_pieces | blind | commander oracle text is read only for a creature type |
| combo_check | approximate | detection exists, not a post-swap gate; not Spellbook find-my-combos |
| edhrec_synergy | blind on $$$; inverted | add gate is regular-page inclusion; lift parsed, used nowhere |
| quadrant_theory | blind | no such concept |
| role_for_role | blind | adds and cuts are two unpaired lists; no token roles |
| dead_in_hand | blind | no win-more / needs-N-pieces concept |
| synergy_over_power | wrong direction | default cuts are "absent from EDHREC page": niche cards go first |
| known_gaps | approximate; ramp odds blind | deficits shown on a tile, not consulted when cutting; ramp not modelled |
| traps, self_target_ok | blind | same cause as engine_pieces |
| target_list_rule | violated by defaults | top-liked search has no minimum, recency or theme check; builder seeds from EDHREC's average deck, which his rule forbids |
| ownership | checked | name match; Secret Lair flavor names do not resolve |
| checklist, confidence, probation | blind until the ledger lands | — |
| photo_count | blind | needs his input |
| sim_is_not_the_table | approximate | honoured in framing; only free-text notes record a table reason |

## Ranked gaps (by value to building decks that play well)

1. **Nothing reads what the commander does.** Cause of the most blind
   rules (engine pieces, traps, self-target, synergy over power, and the
   `oracle_vs_commander` column of his ledger). Data is already local
   (Scryfall oracle, Forge scripts). Medium.
2. **No model of the first six turns.** Ramp odds, a play on turns 1–3,
   commander on curve with a follow-up, mana unspent. `consistency.py`
   models lands only and feeds nothing. Independent of Forge's AI; can
   run before and after every swap in seconds. Medium.
3. **No per-card evidence from play.** Whether a specific card sat dead
   in hand or was never used by the AI. Needs card-level events in the
   flow log (now added to the patched-Forge brief). Medium.
4. **Cuts have no reasoning and swaps are not pairs.** Cuts are "not on
   the EDHREC page", alphabetical; no like-for-like upgrade, no "no
   swap". Medium; depends on 1 and theme roles.
5. **Build-from-scratch has no check that the deck functions.** Spine is
   EDHREC's blended average deck; nothing checks curve, early plays,
   enabler/payoff balance or a win route before handing it over. Large;
   depends on 2, 6 and FP-020.
6. **Cannot find or validate a target list by his rule** (real person's
   Moxfield list, 100+ likes, updated within 3 months, on theme, clear
   wincon). Likes and dates are already parsed. Small.
7. **No record of real games.** Probation needs a game entry linked to
   swaps (date, version, pod, what over- or under-performed). Small to
   medium; depends on the ledger.
8. **Sim pods are not his table and the verdict does not show who sat in
   them.** Old and new versions sit at the same table with two fillers.
   Small for disclosure, medium for a "my table" pool.
9. **The health grade measures the wrong things for his deck.** 28% is
   mana sinks plus a combo-protection name list he runs none of, while
   Heroic Intervention, Akroma's Will and Rootborn Defenses go
   uncounted; board-wipe recovery and commander protection unmodelled;
   the instant-speed interaction matrix exists but is not shown. Small
   to medium. (His actual grade was not computed.)
10. **Themes are one count, not enablers / multipliers / payoffs.**
    Extends the token-role gap to counters, lifegain, sacrifice,
    landfall. Medium.
11. **Combo check narrower than his rule.** Cached top-N or a 20-entry
    fallback, not find-my-combos on the full 100. Small. (Proxy access
    to that endpoint unverified.)
12. **No per-deck statement of what Forge's AI cannot pilot.** Forge's
    own scripts flag cards (`AI:RemoveDeck`); Phyrexian Processor is
    flagged in his list. Small; the measured half comes from gap 3.
13. **Small guards with no detector:** gift removal, land-for-land and
    the 39+ exception, Secret Lair flavor names, typed photo count.

## Already handled or already scoped — not re-proposed

Inclusion gate / $$$ page / lift (grading comparison follow-ups); token
roles; "can this deck win" (FP-020); pick-conditioned recommendations and
builder include list (FP-021); ledger, rules loader, guard buckets
(handoff tasks 1–2); flow logging (patched Forge, in progress); ownership
and price; protect list; politics shielding; per-swap sim power (declined
decision); unified card score (failed validation, closed); colour sources
and commander on curve; bracket rules of 2026-12-14; the deck judge.

## Recommended first three

1. Commander-interaction reading (gap 1).
2. Goldfish flow model wired into decisions (gap 2).
3. Card-level events in the flow log (gap 3) — decided now while the
   patched Forge is being built.

Then gap 6 (target-list finder): small, and it feeds both his batch
workflow and the builder.
