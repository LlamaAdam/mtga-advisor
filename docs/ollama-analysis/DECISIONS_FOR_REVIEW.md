# Product decisions — DECIDED 2026-08-17

Sixteen decisions collected from three review rounds plus negative mode,
reviewed with the owner on 2026-08-17. Every one is settled, and as of
2026-08-27 every non-parked item below is LANDED on commander-builder
master (PR #82, merged). Statuses refreshed accordingly: [queued] means
only the owner-side step remains (their machine); [parked] is unchanged
deliberate non-work.

Status key: **[done]** landed · **[queued]** agreed, not yet built ·
**[parked]** deliberately not doing now.

---

## A. Product thesis

### A1. The Forge sim is a deep-dive instrument, not the per-swap arbiter — [done]

The verdict gate detects a true +5pp improvement ~5% of the time at
shipped settings, and FP-002 measured curation as net-neutral over
37,120 games. Rather than pretend otherwise, the fast deterministic
tools — legality, Karsten manabase math, consistency, the advisor,
the dashboard — become the headline product; the sim stays available
for questions worth real game counts.

Follows: reposition README and STATUS framing; keep the honest
inconclusive/neutral machinery; stop implying per-swap proof.

### A2. Unattended runs require replication before advancing a deck — [done]

A second independent A/B must confirm direction before the improve
loop permanently advances the base. Doubles sim cost per accepted
swap and kills the noise-ratchet (~5% of single-A/B accepts are false
positives against a ~0 true effect rate). Interactive runs stay
single-shot so the user isn't left waiting.

### A3. `--run-sim` defaults to the verdict floor — [done]

Default rises from 5 games (which can only ever record "inconclusive")
to 40, printing the estimated time before it runs. `--smoke 5` keeps
the cheap sanity check.

### A4. Build the local-model router for small tasks — [done]

The Ollama path — where this whole investigation started — becomes
real for the tasks local models are actually good at: archetype and
role tagging, cheap classification. Purpose-written schema-first
prompts (never the 706-line browser prompt), a preflight that the
configured model is actually pulled, and the hardware tiers from
MODEL_GUIDE.md. Verdicts and proposals stay on Claude.

### A5. Knowledge log: era-stamp rows, park the ML harness — [done]

Every row gets a measurement-era/schema stamp so future analysis can
tell the three incompatible eras apart (pre-attribution-fix,
pre-decisive-convention, pre-significance-verdicts). The FP-013 eval
harness and the 0/1,000 gate line are parked until 100 gate-quality
rows exist.

### A6. Document the bot-meta caveat — [done]

README states plainly where it makes the ground-truth claim: a "kept"
verdict certifies "better against Forge's AI, which loops ~25% of
games", not "better at your table."

---

## B. UX — all four approved

- **B1. `commander` umbrella command** — [done] one multiplexer with
  subcommands, aliasing the 27 existing entry points so nothing breaks.
- **B2. Guided `commander-init`** — [done] sequences bootstrap →
  oracle bulk → harvest → pool curation with cost/time warnings.
- **B3. JS smoke tests (Playwright)** — [done] cover the
  verdict/save/SSE paths in the 4,308-line `app.js` that currently has
  zero automated tests.
- **B4. Weekly real-Forge canary** — [done] a scheduled one-pod real
  JVM run so Forge-side regressions surface on their own.

---

## C. Policy

- **C1. `[REF]` decks excluded from filler seats** — [done] they stay
  pool *candidates* (real playable builds worth ranking), but stop
  being seeded as fillers, matching the `[PREMADE]` popularity rule.
- **C2. Politics guard on by default** — [done] goad / monarch /
  vote / tempting-offer / Rhystic-style tax cards are tagged and
  shielded from margin-driven cuts (same mechanism as `Protect=`),
  with an annotation that the sim can't judge them. Per-deck opt-out.
- **C3. Archidekt promoted to a fallback lane** — [done] plus a
  documented risk tier per source, so a Moxfield ToS/CDN change
  doesn't strand imports, harvest, peers and meta-test refs at once.
- **C4. Rebuild tier is manual-only until validated** — [done] the
  30+30 escalation is a 6× cost multiplier gated on the never-validated
  health score; it now requires explicit opt-in.
- **C5. Corpus-norms A/B** — [parked] not funded now; corpus-scaled
  ROLE_TARGETS stays blocked behind it, as the repo's own discipline
  requires.
- **C6. Pre-registered change-budget check** — [parked] not funded now;
  superseded in practice by C4 making the tier opt-in.

---

## D. Small approvals

- **D1. Margin backfill: dry-run only** — [queued: owner runs it locally] I run
  `scripts/backfill_web_margins.py` in dry-run and show the
  before/after table; the owner runs `--apply` themselves after
  reviewing, since the knowledge log is the only copy of that history.
- **D2. Host-header validation** — [done] reject requests whose Host
  isn't `127.0.0.1`/`localhost` in the existing `before_request` hook,
  closing the DNS-rebinding path to deck reads and `PUT /api/config`.

---

## Implementation order

Cheap correctness and honesty first, then the structural UX work:

1. D2 host check, C1 `[REF]` fillers, A6 README caveat, C4 rebuild
   opt-in, A5 era stamp (all small, no new surface).
2. A3 sim default + A2 replication (same code path).
3. C2 politics guard, C3 Archidekt lane.
4. A4 local-model router.
5. B1 umbrella CLI + B2 `commander-init` (docs-heavy, touches every
   workflow).
6. B3 Playwright smokes + B4 Forge canary (new tooling in the repo).
7. D1 backfill dry-run report for the owner.

---

# Round-2 decisions (2026-08-20) — open

Six decisions surfaced by the round-2 negative-mode pass over branch
`claude/ollama-code-analysis-ak77i1` (see `NEGATIVE_MODE_ROUND2.md`).
The other nineteen findings from that round are engineering fixes and
need no call. Nothing below is settled; each is a product, policy or
owner-data judgment that the cross-examination explicitly declined to
make on the owner's behalf.

Status: all six **decided with the owner, 2026-08-20**. Each entry
below keeps its original framing; the decision and rationale are
appended per item.

### R2-D1. What is `--strategy bandit`'s relationship to the knowledge log? — [decided: log every accepted pull]

`--strategy bandit` writes zero knowledge_log rows while running full
45-game A/B sims and permanently advancing the deck on disk: no
iteration row, no snapshot, no lineage, no revert path, invisible to
FP-013 — and the CLI copy claims "every improve run grows this number"
(R2-P02, major). The README's "every cycle is one row in
knowledge_log.sqlite" is currently false for one of three shipped
strategies.

The decision is what "one iteration" means for a bandit pull:

- **Log it** — record a row per accepted pull, with manifest = the
  single swap and snapshot = the candidate deck text. Restores revert,
  lineage and FP-013 counting, but commits the schema to treating a
  single-swap pull as an iteration alongside full curate cycles.
- **Declare it off-log** — leave the path as-is and state loudly in
  `--strategy` help and the README that bandit runs are unlogged and
  unrevertable, correcting the "every run" copy.

Either way the false CLI comment gets fixed. Affects schema semantics
and the FP-013 denominator.

**DECIDED 2026-08-20 — log it.** One knowledge-log row per accepted
pull: manifest = the single swap, snapshot = the candidate deck text.
Restores revert, lineage and FP-013 counting; the schema now treats a
single-swap pull as an iteration alongside full curate cycles. The
false 'every improve run grows this number' CLI copy gets fixed as
part of the implementation. — [done]

### R2-D2. Does the unattended loop stay default-ON at its shipped power? — [decided: reposition + document]

The A2 replication gate works as designed on false positives, but the
corrected arithmetic (45 games, 20-decisive gate, exact two-sided
α = 0.05) says a genuine +5pp swap advances with probability 0.13% per
round — **~1.3% over a 10-round overnight run** — while each round
spends 45 pod games, doubled on any gate trigger. The likelihood ratio
of an advance rises only 3.0 → 9.2, so advances remain majority-noise
unless the curator's true-hit rate exceeds ~10%; FP-002 measured
curation net-neutral (R2-P21, major). The docstring sells 1-in-1,600
false advances without stating either consequence.

The decision is spend and positioning, not code:

- **Ship as-is**, accepting that the expected outcome of an overnight
  unattended run is "nothing happened".
- **Raise per-round games** to buy power, at proportional JVM cost.
- **Reposition the flag** — the same move A1 made for the sim overall,
  applied to A2: an instrument for questions worth real game counts,
  not a background improver.

Separately, and independently of the above: should the docs be required
to state true-positive throughput beside the 1-in-1,600 figure wherever
that number appears?

**DECIDED 2026-08-20 — reposition and document, no behavior change.**
The loop is reframed in docs and CLI copy as a false-positive-proof
screen where 'no advance' is the expected overnight outcome, and the
true-positive throughput (~1.3% per 10-round run at +5pp) is printed
beside the 1-in-1,600 false-positive figure so the trade is visible.
Raising per-round games was declined — honest power costs real hours,
and A1 already repositioned the sim as a deep-dive instrument. — [queued]

### R2-D3. Label policy for a confirmation that could not run — [decided: inconclusive]

When the replication sim fails to *run*, the writer rewrites a COMPLETED
run-1 row to `verdict='pending'` — but the vocabulary defines 'pending'
as "the sim didn't complete", and the row carries a done sim_report with
win rates. The row contradicts itself, and any consumer re-deriving
state from the verdict alone misreads it (R2-P05, minor).

Options:

- **`'pending'`** — current behavior; self-contradictory but signals
  "not confirmed" to the advance logic.
- **`'inconclusive'`** — consistent with the row's own sim_report, and
  already means "measured, not decided".
- **Leave run 1's verdict alone** and record the non-advance in notes
  only, keeping the verdict a statement about the sim that actually ran.

Whichever is chosen, the vocabulary doc should say so explicitly.

**DECIDED 2026-08-20 — 'inconclusive'.** A completed run 1 whose
confirmation could not RUN gets 'inconclusive': evidence exists but
the discipline's second half never executed, so no verdict. Consistent
with how sub-threshold runs already read; the notes keep the detail. — [queued]

### R2-D4. Replication reward policy on the bandit path — [decided: keep run-1-only]

On the bandit path, replication keeps run 1's reward in the arm mean and
discards run 2's — on both the confirming and the disagreeing branch.
The written rationale is that folding in a second sim would double-weight
the arms that reached the gate. Statistically this preserves rather than
corrects the winner's curse: run 1 triggered the gate by being extreme,
so run 2 is the unbiased draw (R2-P03, minor; non-default path).

Options:

- **Keep run-1-only** — the owner wrote the current rationale
  deliberately; overriding it is a judgment call, not a bug fix.
- **Fold run 2 in as a second observation** (`update_arm` twice), or
  replace the reward with the pooled estimate, and count the pull budget
  honestly.

**DECIDED 2026-08-20 — keep run-1-only.** The existing documented
rationale stands: folding the confirm sim into the arm's statistics
would double-weight arms that reached the gate. The asymmetry stays
acknowledged in the docs. No code change. — [done]

### R2-D5. Should the 2026-08-14 era boundary be a hard date cut? — [decided: dry-run first]

Era boundaries are handled asymmetrically: the 2026-05-21/22 session and
the 2026-07-19 window are NULLed because the fix landed mid-session, but
the era-3/4 boundary is a bare date cut, so rows written on 2026-08-14
*before* the significance commit are stamped era 4 and admitted to the
FP-013 training floor with margin-threshold labels (R2-P13, minor).

This one needs owner data, not a code opinion: **are there any rows in
the log written on 2026-08-14 before that commit?**

- If none, document that the window is empty and leave the constant.
- If some exist, NULL (or era-3) the date and start era 4 on 2026-08-15
  — which relabels live rows in the only copy of that history, so it
  follows the D1 precedent: dry-run report first, owner applies.

**DECIDED 2026-08-20 — dry-run it.** The owner doesn't know offhand
whether sims ran on the morning of 2026-08-14. The backfill script
gains a dry-run check that lists any Aug-14 rows with timestamps and
what would change; the owner reviews on their machine and applies (or
not) themselves. No data touched until then. — [queued]

### R2-D6. Should skip-retirement distinguish transient from structural failures? — [decided: split transient vs structural]

`run_bandit` retires an arm permanently after a single skip. The policy
is deliberate and documented — but its stated premise, that failures are
"typically structural", is false for two of the four skip classes:
`sim_failed` is a transient JVM crash and `zero_decisive_games` is
sampling luck. One transient event permanently removes an arm from a run
whose whole purpose is repeated measurement, on an event uncorrelated
with swap quality (R2-P08, minor, restated by cross-exam as a false
premise rather than broken code).

Options:

- **Keep the policy**, and correct the docstring's premise.
- **Split the classes** — retire on `apply_failed` / `swap_dropped`
  only, allow N retries for the `sim_*` classes. Changes run behavior
  and run length, so it is a policy change rather than a fix.

**DECIDED 2026-08-20 — split them.** Structural skips (swap illegal
in this deck) retire the arm immediately — it can never work; transient
skips (sim crash, zero decisive games) stop counting toward retirement.
A small behavior change in the sensible direction. — [queued]


---

## Round-3 decisions (2026-09-03)

Raised by the round-3 negative-mode review (`NEGATIVE_MODE_ROUND3.md`),
which covered master `0b944ef` plus the two open pull requests written
by a different assistant (#85 `feat/fp-019-primer-heuristics`, #84
`codex/windows-desktop-lock-diagnostics`). These three are product or
policy calls that the engineering fixes cannot make for you.

### R3-D1. Does the FP-018 auto-Protect reversal in PR #85 stand? — [decided 2026-12-20: opt-in `--trust-primer-links`; the report names the cards that would have been protected]

Master's `commander adopt` auto-protected every card the primer's
card-link embeds name (`future-plans.md` FP-018 table "Don't touch the
identity"; CHANGELOG 2026-08-27; `architecture.md` adopt row). PR #85
removes it: primer links become "references only", the only lock is a
hand-written `Protect=` line, and the pinning test is inverted so a
linked card *is* suggested as a cut. The commit's rationale — "treating a
link as consent to prevent a cut made ordinary primer references
sticky" — is legitimate engineering, which is exactly why it is a
product trade rather than a bug fix; `DECISIONS_FOR_REVIEW.md` had no
FP-018 item, the PR body's "approved primer hardening" has no referent,
and #85 carries zero GitHub reviews (PR-06, major).

Options:

- **Keep master's behavior** (auto-Protect stays; reject that part of
  #85) — adopt keeps an identity guarantee for imported decks without
  the pilot writing metadata; over-protects when authors link cards
  casually.
- **Accept the reversal** — adopt never locks anything the pilot did
  not lock; the "small modifications, not an overhaul" promise then
  rests on the polish cap alone.
- **Middle: opt-in `--trust-primer-links`** (cross-examiner's
  suggestion) — links protect only when the pilot asks, and the report
  says which cards would have been protected.

Note either way F-02 (DFC names: card-links carry `Front // Back`, the
`.dck` carries the front face, so every linked DFC is reported "NOT in
the list") must be fixed before links can be trusted for anything.

### R3-D2. Can the FP-019 primer knowledge base ship without reproducible provenance? — [decided 2026-12-20: require the harvest sources (or regenerate through the capture lane) before #85 merges]

`data/primer_kb.json` (1,700 lines of structured claims about 40 decks)
and the heuristics wired into consistency floors, quotas, card-score
penalties, nonbo lint and the advisor/judge prompts all cite
`primer_harvest/deckbuilding_heuristics.md` §1–§16 and two harvest
JSONs that exist in no tree, branch or commit. 35 of the 40 decks have
no list or prose anywhere in the repo; the five that overlap the CI
captures deleted on 2026-08-27 were recovered from git history and
match the KB's presence flags 54/55. The code is not wrong *because* the
files are absent — the question is whether a data asset whose
derivation cannot be re-run, and prompt text "distilled from 40
community primers", is acceptable in the package (PR-05 B3; the
cross-examiner separated this from the two code defects in the same
finding, which are routed to #85 regardless).

Options:

- **Require the harvest + heuristics document to be committed** before
  #85 merges (or regenerate the KB through the capture lane so every
  record carries `_provenance`).
- **Ship as an author-machine artifact**, labeled unreproducible in
  the KB `meta` and with the § citations removed from code.
- **Do not ship the KB**; keep #85's import/legality/test fixes only.

### R3-D3. Which "Change commander" contract survives, #84's or #85's? — [decided 2026-12-20: keep #85's contract; #84 drops its commander editor commit]

Both PRs add `/api/deck_commander` with different request/response
contracts, different validation and duplicated top-level `let`s in
`app.js` (a SyntaxError for the whole bundle if both land); a
merge-tree of the two conflicts in 7 files / 18 hunks. Each is
`mergeable_state: clean` on its own, so GitHub gives no warning
(PR-08, major). The cross-examiner's recommendation: keep #85's
superset contract and drop commit `d8207d0` from #84 — but #85's
version has its own confirmed defects (PR-12: accepts `"2 Krenko"` as a
name, demotes a `Protect=`-locked card without touching the lock;
PR-13: rewrites every card line on a change). Whichever you pick, the
other PR needs a rebase before it can merge second.

## FP-020 decisions (2026-09-26) — win routes

Context: `WINCON_RESEARCH.md` + `WIN_ROUTES_SCOPE.md`. All five are
design calls the research cannot settle; each has a recommended
default so a "go with your defaults" answer is enough.

### FP20-D1. Does a resource loop without a recognised outlet count as a route? — [decided 2026-12-20: (a) report `thin`]

Lumra (31 landfall/land-token loops, no haste or overrun the prototype
recognises) and Henzie (a Protean Hulk pile) are the live cases.
Options: (a) `thin` — engine present, kill not recognised, the tile
says so; (b) `none` — only kills count. **Recommended: (a)**, because
(b) would tell a pilot with a working Hulk line that they cannot win,
and the honest state is "the tool cannot see the last step".

### FP20-D2. What is the redundancy bar for `present`? — [decided 2026-12-20: (b) per-route bars]

The research found every tuned deck carries a backup. Options: (a) one
global rule, `strength ≥ 2`; (b) per-route bars taken from the
prototype table (voltron ≥ 8 gear, poison ≥ 5, drain ≥ 3, combo ≥ 1
kill + 1 other route or second kill). **Recommended: (b)** — the routes
are not commensurable, and (a) would call a single Craterhoof + 30
tokens `thin`.

### FP20-D3. May `improve` add a route on its own? — [decided 2026-12-20: (b) flag only until G2 passes]

Phase 3 proposes a route-add when the verdict is `none`. Options:
(a) propose and let the sim judge, like any swap; (b) flag only —
print "no closer detected; candidates: …" and never auto-add.
**Recommended: (b) until G2 passes on your own decks**, then (a).
Adding a wincon is the largest identity change a deck can take.

### FP20-D4. Ship a trimmed combos file? — [decided 2026-12-20: (a) commit the trimmed combos file]

`data/` is gitignored; the sandbox, CI and a fresh install see only the
20-entry fallback, so Phase 1 tests and any fresh user get no combo
routes. Options: (a) commit `data/combos_top1500.json` (363 KB,
Spellbook popularity order, `_provenance` stamped, refreshed through
the capture lane); (b) keep owner-machine-only via `--refresh`.
**Recommended: (a)** — the capture already exists and the lane can
refresh it; Spellbook's terms permit redistribution of the data with
attribution (verify on your side before merging).

### FP20-D5. Is a stax lock a route? — [decided 2026-12-20: (b) not a route]

Heliod's primer: "You believe silence is a valid win condition." The
deck still runs Ballista/Triskelion. Options: (a) a tenth route,
`lock`, from the 103 Spellbook "Lock" features + stax density; (b) not
a route — a lock needs one of the nine to end the game, so it changes
nothing in the verdict. **Recommended: (b)**; a lock deck with no
closer is exactly the deck the owner's premise wants flagged.

## FP-021 decisions (2026-10-02) — build assist (deck-conditional recommendations)

Context: `BUILD_ASSIST_SCOPE.md`. Each has a recommended default.

### FP21-D1. EDHREC's `POST /api/recs`, or the public per-card JSON pages? — [decided 2026-12-20: the per-card pages]

The Recs page posts `{cards, commanders, name, options}` to an
undocumented endpoint; the per-card pages (`json.edhrec.com/pages/
cards/<slug>.json`) carry the same pairwise counts in a captured,
documented shape. **Recommended: the pages.**

### FP21-D2. CLI first (`commander recs`) or the Build panel first? — [decided 2026-12-20: CLI first]

**Recommended: CLI first** — offline-testable on captured pages; the
panel needs `deck_builder` to accept an include list.

### FP21-D3. Cap on card-page fetches per build session? — [decided 2026-12-20: cap at 40 picks, count shown]

One fetch per picked card, 0.5 s apart, 24 h cache. **Recommended: cap
at 40 picks per session, count shown.**

### FP21-D4. Does `fit` feed the heuristic advisor? — [decided 2026-12-20: not until G1 passes]

**Recommended: not until G1 passes** (the top-10 by fit must differ
from the top-10 by commander inclusion in at least half the corpus).
