# Miku batch 1 — how the handoff graded the swaps vs. what the repo's tools and a second read say (2026-12-19)

Owner ask: "it might also be useful looking at how it graded cards and how
you did." The handoff (`miku_commander_builder_handoff.zip`) graded five
swaps on Adam's Trostani deck. This note checks every gradeable column
against real data captured the same day through the CI lane: Scryfall
oracle text for each card, EDHREC's regular and expensive pages for
Trostani, Selesnya's Voice (13,353 and 1,335 decks), the WotC bracket
update of 2026-12-14, and the Commander Spellbook top-1,500 combos.

## 1. The handoff's facts: all confirmed

| Claim in the handoff | Check | Result |
|---|---|---|
| Every `exp_synergy_*` / `reg_synergy_*` value | EDHREC expensive + regular JSON | identical to two decimals, all nine values |
| Gaea's Cradle is Permanent Fast Mana, not allowed in B3 since Dec 14 2026 | WotC announcement | confirmed verbatim (B3: "No fast-mana Game Changers") |
| "Yes (2 GCs)" after the batch | new 59-card list | Aura Shards + Seedborn Muse = 2; Cradle was the third |
| Combo check "None found" | Spellbook top 1,500 on the full 100 | none in Current, Batch 1 or the target list |
| Archangel of Tunes = Archangel of Thune; Miku = Trostani | Scryfall flavor names | confirmed |
| Three unknown Secret Lair names | Scryfall | Cascade of Song = Halo Fountain; Miku, Voice Over All = Shalai, Voice of Plenty; Miku, the Complete Performer = Vorinclex, Voice of Hunger |
| "2 mana cheaper" (Ojer Taq for Omnipresence) | oracle | 6 vs 8, confirmed |

Prices differ from Scryfall's USD on the day (Ocelot Pride 43.71 vs 48.28,
Exalted Sunborn 22.07 vs 26.26, Angelic Accord 0.73 vs 2.05): a
different price source, not an error.

## 2. What the repo's own tools say about the same eight cards

| Card | Repo role | Regular: incl% / synergy / lift | $$$: incl% / synergy / lift |
|---|---|---|---|
| IN Ocelot Pride | threat | 25.4 / 0.18 / 3.2 | 58.7 / 0.51 / 3.4 |
| OUT Black Panther, Wakandan King | draw | not on page | not on page |
| IN Exalted Sunborn | threat | 21.0 / 0.15 / 3.6 | 38.6 / 0.33 / 4.1 |
| OUT Boon Reflection | other | 22.1 / 0.20 / 9.8 | 10.9 / 0.09 / 6.0 |
| IN Ojer Taq, Deepest Foundation | threat | 16.1 / 0.11 / 3.3 | 38.2 / 0.33 / 3.9 |
| OUT Omnipresence | other | not on page | not on page |
| IN Angelic Accord | other | 14.6 / 0.13 / 7.7 | 11.1 / 0.09 / 8.5 |
| OUT Lathiel, the Bounteous Dawn | threat | 47.5 / 0.40 / 6.6 | 27.8 / 0.21 / 5.6 |

Three things follow, and none of them flatter the repo:

1. **The repo would have recommended none of the four adds.** Its
   heuristic advisor gates adds on inclusion >= 30% of the regular page;
   the four adds sit at 25, 21, 16 and 15%. The handoff's rule ("use
   synergy and the $$$ page, never inclusion — inclusion is skewed by
   price") is borne out by the data: Ocelot Pride is in 25% of all
   Trostani decks and 59% of expensive ones, a $48 card.
2. **The repo cannot see role-for-role on these swaps.** Its taxonomy has
   no token-maker or token-doubler role; six of the eight cards land in
   `threat` or `other`. The handoff's role column ("token doubler for
   lifegain doubler") is information the tool does not have. The one
   role the classifier does catch — Black Panther as `draw` — matches the
   handoff's own "draw 7 to 6" gap note.
3. **The repo would have protected Lathiel.** At 47.5% inclusion and
   0.40 synergy it is the most "on-page" card of the eight, and the
   advisor's cut logic prefers cards absent from the page (Black Panther,
   Omnipresence — both of which the handoff also cut).

## 3. Second read of the judgment columns

| Swap | Handoff | Second read | Where they differ |
|---|---|---|---|
| Ocelot Pride for Black Panther | ADD, High | ADD, High | Agree. Panther's draw needs {3} and counters on a land; the handoff's "Weak late" is fair. Ocelot only makes a cat on turns you gained life, which Trostani supplies only when a creature enters or lifelink connects — "most turns" is right for this deck, not automatic. |
| Exalted Sunborn for Boon Reflection | ADD, High | ADD, Medium-high | "Boon does nothing to the board" overstates it: the deck runs Aetherflux Reservoir, Archangel of Thune, Resplendent Angel, Speaker of the Heavens and Crested Sunmare, and Boon is what makes the 4- and 5-life thresholds trivial — including Angelic Accord's, added in this same batch. Boon's lift (9.8) is the highest of all eight cards. Still a clear upgrade: a doubler with warp for 2 against a 5-mana enchantment that needs a payoff. |
| Ojer Taq for Omnipresence | ADD, High | ADD, High | Agree, the cleanest swap in the batch. Omnipresence is on neither EDHREC page. |
| Angelic Accord for Lathiel | ADD, Medium-high | ADD, Medium at most | The handoff's own primary signal points the other way: $$$ synergy 0.09 in vs 0.21 out, regular 0.13 vs 0.40, and lift is a wash (7.7 vs 6.6). The case for the swap is the theme argument alone ("tokens, not counters"), and it is a real one — populating a 4/4 Angel gains 4 and re-arms Accord each turn — but it is exactly the kind of call the rules say to show side by side with for/against. This is the swap to watch in probation and in the sim. |
| Plains for Gaea's Cradle | CUT (required), Certain | Required | Agree; this is a rules fact since 2026-12-14, not a judgment. |

Quadrant grades: no disagreement worth recording on Ocelot, Sunborn or
Ojer Taq. Angelic Accord "Weak" in Developing and "Good" in Ahead/Parity
is right; its Behind grade ("OK") is generous for a card that needs a
lifegain engine already on the table.

## 4. Scorecard

- Data columns (synergy, GC count, combo, bracket, ownership names): the
  handoff is correct everywhere it could be checked.
- Verdicts: 5 of 5 agree in direction. Confidence: 3 agree; 2 I would
  lower one notch (Sunborn/Boon, Accord/Lathiel).
- One internal inconsistency in the handoff: it rates Accord for Lathiel
  Medium-high while its own top-weighted signal ($$$ synergy) favours the
  card being cut.
- The repo's tools, unaided, would have found two of the four cuts
  (Black Panther, Omnipresence), none of the adds, and would have argued
  against the Lathiel cut.

## 5. What this changes in the build

- The ledger gets `lift` beside synergy (it separated Boon Reflection and
  Angelic Accord from the pack where synergy did not).
- The heuristic advisor's add gate should read synergy and the expensive
  page, not regular-page inclusion alone (the handoff's `edhrec_synergy`
  signal; follow-up).
- The role taxonomy needs token-maker and token-doubler buckets before
  `role_for_role` can be checked in code rather than by the advisor
  (follow-up).
- When a verdict contradicts the row's own top-weighted signal, the
  ledger should say so in a `signal_conflict` note rather than leave it
  to the reader.
