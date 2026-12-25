# Research progress and handover

**As of:** 25 December 2026<br>
**Plan:** research-plan.md v0.2 (pilot protocol v0.1)<br>
**Source register:** v0.4  
**Novel data schema:** 0.1-pilot (provisional, not frozen)  
**Current phase:** Phase 2 — first and second pilots accepted; third pilot delivered for review; Phase 3 not started

## Current state

- Initiator approved the third pilot after the second delivery. Reconstructed baseline by overlaying the accepted book 01 delta on the accepted book 03 archive. No write to Git repository.
- Book 10 provisional JSON: 41 places (15 modern feature anchors), 41 principal occurrences, 40 legs, seven subsidiary tracks, 16 incidents and 16 non-travel references. Read all ten chapter-numbered Logan commentaries, public opening sample and selected chapter-level references. No full primary access or curated map/route geometry imported.
- Book 10 distinguishes actual river repairs and grounding at Penedo from inferred river traversal, Allen’s prize journey to Valparaíso from Jack’s route, Galápagos sea passage from island landing, westward pursuit direction from Marquesas arrival, and two distinct unknown Pacific island episodes. No antimeridian crossing established. Retain synthetic seam test for later model phase, outside the novel collection.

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
- [novels/10-the-far-side-of-the-world.json](novels/10-the-far-side-of-the-world.json) — third provisional structured record.
- [notes/10-the-far-side-of-the-world.md](notes/10-the-far-side-of-the-world.md) — third-pilot findings and targeted verification.
- [phase-2-pilot-10-change-manifest.md](phase-2-pilot-10-change-manifest.md) — delta manifest.
- This handover.

## Novel inventory

Publication order checked against bib-norton-2011 (publisher's 21 November 2011 announcement, p. 1) and bib-compendium (publication-order list). UK naming is preferred where versions differ; punctuation is normalised for stable filenames. IDs are provisional stable publication-order identifiers, independent of title spellings.

| ID | Title | Research status | Publication clearance |
|---|---|---|---|
| 01-master-and-commander | Master and Commander | Second provisional pilot complete (partly primary opening, otherwise secondary); accepted for progression | Not cleared |
| 02-post-captain | Post Captain | Not started | Not assessed |
| 03-hms-surprise | HMS Surprise | First provisional pilot complete (secondary-derived); accepted by initiator | Not cleared |
| 04-the-mauritius-command | The Mauritius Command | Not started | Not assessed |
| 05-desolation-island | Desolation Island | Not started | Not assessed |
| 06-the-fortune-of-war | The Fortune of War | Not started | Not assessed |
| 07-the-surgeons-mate | The Surgeon's Mate | Not started | Not assessed |
| 08-the-ionian-mission | The Ionian Mission | Not started | Not assessed |
| 09-treasons-harbour | Treason's Harbour | Not started | Not assessed |
| 10-the-far-side-of-the-world | The Far Side of the World | Third provisional pilot complete (partly primary opening, otherwise secondary); review pending | Not cleared |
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

Three first-pass pilots complete; 17 not started for reconstruction. A limited book-15 lead is not progress on canonical route collection. No novel is baseline-ready or publicly cleared.

## Approved Phase 1 strategy and ongoing decisions

- Phase 1 checkpoint accepted; pilot order 03, 01, 10 retained. Secondary-derived pilot acceptable as a provisional research record only, pending verification.
- Build independent narrative-based records initially; keep the specialist mapping projects out of the collection workflow unless a later comparison phase is agreed. Do not use a paid or subscription source without legitimate access and applicable permission.
- Treat the antimeridian as a modelling requirement but not a demonstrated feature of book 10. Third pilot confirms absence of affirmative evidence for crossing, not proof of non-crossing. Test a genuine case later if agreed, or use an explicitly synthetic fixture in Phase 3.
- No formal schema adopted yet. Follow pilot JSON and logical model in research-plan.md; change conventions deliberately if book 01 exposes shortcomings.

## Next task — viability discussion

[Resume here](../viability/overview.md). The review is underway. Keep discussion and decisions in viability/ until the gate verdict changes the research programme.

**Bounded scope:** initiator reviews third pilot and decides the [viability gate](../viability/overview.md). Only if approved, proceed to Phase 3 — data-model and presentation review using the three provisional pilots in accordance with research-plan.md.

All three pilot datasets are now delivered, but book 10 is awaiting review. Do not initiate systematic collection, freeze schema, or implement a route renderer yet. After approval, compare all three pilots and their weaknesses: ocean-scale travel (03), dense Mediterranean visits and conditional alternatives (01), and uncertain Pacific destinations, actor/vessel forks, river reach and discontinuity (10). Decide typed event/actor/place relations, source-level confidence and hypothesis representation, local-versus-ocean scale presentation, and explicit no-render gap behaviours. Identify what must be verified in primary text before public presentation. Use a clearly synthetic seam-crossing test outside the novel data; book 15 remains a possible genuine validation case if authorised. Follow research-plan.md for the detailed next-phase mandate.

Q-02 (whether to approach Tom Horn prior to systematic collection) remains outstanding: no contact or curated route reuse authorised. No public release or permission inferred. All pilot records remain provisional and private pending clearance.

## Installation

This third-pilot ZIP is a delta against the accepted second-pilot state (first archive overlaid by second delta), containing only three modified and three new files under research/. Extract at repository root if the modified files are unchanged since the prior delivery; otherwise compare/merge instead of overwriting. See delta manifest for paths and baseline hashes. Both earlier novel JSON files, their companion notes/manifests and Phase 1 assessment are intentionally unchanged and omitted.
