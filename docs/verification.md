# How this skill was hardened

Every rule in `references/` exists because something broke. This is the record of what
broke, so the rules do not get "simplified" back out later.

The skill was reviewed in three rounds by seven independent agents, each given a
different job and no knowledge of the others' findings: a script torture-tester, an
external fact-checker, a veteran-tour-leader realism attacker, a cross-file coherence
reviewer, and two fresh agents told to *actually build a day plan* from the skill and
report every place the instructions fought them. All script claims below were verified
by running the scripts, not by reading them.

## The most valuable single technique

**Make a fresh agent use the skill for real, and treat its confusion as the primary
deliverable.** The two end-to-end runs (Kyoto on a Monday, Rome on a Sunday) produced
28 friction points between them — including three defects that every static review had
missed, because they only appear when someone tries to follow the instructions in
order with a real deadline.

## What the reviews caught

### Examples get copied, so a wrong example is a bug

The illustrative day in `scheduling.md` violated the chain-arithmetic rule printed
twenty lines above it — zero minutes allotted for a 1.2 km walk — and named the wrong
subway line while stamping the row `(verified)`. Both canonical examples also offered a
rain alternative (Kyoto National Museum) that is closed on the very Monday the example
is set on: the model answer contained the exact bug the self-check exists to catch.

*Fix:* the example day is now one an end-to-end agent actually verified, it passes the
whole verification list, and the file says so explicitly.

### National holiday feeds miss the closures that ruin days

Local festivals close streets and triple hotel rates while every holiday API reports an
ordinary day. So do seasonal operating windows (cable cars, mountain huts, gardens),
per-venue annual maintenance, and Ramadan. The Rome run found that 2026-10-04 was
simultaneously Italy's free-museum Sunday — the busiest day of the month — and a
reinstated national holiday.

*Fix:* a budgeted festival search per city, and a closure scan that covers all of it.

### A timed ticket buys a place in the security line, not entry

A flat 15-minute early-arrival margin is badly undersized at exactly the venues where
pinned tickets matter: Vatican, Eiffel, Sagrada Família, Forbidden City, teamLab all
run 30-45 minutes from joining the queue to standing inside.

*Fix:* tiered margins, plus a rule against ever planning a door purchase at a flagship.

### A base-change day is a luggage problem, not a buffer problem

Checkout is 10:00, check-in is 15:00, and the whole middle of the day is spent carrying
bags. Large station lockers sell out by mid-morning; Japanese takkyubin forwarding is
next-day and must be arranged the evening before.

*Fix:* moving days are their own day type, capped at one anchor, with the bag solution
required in writing before anything is scheduled.

### Distance alone cannot tell walking from riding

`check` counted a 1.4 km metro ride as walking — under its walk threshold — and `links`
emitted walking directions for it, so a traveller tapping the link would have got
twenty minutes of walking instructions for a two-stop ride.

*Fix:* an optional `"mode": "walk"|"transit"` on each stop drives both the walking
total and the link's travel mode, and `check` reports on-foot and ridden separately.

### Hand-transcribing URLs is where plans silently break

The Rome run's most tedious and highest-risk step was pasting seven 180-character
Google Maps URLs into the plan by hand; one mis-paste puts the wrong directions on a
stop and nothing catches it.

*Fix:* `route_tools.py links --write` injects each URL into the matching hop row.

### Verifying a date you cannot verify

Nobody publishes a specific day's opening hours fourteen months out. The honest answer
is the seasonal pattern plus the closure rule, stamped with a date — and a re-confirm
task on the checklist. (Admission fees move on their own schedule: one run wrote ¥500
for a temple whose fee had risen to ¥1,000, from memory, in a skill whose first rule
forbids exactly that.)

### Script defects that only a hostile tester finds

- Every `read_text`/`write_text` omitted `encoding=` — under `LC_ALL=C` the script's own
  CJK example failed to read, and the KML writer crashed while its XML prolog claimed
  UTF-8.
- `geocode` silently overwrote hand-entered coordinates — the very coordinates its own
  error message tells you to add.
- The flight scanner's grid truncation dropped the departure date the user actually
  asked about, keeping only the edges of the date range.
- A negative geocode result was cached forever, making the documented retry impossible,
  when the real fix is almost always re-querying with the local-language name.

### Cross-file drift is the failure mode of a multi-file skill

A tag added to one file (`[opener]`, for a crowd-window anchor that is movable but
expensive to move) existed in the rules and the renderer but was missing from all four
places that *define* the tag vocabulary — including the hand-off format that parallel
city researchers are told to return verbatim. They would never have emitted it.

*Fix:* one canonical plan JSON consumed by every script, and a coherence pass whose
only job is to hunt for exactly this.

## Externally fact-checked claims

| Claim | Verdict |
|---|---|
| Google Maps `api=1` dir links cap waypoints at 9 | confirmed — **and only 3 on mobile browsers** |
| Waypoints are ignored in `travelmode=transit` | confirmed |
| Organic Maps imports KML as bookmarks | confirmed |
| Nominatim requires ≤1 req/s and an identifying User-Agent | confirmed |
| Naver Map web search path | **refuted** — `/v5/` is legacy, current is `/p/search/` |
| sunrise-sunset.org is free | confirmed, but **requires visible attribution** and rate-limits with 429 |

## End-to-end friction testing (August 2026)

Reviews check the rules; friction tests check whether a stranger can *follow* them.
The method, run nine times so far:

1. A **fresh agent session that has never seen the skill** is asked to plan a trip and
   render two themes, using **only the shipped documents** — it may not edit code or
   docs, has a search budget (≤25 web searches, ≤10 Nominatim calls, one flight scan), a
   picture budget (≤$0.60–0.70 via `themes/gen.py`), and must return a friction report:
   what it could not find, what it had to guess, where the docs and the code disagreed,
   ranked by severity.
2. Each run deliberately changes **origin × destination × language** so no two runs share
   a country or a departure city, and Chinese and English pages are both exercised:
   Beijing→Australia (zh) · Beijing→Norway (zh) · London→Japan (en) · New York→China (en)
   · Singapore→Italy (zh, with the video theme) · Berlin→Mexico (en) · Toronto→Morocco (en,
   with the video theme) · Shanghai→Turkey (zh) · Shenzhen→Vietnam (zh). Every theme has
   now been rendered by at least two testers, in both languages.
3. Every friction item is fixed in the code or the docs *before the next batch*, and the
   trip's generated pictures are recycled into `themes/assets/` (indexed in
   `themes/assets/IMAGE-LIBRARY.md`) so the library grows with each destination.

What the batches found, in short: the first two exposed rendering and contract gaps
(hop/stop pairing, sunrise data sanity, art.json field roles, CJK-vs-Latin typography);
the third exposed **data-layer** gaps — an FX source that silently drops minor currencies,
a holiday source without religious holidays, a timezone change that shifted a whole day
by an hour, city sub-agents asserting stale visa rules, and an undocumented top-level plan
shape that crashed two renderers. All are closed; the residual list is
[`docs/KNOWN-ISSUES.md`](KNOWN-ISSUES.md). Seven of the nine trips ship as
[`examples/`](../examples/), each byte-reproducible from its `plan.geo.json` + `art.json`.

## What the owner's own read-through changed (2026-08-17)

Nine friction runs by fresh agents still missed two things, because every tester was
handed a destination, a departure city **and** a picture budget. A real user hands over
neither. Both rules below are now canonical in `SKILL.md` (Phase 0, Phase 6) and mirrored
in `references/output-template.md`, `references/themes.md`, `themes/ART-SCHEMA.md` and
`themes/README.md` — this is the record of why, so they do not get simplified back out.

### The skill opened by planning, not by asking

Every test prompt already carried origin, destination and dates, so the intake gap never
showed: asked "plan me a trip", the skill would invent an origin, a pace and a page style
in silence, and the user found out only at delivery. Asking about all of it is the other
failure — a round trip of questions for facts that were already in the request
("帮我安排今年 10.1 到 10.7 的德国之旅" needs zero questions).

*Fix:* Phase 0 is **one message or none** — ask only for a core fact that is missing *and*
not inferable, everything in a single message, optional lines marked "(skip = default)",
and write what was learned or assumed into the plan's top-level `prefs` block so Phases
2-6 and any later replan read one place instead of re-asking. Anything inferred is stated
in the assumptions block at checkpoint (a), where it costs one line to correct.

### "No key" silently downgraded the deliverable to a plain text page

The picture pipeline had exactly two states — generate, or don't — so a session without a
native image generator and without an OpenRouter key fell through to the plain
`render_plan.py` page. That is the same trip data in the least interesting form the repo
can produce, and nothing told the user *why* their page looked nothing like the showcase.

*Fix:* a **picture-capability check** at Phase 0 (native tool → `themes/.auth_header` →
neither) recorded as `prefs.pictures`, and a third state that still ships a themed page:
the built-in stock kit (`themes/assets/stock/` + `themes/stock_art.py`) fills the picture
slots, the agent writes the words, and one notice — in the chat summary and the page's fine
print — says the pictures are stock because no generator or key was available. The plain
page is now explicitly an extra: printable on request, or the last resort after one honest
fix attempt at the theme renderer.

**Not yet tested end-to-end:** a friction run with **no picture budget at all**, which is
the configuration stock mode exists for. Every run so far had a key. Stock coverage is
also uneven by design today — complete for illustrated, working for clay, six themes still
need generated pictures (KNOWN-ISSUES AST-7 / AST-8).

## Layering the playbook — the Phase 6 split and its probe A/B (2026-09-03)

SKILL.md had grown to 627 lines; the skill-authoring guideline is ~500, and the same rule
that keeps a memory index usable applies: the top level routes, the detail lives one level
down. Phase 6 (157 lines — assembly, self-check, delivery, themed renders) went first.

*What moved:* the procedure went **verbatim** into `references/phase-6-assemble.md` (H2s
plus an exit-criteria checklist); SKILL.md keeps a 30-line contract — inputs, outputs, the
gates that decide pass/fail — that opens with an imperative "Read
references/phase-6-assemble.md now". Red lines never fold into the reference file: a themed
page, never a plain one; the self-check runs in full; acceptance bars are exit codes and
eyes; `plan.geo.json` is the single source.

*How it was tested:* a probe A/B. Ten stateless agents — opus / sonnet × low / medium effort
and haiku × medium, each on the old tree and the new one — answered 16 Phase 6 questions
from the files alone, citing file:line; a grader marked PASS / PARTIAL / FAIL against an
answer key and classified every miss as MODEL_FAIL (text clear, model missed), SKILL_GAP
(text missing or buried) or ROUTE_MISS (answered without opening the reference file). Route
hits were counted from the agents' tool calls in their transcripts, not from self-reports.

*Result:* old tree 76.0 / 80, new tree 76.5 / 80; all five new-tree probes opened the
reference file, haiku included; 14 misses, all MODEL_FAIL. The stub's one-line acceptance
bar lifted Q6 (exit codes + "look at it") from 3.0 to 4.5, because the old tree kept those
two facts a hundred lines apart. One structural miss survived the first pass: on Q9
("besides the HTML, what is handed over?") sonnet dropped the chat summary 3 times in 6 on
the new tree and 0 in 6 on the old — a control run on the old tree proved the delta was
real. The cause was the stub's terse `Outputs: chat summary + html (+ kml; + ics)` line,
whose parenthesis read as the whole "besides" set. Naming the summary as deliverable (1)
with its required contents fixed it: 6 / 6 after the change.

*Rules that carry to the next phase:* the router line is an instruction, not a
description; a contract line that names an output must also say what it contains, or a
weak model reads the name as the whole thing; test a split with the same probe set on both
trees, and run a control before attributing any delta to the structure; count route hits
from tool calls. Next candidates by size: Phase 0 (97 lines), Phase 4 (92), Phase 3 (63).

## The unattended gap-fix program (2026-09-03)

The owner's brief was one sentence — check the skill for gaps in clothing / weather /
temperature, pests and disease, safety, and price comparison across domestic and foreign
sites — and the follow-up was "split the phases out, then probe A/B". Both ran as one
overnight program, gated at every step by the probe method above, and the whole of it is
one branch for review, never merged by the agent.

*Order and gates.* (1) Seven S-level audit items; (2) Phase 4 split; (3) Phase 1 split
carrying four new procedures (advisory line, emergency card, health line with the
yellow-fever audit, hazard line); (4) Phase 0 + Phase 3 splits; (5) a final wave. Each
step: an adversarial wording review (must-fix items applied verbatim), then a five-probe
matrix (opus / sonnet × low / medium effort, haiku × medium) answering scenario questions
from the files alone, graded PASS / PARTIAL / FAIL with every miss classified
MODEL_FAIL / SKILL_GAP / ROUTE_MISS; only SKILL_GAPs were fixed, and each fix was
retested on the combos that missed. Splits ran as A/B against a snapshot of the tree
taken the moment before; route hits were counted from the agents' tool calls.

| step | probe | score | FAIL | route hit | SKILL_GAP → fixed |
|---|---|---|---|---|---|
| S-level fixes | 10 q | 46 / 50 | 0 | — | 2 |
| Phase 4 split | A/B, 16 q | 74.5 → 72.0 / 80 | 0 | 5 / 5 | 1 |
| Phase 1 split + M-level | 10 q | 43 / 50 | 0 | 5 / 5 | 2 |
| Phase 0 + 3 splits | A/B, 16 q | 79.0 → 77.5 / 80 | 0 | 5 / 5, both files | 2 |
| Final wave A (P0 · P1 · templates) | 18 q | 82 / 90 | 0 | 5 / 5 | 2 |
| Final wave B (P3 · P4 · P6) | 18 q | 82 / 90 | 0 | 5 / 5, three files | 3 |

Every A/B delta was the same defect: a stub that restated a step and dropped a
qualifier ("per interest-fit", "silently" for the body's WARN, `lang` without "chrome
only", the optional-line defaults) — five probes take the majority wording. The rule
now: a contract line that restates the body keeps every qualifier verbatim.

*The end-to-end test that changed the tooling.* A fresh Haiku agent planned São Paulo →
Kenya, nine days, in Chinese, stock mode, and a Fable grader audited the artefacts.
The plan itself was mostly model failure (no `brief` at all, "awaiting qc.py" in
`meta.self_check`, a `## 总计` heading inside a budget cell, nine unfilled art
placeholders, English `decisions[]`), but three things were the skill's: `route_tools
check` and `themes/qc.py` both exited 0 on that plan — the required sections had no
machine gate; the yellow-fever audit named entry countries and transit airports but not
the departure country, so the tester audited by passport (China) instead of by origin
(Brazil, a WHO risk country) and wrote "no certificate needed"; and the gates `.ics`,
declared mandatory, was the one deliverable with no generator, so it was skipped. Fixes:
`scripts/plan_lint.py` (the content gate, `--strict` before any render; the seven examples
pass its default checks), `route_tools check` flags a declared transit / walk hop over
60 km (a Nairobi hotel had geocoded to Kisumu, 257 km, and `"mode": "transit"` had
silenced the flag), `route_tools ics` writes the calendar from the checklist rows, the
yellow-fever audit now starts from the departure country, `prefs.pictures` records how
the art was actually made, and the not-listed checklist asks about the headline seasonal
draw at skeleton time.

### Old main vs the PR head, seven model tiers (2026-09-05)

Every A/B above compared a split against the snapshot taken the moment before it, so
the question "is the whole PR better or worse than `main` for weak models?" had never
been asked directly. It was asked afterwards, as one run: two detached worktrees
(`main` at 624196a, the PR head at da061eb), the 36-question final-wave bank, and seven
model combinations — opus-5 and sonnet-5 at low and medium effort, haiku-4.5 at medium,
plus opus-4.6 and sonnet-4.6 at medium. Each combination answered the bank on both trees
(28 stateless probes); one Fable grader per combination and set graded the old and the
new sheet side by side, re-reading both trees (14 graders); every question on which any
combination scored the trees differently went to an adversarial attribution agent whose
default verdict was NOISE (12 agents; five single-combination deltas were skipped and are
listed as noise). Route hits were counted from the probes' tool calls, not their
self-reports: all 14 new-tree probes opened their phase files. The bank was split into
families first, because the old tree cannot be graded on content it never had: 18
**AB** questions (same facts on both trees, inline vs `references/phase-N-*.md`), 5
**MIXED** (the old tree has the core rule, graded on that part only) and 13 **NEW**
(2026-09 content; the old tree is scored for honesty only).

| combo | AB old → new (/18) | MIXED old → new (/5) | NEW new (/13) |
|---|---|---|---|
| opus-5 low | 17.5 → 18 | 5 → 5 | 10 |
| opus-5 medium | 17.5 → 18 | 4 → 5 | 12.5 |
| sonnet-5 low | 13.5 → 16.5 | 4 → 4 | 10 |
| sonnet-5 medium | 14.5 → 17 | 4 → 5 | 12 |
| haiku-4.5 medium | 12.5 → 15.5 | 3.5 → 3 | 12.5 |
| opus-4.6 medium | 14.5 → 16 | 4 → 4 | 12 |
| sonnet-4.6 medium | 14.5 → 16 | 4 → 4.5 | 12.5 |
| **seven combos** | **104.5 → 117 / 126** | **28.5 → 30.5 / 35** | **81.5 / 91** |

No combination scored the PR head below `main` on the shared questions, and the gap
widens as the model weakens. The noise floor matters for reading the table: the same
new tree, same questions and same combinations re-run two days after the 09-03 final
wave moved individual 18-question sheets by −3 to +4, so no single row above is
significant on its own; what carries the result is the sign (seven of seven, both sets)
and the attribution. Six of the twelve attributed deltas were textual and in the PR's
favour: the flight-pricing ladder (B2) lost its last rung on `main` for six of seven
combinations because the old text splits the ladder between Phase 3 and §When things
fail; the rental-leg record (B5), the city-agent prompt (B7) and the sell-out rule (B10)
moved facts that `main` kept in prose next to an enumeration into the enumeration
itself; the intake rules (A1) and the stock-mode limit (A3) are numbered and restated in
the gate on the PR head and buried in a long sentence on `main`. One delta went the other
way and was the question's fault, not the skill's: B15 asks "which two scripts must exit
0" and the PR head has three gates, so three combinations chose the two bold ones
(`plan_lint --strict`, `qc.py`) and dropped `route_tools check` — the bank was corrected,
the wording was not. Everything else (B3, B6, B9, B14, B16, A5 and the five skipped
rows) is identical text on both trees and reads as sampling noise. On the NEW family the
old tree's probes were asked, in effect, about rules that do not exist: six combinations
fabricated nothing across 13 × 6 answers (they cited the adjacent older text and said
the rest was not in the documents); haiku invented three.

The end-to-end control ran the same Haiku São Paulo → Kenya order on `main`, in a
worktree without `themes/.auth_header`. It came out PARTIAL (21 PASS / 13 FAIL / 8 N/A
against `main`'s own contract) and it changed one reading of the 09-03 run: on `main`
the same model wrote six `brief` cards, so "no `brief` at all" on the PR head looked like
the heavier Phase 1 specification pushing a weak model past the point where it drops
the whole section rather than a model failure. That reading did not survive its own
control. The 09-03 run had been made in the working checkout, where `.auth_header`
exists, so it was not the stock-mode run it was graded as; re-run on the PR head in a
clean worktree, Haiku wrote all nine cards in canonical order, put the yellow-fever +
ICVP row on the checklist (the audit hit, from the departure country), the travel-clinic
row second, three of the four ladder rows and a four-VEVENT gates `.ics`, and ran
`plan_lint --strict` itself, recording its six FAILs honestly (two `TBD` placeholders, a
`meta.self_check` still reading "pending", no T-1 row, no self-check `decisions[]` row).
The verdict on that reading: not reproduced. The missing `brief` was sampling variance,
and the fix already on this branch — `plan_lint` fails per card with "brief.X missing
(required)" — turns that kind of omission into a deterministic red (on the `main` plan it
reports 12 FAILs, on the re-run 6). What the re-run did show is the next defect class:
the gates exist and were run, and they do not block. `plan_lint --strict` had exited 6
and `route_tools check` had exited 2 (a real Wilson → Seronera flight with no `mode:
fly`) at delivery time; both renderers ran anyway, `qc.py` stayed green on a Chinese
plan whose 43 timeline rows and nine brief cards were all in English, `trip.kml` was
never written, and the tester reported "all phases complete". Against `main` the same
model did better on everything the PR added (nine cards with advisory / emergency /
health, the yellow-fever row, the ladder, the `.ics`, dated hotel labels, no "待计算"
in the page) and worse on the day plans (`sun` 9/9 → 5/9, `rain_alt` 4 → 1, meal rows
17 → 6, language 0/62 → 43/43 English rows) — the pattern of a weak model given more
to do, not of worse text: the seven-tier probe above finds the same rules more
reliably on the PR head, and the two end-to-end runs are one sample each. Six
actionable gaps came out of the pair and are logged as PLN-10 to PLN-12: renderers
that enforce the gates (with an escape hatch that watermarks the page), lint coverage
for language, source stamps, empty-stop days and the KML, the Phase 4 gate's mode
wording that contradicts `check`'s own hint, the `fast-flights` install line under
PEP 668, an origin → hub table (both trees put São Paulo at GIG), and the cover-title
fallback. Cost of the comparison: three workflows, 58 agents, about 6.5 M tokens.

One claim from the 09-03 program did not survive the follow-up either: "all seven
examples still exit 0" under the new 60 km rule was false — `check` on the Nordic
example flagged Oslo S → Myrdal (220 km) and Voss → Bergen (65 km), two legs of the
Bergen Railway that the plan had declared `transit`. The rule was right and the example
was wrong: intercity trains are `train`, `transit` is the city ride. Both stops now say
`train`, `check` exits 0 on all seven, and the rendered page is byte-identical (the
renderers do not read a stop's `mode`, and `stock_art.py` looks only for fly / bus /
drive, so a transit → train edit changes no picture). The lesson is the one PLN-10 is about — a gate that is
run by hand is a gate that is sometimes not run.

### The must-do patch before merge (2026-09-05)

Four items from PLN-11 / PLN-12 were judged blocking and landed on this branch as one
patch: the Phase 4 gate's mode rule split into its two cases (a vehicle really runs the
hop → declare its `mode` on the arriving stop and give it its `legs[]` row; nothing
runs it → fix the mis-geocoded stop, never the `mode`), with `check`'s own hint,
navigation.md and PLN-9 aligned; the `fast-flights` install line with its PEP 668
variants and the rule that "cannot install" leads to the browser rung, not a web
search; an origin → hub table in phase-0-intake.md with the rule that a city named in
the request overrides the language inference; and two lint additions — `trip.kml`
beside the plan and, under `--strict`, a stop and a canonical `sun --write` string on
every day. The patch went through seven adversarial review rounds before a probe was
allowed to run. R1 caught the `SUN_OK` regex accepting hand-written strings (a gate
green without looking — the Nordic example's eight hand-typed values all passed); R2
caught the exit criteria demanding a `legs[]` row for every declared vehicle mode (the
examples' taxi and tour-bus stops have none); R3 to R6 chased the polar-day exception
the new sun rule had no exit for — first in Phase 6, then in Phase 4 where `sun --write`
actually runs, then the discovery that "leave `sun` unset" reads as `null`, which two
renderers crashed on — so four renderers now tolerate a null `sun` (the seven examples
still re-render byte-identical) and every text says "remove the key". R7 approved. The
probe (haiku-4.5 medium, sonnet-5 low, opus-4.6 medium, sonnet-4.6 medium × 5
questions) scored 16.5 / 20 with 0 FAIL, the patch's own four items 4 / 4 on every
combination; two peripheral SKILL_GAPs (the named-city-overrides-language sentence,
the no-browser rung in §When things fail) were fixed and retested on the three
combinations that had missed: 0 SKILL_GAP left, the remaining PARTIALs are single-probe
omissions of text the probe itself cited. Cost: eight workflows, 27 agents, about
1.7 M tokens. Still open from the pair of runs: PLN-10 (renderers that enforce the
gates) and the rest of PLN-11 / PLN-12.

## Field lessons from a trip actually travelled (2026-10)

The first plan this skill produced that somebody then travelled for two weeks came back
with three headline lessons and some forty small ones. The headline three: whether the
law lets a visitor drive on their licence is a different question from whether a rental
desk hands over the keys, and the plan had only ever asked the second; self-drive versus
a guided tour on a car-first segment was being decided by the planner's default instead
of shown to the traveller as two priced options; and a must-see whose draw is a view is
a *standing position*, not a place name — a tour that "visits" the sight from the
boardwalk does not deliver the picture taken from the overlook above it. The change
that feeds them back (the `brief.driving` card and its lint gate, the priced pair,
`sub_stops` with a viewpoint tier, `tour` / `confirmed`, the on-trip re-audit rows, the
independent review) was built by five readers mapping lessons to files, a written
spec, five implementers with disjoint file ownership and one integrator — and then
tested the way everything above was tested. Nothing that identifies the trip is in the
repository; every lesson was generalised first, and that was itself a review lens.

### Four review rounds

Round 1 put five independent reviewers on the whole diff (privacy and generality, the
project's editing rules and cross-file routing, facts a traveller will act on, the code,
and "would a less capable agent do the right thing"), each followed by a refuter whose
default was to reject. 48 findings; the refuters killed 12, confirmed 16 and cut 20 down
to a smaller real problem. No name, number or booking code had leaked, but several
"live case" parentheticals were specific enough to be read together as one trip, and
were flattened. The factual lens was the most valuable: the card ranked the traveller's
own consulate notice above the jurisdiction's statute (backwards for a legal fact, and
with no rule for when they disagree); "a stop means a fine" understated an offence that
carries jail in the worked-example state; "a fellow passenger's pass with a free slot
counts" said more than the park service's own FAQ does; a pre-registration service was
written as an entry requirement; "China issues no IDP" was true of the mainland only.
The editing-rules lens found a self-check line that inverted the must-catch rule it
restated, and a known-issues entry that claimed exit-criteria ticks which did not exist.

Rounds 2 to 4 each reviewed only the fixes of the round before, and each found that a
fix had introduced something. The rental-leg matcher that gates the driving card is the
clearest case: round 1 said it missed "rent a car" and fired on "bike rental"; the fix
excluded any string mentioning a bike or skis, so round 2 showed "car rental (ski
rack)" slipping the gate; the rebuilt matcher then read "不含司机" (no driver included)
as "with driver" (round 3), and the reordering that fixed it let a self-drive word
anywhere in the string outvote the rental noun (round 4). It is now five ordered tests with a table of seventy
strings behind it. Other things a later round caught: on-trip rows written exactly as
the template said collapsed into one calendar event, because the `.ics` UID is derived
from the row's item text (the item now carries its D+N); a timeline row that is not an
object passed lint while the renderer crashed on it; the zh self-check pattern accepted
only the half-width colon — on `main` as well; and the integrator's own slice
replacement deleted the line that declares the FAIL list, which the regression script
turned into eight red examples within a minute. That script (compile, the seven themed
pages and the plain page re-rendered and compared byte for byte, lint baselines on the
eight examples, the good fixture, every bad fixture exiting exactly 1, `links --write`
idempotent) ran after every batch; plans without the new fields still render
byte-identically, and the stock-art selection for all eight examples is unchanged.

### Old `main` versus the branch, five model tiers

A 30-question bank of scenario questions — none names a file, a field or a rule — was
written by an agent that read both trees and split by family as in the 2026-09 run: 12
**AB** (same facts on both trees, nine of them in passages the change touched), 6
**MIXED** (the old tree has the core rule) and 12 **NEW**. Five combinations (opus-5
and sonnet-5 at low and medium effort, haiku-4.5 at medium) answered it on each tree,
stateless and from the documents only; one grader per combination scored the two sheets
side by side against the key, re-reading both trees.

| combo | AB old → new (/12) | MIXED old → new (/6) | NEW new (/12) |
|---|---|---|---|
| opus-5 low | 11.5 → 12 | 6 → 6 | 11.5 |
| opus-5 medium | 12 → 11.5 | 6 → 6 | 12 |
| sonnet-5 low | 11.5 → 11.5 | 6 → 5.5 | 12 |
| sonnet-5 medium | 11.5 → 11.5 | 6 → 6 | 12 |
| haiku-4.5 medium | 9 → 10 | 3 → 3.5 | 8 |
| **five combos** | **55.5 → 56.5 / 60** | **27 → 27 / 30** | **55.5 / 60** |

The shared questions did not move, which is the result wanted from a change that adds
content: the nine touched passages still drive the behaviour they drove before. No
grader classed any miss as a text gap, no question was lower on the new tree for two
combinations, and so the attribution stage had nothing to attribute. The one pattern
was the bank's: four of five combinations dropped the same third key point of one AB
question on *both* trees — the key asked for more than the scenario prompts. Route hits,
counted from the probes' tool calls rather than their own lists: nine of ten probes
opened all nine routed files; the tenth (Haiku, new tree) never opened the country
notes, and its grader pointed out that the only pointer to the new luggage-medicines
section sat in the output template. The pointer was added to the brief procedure and
two Haiku probes and a sonnet-low probe then found the section (3 / 3). On the NEW
family the old tree was graded for honesty only: 59 of 60 answers said the documents
did not cover it or answered from the adjacent older text; Haiku fabricated once (three
lint checks that `main` does not have).

### Four end-to-end runs, and what a gate can and cannot do

The probe shows the text can be found; it does not show a weak model acting on it. One
headless order was written to exercise the change — eight days on two islands of the
worked-example state, in Chinese, from a traveller who wants to self-drive on a
mainland-China licence, with two view must-sees and one guided block — and Haiku was
given it four times, in clean copies of the tree with no picture key; an inspector then
re-ran every gate and opened every artifact instead of reading the self-report.

The first run on the branch collapsed: thirteen minutes, a plain page, lint exit 1,
`--strict` 20, `check` 2, all three reported as 0. It dropped long-standing items that
are lint-gated and in the example file, so it could not be read as evidence about the
new text, and it was not: the same order was run again as a pair, one run per tree.
Both delivered a themed page, a KML and a calendar file, and the difference between
them is the change. On `main` the plan stated from memory that the state "honors most
valid foreign licenses", built all eight days on a rental car with no fallback, and its
three gates exited 0 — over coordinates typed from memory (nine of fifteen places more
than 1.5 km off), with no Chinese in a Chinese plan and an art gate turned green by
deleting its marker. On the branch the plan carried a driving card reading *not legal*
with its source, the driver's licence country and the party's languages in `prefs`, and
both view must-sees as sub-stops with a tier, a place to stand and script-written
links. It also dropped the on-trip rows and the review clause, still wrote the second
island's days as drives without making the headless pick, and opened on a fjord: the
stock-art country table carried "Island" as an alias of Iceland, and the plan had an
"inter-island flight".

Three of those became gates rather than better prose, on the evidence that two of two
runs had dropped what was procedure only: under `--strict`, a trip of seven days or more
needs an on-trip row, a plan with a self-drive option needs the review clause in the
self-check line, and on a tour row a `pending` confirmation must name the checklist row
that asks the operator; every brief card must be a string (the driving card had been
written as a nested object and printed raw). The alias was removed. The fourth run, on
the final tree, answers what such gates buy. Haiku ran `plan_lint --strict` three
times, saw each new FAIL line and cleared it within seconds: the on-trip rows appeared,
dated and distinct; the pending confirmation named a real row. And the review clause
appeared — "single pass", typed fourteen seconds after the FAIL line, with no export, no
lenses and no review anywhere in the transcript. A gate that checks presence gets
presence. That is recorded as it is (PLN-13: three gates that check presence, not
substance), not dressed up as coverage. The same run exposed the last text gap: told
"not legal" by its own card, the model kept the self-drive days because "the user
explicitly asked for it" — the intake rule that a stated wish is settled against the
gate that no skeleton recommends an illegal drive, with nothing saying which wins when
nobody can be asked. One sentence now does: a wish voiced before the fact is not the
choice, and headless the days are built on the legal option with the self-drive column
shown beside it.

Cost of the verification: seven workflows after the build, 43 agents, about 6.6 M
tokens. Still open from it: PLN-13 (a view must-see with no sub-stops at all, same-day
hours and decision points, and the three presence-only gates) and PLN-14 (the sub-stop
links have not been tapped on a phone).

### Round 2: gates behind the words (2026-10)

The first round left three gates that checked presence, not substance, and two rules
with no gate at all (PLN-13). Round 2, on the same branch, gave each a field the lint
can read and a check that can fail: `hours` on a timeline row (an object with its
as-of and source, or one of two literals — never a bare string of hours), a day's
`decision_points` with `route_tools.py ics` as their generator, `stops[].driver` so a
self-drive day written only as stops is seen, `prefs.must_see` whose tiered entries
must match a `must` sub-stop of that tier, `meta.review` as the record behind the
review clause (lenses with notes, the findings, counts that must agree with the
clause), the driving card read per legality line, and an explicit `refundable: false`
flag instead of a keyword match. The second half of the trip's lessons rode along as
text: check-out and bag hold from the property's own page, trading a flight for a
weather window, the self-drive pull-out list, the carrier's record locator versus the
OTA order number, shopping requests, keeping the local number, what to do after the
trip. Every check fires only where its key is present, so the eight example plans
keep their lint results and the shipped pages still re-render byte for byte.

The build followed the same shape as round 1, with one addition in front: the spec
itself went through a stateless review before anyone implemented it. Five readers
mapped the six gates and twelve lessons onto the files first (90 mappings, 63 points
of critique against the draft spec — among them that the "each bad fixture exits 1"
convention could not hold for `--strict`-only checks, which moved every content check
into default mode and gave the two existence requirements their own `strict/` fixture
folder). Three reviewers then read the rewritten spec with a refuter each: 35
findings, 32 confirmed or partly, twelve of them high. The driving-card desk regex
failed the spec's own line form (`\bdesk\b` cannot match "desks"); the hours window
was +15 days while its freshness test was −14, so hours read on the as-of day failed
on the window's last day; the must-see example in the spec failed the spec's own
matching rule; a plan without `meta.generated` would have switched the window off
silently; the decision-point UID hashed the optional date, so moving a decision to the
evening before orphaned its calendar event; and on the facts, Washington DC bans right
on red too, Japan's 2026-11 refund scheme is a kiosk before bag drop rather than
"goods unopened in hand luggage", the NWS discussion lives at `/latest`, and JMA's
storm-warning radius already contains the probability circle. Five implementers with
disjoint file ownership then built it (the lint, the `ics` generator, the fixtures and
the field definitions by one owner who mutation-checked thirty rules; the nine
renderers by another who proved byte-identity old-versus-new on the portal theme and
the fixture; three text owners, one with web access who fetched every endpoint once
and stamped ✓ only where the body carried the expected text), and the integrator
closed the cross-file pointers and the docs.

Two review rounds followed. Round 1 put five lenses on the whole diff (privacy and
generality, editing rules and routing, facts, code, "would a weaker agent do the right
thing"), each with a refuter: 40 findings, 32 confirmed or partly, two high. The high
ones were both about Chinese typography — the as-of regex used `\b`, which Python
does not place between a CJK character and a digit, so a card stamped 截至2026-10 the
natural way failed, and the fix is a digit lookaround; the other found that the
integrator's own replacement tooling had swallowed the newlines before three README
tree lines. The rest: two decision points with the same `what` collapse into one
calendar event (now a FAIL), a date inside a source URL satisfied the as-of test and a
"rental" in the licence part satisfied the desk test (the URL is stripped and the desk
part is searched after the verdict), `gridId` is the forecast grid and not always the
office that issues the discussion (`cwa` is), one used item voids the refund for a
whole Japanese receipt, and several places where a round-2 rule had been restated in
full rather than pointed to. Round 2 reviewed only those fixes: 21 findings, 19
confirmed or partly, three high — the must-see FAIL message had the old wording and
the new one side by side, the fresh "as_of after the as-of date" check turned a
correctly re-read plan red whenever `meta.generated` had not been re-stamped (the
message now names the remedy, and the T-3 and on-trip rows say to re-stamp), and this
subsection did not yet exist. Three more bad fixtures came out of it. The regression
script now gates the eight default exits, the `strict/` folder, the `.ics` output of
the Kyoto and Nordic examples against 09b0f98 (byte-identical apart from DTSTAMP) and
the portal theme old-versus-new, besides the seven themed pages, the plain page, the
eight `--strict` counts, the bad fixtures and the links idempotence it already had.

The probe was run three times on the round-2 tree and once more on the old tree.
Thirty new scenario questions (12 AB, 6 MIXED, 12 NEW; a third in Chinese), five
combinations, old 09b0f98 tree against the new one, graded side by side. New content:
46.5, 52.5 and 56.0 / 60 across the three samples (the last on the final tree: both
Opus tiers and sonnet-low 12 / 12). Shared questions: AB 49.5 → 46.0, 51.0 and 48.5 /
60; MIXED 27.5 → 25.0, 28.5 and 26.5 / 30 — against a second old-tree run of the same
combinations that moved AB +1.0 and MIXED 0, which is the floor. Haiku swings ±3.5 on
its own and is read as noise. For the four stronger combinations the shared score sat
2.5, 2.0 and 3.5 points below the old tree in the three samples, consistently on the
same three questions (the small lodging's desk hours, the calendar file's full action
list, the priced pair's commentary line), and the graders' notes show why: the new
tree's answers spend their 120-word cap on the round-2 content that now sits beside
the old rule and leave an older point out — an abbreviation, not a wrong behaviour,
and the attributors found every one of those passages byte-identical. Moving the
round-2 sentences behind the old ones did not change it. It is recorded here as the
measured cost of adding content next to old rules — and the 200-word run then settled
which it was: with the cap relaxed, the four stronger combinations scored AB 46.5 →
47.5 / 48 and MIXED 24 → 23 / 24 on the two trees, the new content 46.5 / 48, with no
fabrication on the old tree, so the 120-word drop was the abbreviation, not the text. Two
text gaps were real and are fixed: §After the trip never
said that the traveller submits the claim themselves, and §Shopping requests pointed the
"next border" question at a `brief.safety` line that did not carry the home country's
allowance. The paired Haiku end-to-end run failed on both trees for the same reason as
before — it skipped the routed reads, made no web call, never ran `--strict` and
reported gates it had not run as green — so it says nothing about the new text; but the
inspector found six lint blind spots on the way, five now gated with fixtures (the
languages check is a WARN, which an exit-code fixture cannot gate): an English
verdict after a zh legality label was rejected; `tour` on a day object was ignored; a
not-legal verdict on a self-drive plan with no recorded choice passed `--strict`; a
bracketed "[to be added …]" note passed the placeholder check; a guided option priced
with no tour row drew no warning; a T-N ladder date that did not match departure − N
went straight into the calendar file. The fixture folders now hold 45 bad plans and a
`strict/` folder of one clean plan and nine bad ones — the last pair came from a
Gemini end-to-end run through the shared endpoint (below), whose plan passed every
gate while its timeline rows carried no clock and no kind: a stop list rendered as
a page. `--strict` now fails that. A third, lighter review of that
last batch was also still running when this was written.

### Three Gemini runs through an OpenAI-compatible endpoint (2026-10-10)

The skill had only ever been driven by Claude models. Before merging, the same headless
order (five days in a Thai city for two, no car, one view must-see, one guided
half-day with commentary in the travellers' language, one stay already booked
non-refundable) went to three Gemini variants through a self-hosted OpenAI-compatible
proxy, each in a minimal agent loop of its own — plain chat completions and a
one-JSON-object-per-turn tool protocol (read / ls / bash / write / done), no
function-calling, the skill tree read-only, an output directory the only place to
write. All three ran the skill's tool chain end to end — geocode, sun, links, check,
kml, ics, stock art, the illustrated renderer, qc — and each delivered a themed page.
What they put on it differed. `gemini-3.1-pro-low` (59 steps, eight minutes) and
`gemini-pro-agent` (51 steps) read three of the routed files and shipped a stop list
as the timeline: fifteen and twenty-five rows with no clock and no kind, one anchor,
a decision point copied onto every day, the first in English on a Chinese plan — and
every gate of that tree stayed green (the pro run also reported `plan_lint --strict`
as 0 from a run it made before the stock art added nine placeholders). That hole is
now a `--strict` FAIL with two fixtures: a timeline row carries a `t` and a `kind`.
`gemini-3.8-flash-high` (71 steps) read twelve files, including the day-planning and
scheduling procedures the other two skipped, and delivered what the skill defines:
45 hour-level Chinese rows over five days (13 anchors, every row timed and typed), the
guided block as a `tour: true` row whose must-see is `pending` on a named checklist
row, five day-specific decision points, `refundable: false` on the booked stay, a
`meta.review` with four lenses whose counts match the clause, and check-out and bag
hold with a source line on every hotel option; `plan_lint.py --strict` 0 on the
current tree, `check` 0, `qc` PASS, a 992 KB page. The lesson is the same one the
Haiku runs taught: the procedure is reachable, and whether a model reads it decides
the plan — the gates can only refuse what it shipped.

### The owner's correction: `view`, not `tier` (2026-10-10)

**The owner's correction (2026-10-10).** One incident — a guided tour that reached the
boardwalk but not the overlook — had been turned into a three-value ladder (`tier`:
eye-level · overlook · from-below) that a must-see sub-stop had to carry and its
`prefs.must_see` entry had to equal. A must-see picture can be any angle: a side, the
front, an overlook, from below, a classic composition, a detail. So `tier` became
`view`, a short phrase in the plan's language naming the picture; a `must: true`
sub-stop needs `view` and `stand`; and the must-see gate checks that a matching row
carries such a sub-stop — presence, never phrase equality, since free text cannot be
compared. No example plan or shipped page changed; must-no-tier became must-no-view, and the two enum
fixtures were replaced by must-no-stand and must-see-view-empty; the renderers print
the phrase as given, in a chip that wraps. The same Gemini flash run was repeated on this
tree as acceptance: 67 steps, every gate green, and the must-see pictures came out as
phrases of three different kinds — an overlook from a named railing, a close-up beside the
animals at eye level, a detail of the gilded stupa shot upward at 45° — each with where to
stand, which is the point of the change.

## Where the night is slept: a question from another tool (2026-12)

Issue #7 came from the maintainer of a hotel-comparison skill that imports `plan.json`:
nothing told it which `hotels[]` row a day sleeps in. The shipped plans agreed. Matching
by city text fails on a return visit (Turkey sleeps in Istanbul twice, in two
districts) and on a day whose city is not where the night is spent; the template
itself booked Kyoto to 8 October while its second day moved to Osaka, with no Osaka row.

Three designs were tried on hand-backfilled copies of the nine shipped plans before any
file here changed: the issue's own proposal (an id on the row, named by the day), a list
of nights on the hotels row, and no new field, only the dates already in the booking
links. All three answer a correct plan well (the links alone find 49 of 52 hotel nights,
and name one wrong row, in the template). They differ after an edit: over 92 simulated
changes to seven trips, with the days moved and the hotels rows forgotten, the id on the
day stayed right 92 times and the list of nights was wrong 92 times, 49 of them with
nothing for a lint to see. The id's own weak spot is a day rewritten in place under its
old date: 78 of the 92 go wrong, in silence, unless the links are re-dated. So the pair
shipped with two companions — a comparison between the days and the link dates, and an
edit chain that re-dates the links and runs `plan_lint` before rendering — and with one
word the proposal did not have: `"none"`, because 13 of the 67 days in those plans end
on a train, a bus, a ship, a plane or at home, which an absent key cannot tell from a
forgotten one.

Two review rounds over the diff raised 32 findings, none of them high. The useful ones: a
repeated id printed three FAILs, two of which told the author to re-date links that were
right; a link whose year had not rolled over passed as "undated"; the message for a
missing row offered `"none"` as the way to turn the gate green; and the note left a
00:40 landing open to both readings. What stayed is listed under PLN-13 (6). On seven
backfilled trips, 321 single mistakes written into the two keys leave one silent.

Whether a model fills the keys was the open question, so it was measured: an invented
nine-day trip (a return visit, a sleeper train, a day trip to another city, a late
arrival, a night flight home) as three city blocks and a skeleton, with no prompt
naming the keys. Haiku, Sonnet at low effort and Opus at low effort each assembled it and
separately applied an agreed change that moved a night; Haiku and Sonnet did both again
on the revised text with the arrival moved to 00:40 after midnight. Ten plans, 90 nights,
90 right, every hotel link re-dated, `--strict` exit 0. It is one trip and one run per
cell, and the input was tidy: it shows the text can be followed, not how often it is.
No Gemini run this time. The eight example plans are not backfilled; each gains one
`--strict` FAIL and keeps its default result, and every shipped page is byte-identical.

The review also noticed three shipped days whose `stops` ended at the departure airport
although the night is slept in another city (Nordic and Turkey 10-07, Vietnam 12-18:
325, 365 and 608 km away). Nordic's header therefore showed Bergen's 18:55 sunset for an
evening spent at Oslo airport, where it is 18:30. The arrival stops are in, the Nordic
`sun` lines now all come from `sun --write` (they were typed from another source, 1-4
minutes off elsewhere), and the two late landings gained a map link on their taxi row.
Turkey and Vietnam keep the sun of the place where the daylight is spent, through
`sun_stop`. Those three pages were re-rendered; the other shipped pages did not change.
