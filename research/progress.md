# Research progress and handover

**As of:** 24 December 2026  
**Protocol:** research-plan.md v0.1  
**Source register:** v0.3  
**Novel data schema:** 0.1-pilot (provisional, not frozen)  
**Current phase:** Phase 2 — first pilot accepted; second pilot delivered for review; book 10 outstanding

## Current state

- Initiator accepted the book 03 pilot and authorised book 01. Re-read both repository briefs; public GitHub main did not contain research/, so accepted archive was the research baseline. No repository writes.
- Book 01 provisional JSON: 27 places, 38 principal occurrences (including explicit unresolved candidate placeholders), 37 legs, 5 subsidiary tracks, 13 incidents and 11 non-travel references. Read all 12 Press Gang chapter commentaries, public opening sample, another chapter account and selected reference sources; full primary text inaccessible. No curated route geometry imported.
- Book 01 exposes uncertainty about Cagliari–Leghorn–Genoa sequence, Alexandria actual arrival, Malta-to-Mahon return, and precise coastal locations. Explicit gaps/candidates, separate prize and Stephen movements, repeated Mahon calls. No schema freeze.

- Re-read the repository inception brief and research plan. Repository root was inspected via public read access; no existing research directory was listed. No repository write was attempted or made.
- Consulted publisher bibliography, public samples of the primary novels, narrative summaries and selected chapter-level/incident references, specialist project descriptions, geographical source terms and reader-resource leads.
- Initiator accepted the Phase 1 output and authorised progression. First independent pilot of book 03 completed using all 11 public Press Gang chapter commentaries and selective companion references. No specialist track geometry or curated route dataset copied or imported.
- Book 03 provisional JSON: 40 places, 32 ordered principal occurrences, 31 legs, 5 subsidiary tracks, 11 incidents, 10 non-travel references. Modern geographic reference anchors only, no asserted ship fixes, no shaping geometry. Primary verification remains outstanding.
- Source assessments distinguish retrieved content, limited excerpts, failed access, and leads only. This is not a claim that all twenty itineraries have been researched.

### Checkpoint files

- [sources.json](sources.json) — versioned source register, access observations, rights and dependencies.
- [source-assessment.md](source-assessment.md) — source findings and pilot feasibility tests.
- [unresolved-questions.md](unresolved-questions.md) — decisions, access barriers, and publication restrictions.
- [novels/03-hms-surprise.json](novels/03-hms-surprise.json) — first provisional structured record.
- [notes/03-hms-surprise.md](notes/03-hms-surprise.md) — first pilot findings, decisions and limitations.
- [novels/01-master-and-commander.json](novels/01-master-and-commander.json) — second provisional structured record.
- [notes/01-master-and-commander.md](notes/01-master-and-commander.md) — second pilot findings, targeted verification and model weaknesses.
- [phase-2-pilot-01-change-manifest.md](phase-2-pilot-01-change-manifest.md) — delta manifest.
- This handover.

## Novel inventory

Publication order checked against bib-norton-2011 (publisher's 21 November 2011 announcement, p. 1) and bib-compendium (publication-order list). UK naming is preferred where versions differ; punctuation is normalised for stable filenames. IDs are provisional stable publication-order identifiers, independent of title spellings.

| ID | Title | Research status | Publication clearance |
|---|---|---|---|
| 01-master-and-commander | Master and Commander | Second provisional pilot complete (partly primary opening, otherwise secondary); review pending | Not cleared |
| 02-post-captain | Post Captain | Not started | Not assessed |
| 03-hms-surprise | HMS Surprise | First provisional pilot complete (secondary-derived); accepted by initiator | Not cleared |
| 04-the-mauritius-command | The Mauritius Command | Not started | Not assessed |
| 05-desolation-island | Desolation Island | Not started | Not assessed |
| 06-the-fortune-of-war | The Fortune of War | Not started | Not assessed |
| 07-the-surgeons-mate | The Surgeon's Mate | Not started | Not assessed |
| 08-the-ionian-mission | The Ionian Mission | Not started | Not assessed |
| 09-treasons-harbour | Treason's Harbour | Not started | Not assessed |
| 10-the-far-side-of-the-world | The Far Side of the World | Not started — pilot source test done | Not assessed |
| 11-the-reverse-of-the-medal | The Reverse of the Medal | Not started | Not assessed |
| 12-the-letter-of-marque | The Letter of Marque | Not started | Not assessed |
| 13-the-thirteen-gun-salute | The Thirteen-Gun Salute | Not started | Not assessed |
| 14-the-nutmeg-of-consolation | The Nutmeg of Consolation | Not started | Not assessed |
| 15-clarissa-oakes | Clarissa Oakes (US: The Truelove) | Not started — possible longitude-boundary test lead | Not assessed |
| 16-the-wine-dark-sea | The Wine-Dark Sea | Not started | Not assessed |
| 17-the-commodore | The Commodore | Not started | Not assessed |
| 18-the-yellow-admiral | The Yellow Admiral | Not started | Not assessed |
| 19-the-hundred-days | The Hundred Days | Not started | Not assessed |
| 20-blue-at-the-mizzen | Blue at the Mizzen | Not started | Not assessed |

Outside initial scope: novel 21, *The Final Unfinished Voyage of Jack Aubrey* (US: *21*). Inclusion remains deferred.

Two first-pass pilots complete; 18 not started for reconstruction. Source reconnaissance of book 10 and a limited lead for book 15 is not progress on canonical route collection. No novel is baseline-ready or publicly cleared.

## Approved Phase 1 strategy and ongoing decisions

- Phase 1 checkpoint accepted; pilot order 03, 01, 10 retained. Secondary-derived pilot acceptable as a provisional research record only, pending verification.
- Build independent narrative-based records initially; keep the specialist mapping projects out of the collection workflow unless a later comparison phase is agreed. Do not use a paid or subscription source without legitimate access and applicable permission.
- Treat the antimeridian as a modelling requirement but not a demonstrated feature of book 10; test a genuine case later or use explicitly synthetic geometry in Phase 3.
- No formal schema adopted yet. Follow pilot JSON and logical model in research-plan.md; change conventions deliberately if book 01 exposes shortcomings.

## Next task (await approval)

**Bounded scope:** Phase 2, third pilot — *The Far Side of the World* (book 10).

Stop here for the initiator's review; do not undertake book 10 until authorised. If approved, read both earlier pilot records/notes and the protocol and apply the provisional approach to book 10, prioritising uncertain Pacific locations, divergence from intended route and ending, and test whether a real antimeridian crossing is actually established. If not, preserve a separate synthetic test for Phase 3. Do not use the misassigned BookRags book 10 guide. Record model findings without freezing schema until all three pilot reviews. Q-02 (whether to approach Tom Horn following an independent pilot) remains outstanding; no contact or route reuse authorised.

**Constraint:** no source cited by a secondary source is primary-attested unless actually read; do not fill gaps by guessing. Permission-sensitive material is private pending clearance.

## Installation

The second-pilot ZIP is a delta against the accepted archive, containing only three modified and three new files under research/. Extract at repository root if the modified files are still at the accepted baseline; if edited locally, compare/merge rather than overwrite. See manifest for exact paths and baseline hashes. The accepted book 03 JSON, notes and Phase 1 assessment are unchanged and intentionally omitted.
