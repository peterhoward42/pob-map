# Research progress and handover

**As of:** 24 December 2026  
**Protocol:** research-plan.md v0.1  
**Source register:** v0.2  
**Novel data schema:** 0.1-pilot (provisional, not frozen)  
**Current phase:** Phase 2 — first pilot delivered for review; books 01 and 10 outstanding

## Current state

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
- This handover.

## Novel inventory

Publication order checked against bib-norton-2011 (publisher's 21 November 2011 announcement, p. 1) and bib-compendium (publication-order list). UK naming is preferred where versions differ; punctuation is normalised for stable filenames. IDs are provisional stable publication-order identifiers, independent of title spellings.

| ID | Title | Research status | Publication clearance |
|---|---|---|---|
| 01-master-and-commander | Master and Commander | Not started — pilot source test done | Not assessed |
| 02-post-captain | Post Captain | Not started | Not assessed |
| 03-hms-surprise | HMS Surprise | First provisional pilot complete (secondary-derived); review pending | Not cleared |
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

One first-pass pilot complete; 19 not started for reconstruction. Source reconnaissance of books 01, 10 and a limited lead for book 15 is not progress on canonical route collection. No novel is baseline-ready or publicly cleared.

## Approved Phase 1 strategy and ongoing decisions

- Phase 1 checkpoint accepted; pilot order 03, 01, 10 retained. Secondary-derived pilot acceptable as a provisional research record only, pending verification.
- Build independent narrative-based records initially; keep the specialist mapping projects out of the collection workflow unless a later comparison phase is agreed. Do not use a paid or subscription source without legitimate access and applicable permission.
- Treat the antimeridian as a modelling requirement but not a demonstrated feature of book 10; test a genuine case later or use explicitly synthetic geometry in Phase 3.
- No formal schema adopted yet. Follow pilot JSON and logical model in research-plan.md; change conventions deliberately if book 01 exposes shortcomings.

## Next task

**Bounded scope:** Phase 2, second pilot — *Master and Commander* (book 01).

1. Read inception-brief.md, research-plan.md, this handover, source assessment, source register, unresolved questions and first pilot files.
2. If primary access is still unavailable, make this explicit. Use the opening sample for claims actually attested there, then independent summaries and chapter/incident references. Focus on dense regional movements, repeated Mediterranean calls, separate vessels and local features. Do not import Horn or King routes.
3. Produce `research/novels/01-master-and-commander.json` and `research/notes/01-master-and-commander.md`; use the pilot conventions provisionally, flag alterations or model deficiencies rather than silently freezing the schema.
4. Verify sources and geographic features, validate IDs, links, ordering, repeated calls and legs, update the register, progress and unresolved questions.
5. Stop at the second-pilot checkpoint and identify the third bounded task (book 10). Keep the first pilot review and whether to approach Tom Horn visible to the initiator. Do not enter Phase 3 before all three pilots are inspected.

**Constraint:** do not promote a page cited by a secondary source into a primary-attested claim unless the relevant original text was actually read. Do not fill gaps by guessing. Keep permission-sensitive material out of public commits.

## Installation

The delivery archive contains six files under the intended relative path `research/`, including the unchanged Phase 1 source assessment. Extract at the repository root or merge if local research files have changed. Use the record privately pending publication review. No repository write attempted or performed.
