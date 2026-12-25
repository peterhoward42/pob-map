# Mapping the voyages of Aubrey and Maturin

## Geographical research plan and working protocol

**Status:** Version 0.2 — 25 December 2026 (viability review added, pilot records retain protocol 0.1)<br>
**Companion document:** `inception-brief.md`

## 1. Purpose

The first substantive objective of the project is to establish an ordered geographical account of the movements within each of Patrick O'Brian's Aubrey–Maturin novels. This will form the common data foundation for a configurable map-generation system, capable of producing world and regional maps, interactive presentations and printable vector artwork.

This document defines how that research should be undertaken and recorded. It is intended to be usable by successive AI research sessions, without reliance on the original conversation or on the memory of any particular assistant. The repository is the authoritative record of the project.

The initial deliverable is a credible, inspectable and revisable dataset for the twenty completed novels. Inclusion of the unfinished twenty-first remains an explicit decision for later. Neither artistic design nor the development of a website is part of this research exercise.

## 2. The editorial principle: geography through the eyes of the reader

The governing criterion is the likely significance of a piece of geographical information to someone who has read the novel.

The dataset should be sufficiently rich to remind that reader of the geographical experience of the book: the sweep of an ocean crossing, the recognition of a familiar port, the passage through an unusual stretch of water, or the place where something memorable happened.

There are four complementary dimensions of interest:

| Dimension | What to capture |
| --- | --- |
| Global | The overall direction and geographical sweep of the journey, including ocean crossings, continental coastlines and major passages. |
| Regional | Ports of call, islands, capes, seas, straits and other significant intermediate locations. |
| Local | Estuaries, channels, rivers, anchorages, roadsteads and other smaller features that matter to the geographical experience of a particular novel. |
| Narrative | Locations connected with memorable events, such as battles, storms, groundings, emergencies and significant deviations from an intended passage. |

These are not mutually exclusive classes. A small anchorage could be particularly memorable; a large geographical feature might deserve little attention if it has no particular significance in the story.

Capture information at a finer resolution than an initial A2 world map is likely to display. It is easier to omit detail at rendering time than to repeat the research for a regional or interactive map. Equally, resist turning the dataset into an exhaustive gazetteer or a plot synopsis.

Narrative incidents are a secondary enrichment, not an obstacle to completing the main geographical tracks. Brief descriptions should explain why a location matters or how an event altered the passage, rather than retell the story. Uncertain incident locations should not be assigned invented coordinates.

## 3. The unit of reconstruction

Each novel is an independent unit and has one ordered geographical track. Successive voyages within it are treated as parts of that track, irrespective of changes of ship or command. The sequence and direction of travel are essential.

- Include repeated visits as separate occurrences, preserving their order.
- Do not join successive novels into a single series-wide itinerary or import movements from another book just to make the route continuous.
- Distinguish travel actually undertaken from intended destinations, recalled journeys, places merely mentioned and hypothetical routes.
- Where the movements of Jack and Stephen diverge, retain significant subsidiary movements separately rather than interleaving them into an impossible single voyage. During the pilot, decide how best to select the principal track and represent meaningful exceptions, including overland travel.
- Record major weather-related or emergency diversions where the evidence establishes them. Distinguish the intended passage from the actual deviation and recovery, if known.
- Do not attempt to recreate precise courses, logbook positions or navigational manoeuvres. A geographically meaningful conceptual track is sufficient.
- Where the order or continuity is not established, preserve an explicit gap or uncertainty rather than conceal it with an apparently authoritative line.

The route should ultimately be drawable in the correct direction. That does not require every mile of the line to be supported by narrative evidence.

## 4. Evidence, reconstruction and uncertainty

Keep three different kinds of information distinct throughout the work.

1. **Narrative observations:** locations, movements, sequence relationships, incidents and diversions reported in an identifiable source about the novel.
2. **Geographical interpretation:** identification of historical names with real places, approximate locations, and inferences about the sequence or course of a passage.
3. **Cartographic shaping:** points introduced solely to draw a geographically plausible connection between established locations, for example to route a line around a headland.

An established departure and arrival do not establish the precise track between them. Intermediate shaping points must never be presented as locations stated in the novel. A historically plausible passage may be useful without being known to have happened that way.

Distinguish how an assertion is known (primary text, secondary account, geographical inference, etc.) from confidence in that assertion. A well-supported secondary account is not the same as having verified the original text; an approximate incident location is not necessarily a disputed incident.

Use a small, consistent evidence vocabulary, provisionally:

- **Primary-attested:** verified directly in an identifiable edition or chapter of the novel.
- **Secondary-reported:** explicitly reported by an identified secondary source.
- **Inferred:** a stated deduction from evidence, with the reasoning recorded.
- **Illustrative:** introduced for geographic or cartographic purposes, not claimed as narrative evidence.
- **Unresolved:** evidence is missing, contradictory or insufficient to support a choice.

Confidence in identity, location and ordering can differ. Record the uncertainty that actually matters, rather than manufacturing a numerical confidence score. Conflicting accounts should be retained in the working evidence and resolved consciously, not silently merged.

## 5. Sources, provenance and permissions

### Source discovery

Investigate the following categories, without presuming that any one is sufficiently complete or accessible:

- The novels themselves, where lawful access to the relevant text is available.
- General plot summaries, reviews, synopses and other independently written accounts that establish the sequence of movements.
- Specialist discussions, geographical companions and chapter-by-chapter resources.
- Historical and modern geographical references, gazetteers and maps, to identify places, coordinates and physical routes.

Particularly promising leads from the inception discussion are:

- Tom Horn's [Patrick O'Brian Mapping Project](https://www.cannonade.net/index.php).
- Horn's [A Patrick O'Brian Atlas](https://www.cannonade.net/blog/a-patrick-obrian-atlas).
- Dean King's *Harbors and High Seas*, a geographical companion to the novels.
- Discussions among readers, including the Patrick O'Brian Appreciation Society.

These are research leads, not an assertion that their coverage, accuracy, availability or reuse conditions have been verified. Do not declare a source consulted on the strength of a search result alone or rely on an AI's unaided recollection as evidence.

### Claim-level provenance

Record provenance at the level of each substantive geographical assertion, not just a bibliography for the novel as a whole. A port's visit, its position, its occurrence in the journey, the geography of the subsequent passage and an incident at that port may have different supporting sources.

For each source used, maintain an entry in a common source register containing:

- Stable source ID, author or responsible organisation, title and source type.
- URL or bibliographic reference, edition/version where known, and date accessed.
- Relevant licence or terms, rights holder/contact if known, and permission status. Where unknown, record that explicitly.
- Relationships to other sources, where known (e.g. a summary derived from another account).

Each evidence link should give the source ID, a retrievable locator (chapter, edition/page, section heading, map feature or anchored URL as appropriate), the particular assertion it supports, and a short note if explanation is needed. Record opposing evidence too. Use concise original paraphrases, not copied passages of the novels or extensive secondary-source text.

Coordinate identification has its own provenance. A novel may establish that a ship was in a named harbour; a gazetteer may establish where that harbour is. Neither necessarily supplies the other fact.

### Respect for existing work

Independently reconstructing movements from a range of sources is a different process from transcribing an existing atlas, tracing somebody else's routes or importing a curated waypoint dataset. Keep that distinction visible in the research history.

Begin with an independent reconstruction using narrative sources where practicable. Specialist mapping resources can be assessed for coverage, accessibility and permissions during reconnaissance. Before wholesale extraction, tracing, adaptation or import, agree the approach with the project initiator and establish appropriate permissions.

Maintain a record of whether a resource has merely been identified, consulted for comparison, used for specific assertions, or incorporated as data. Agreement between two dependent sources is not independent corroboration.

Access to material does not itself establish a right to republish it. Neither does an acknowledgement necessarily substitute for permission. Mark unresolved rights questions as publication blockers for the affected material; do not assume that an internal research baseline is automatically publishable. Keep working notes and any permission-sensitive material out of public commits or releases until cleared. The same principles will apply to base-map and gazetteer data, and to future community contributions.

The project intends to complement existing contributors' work and may eventually be offered to them. Good provenance should make appropriate acknowledgements, requests for permission, or replacement of unsuitable sources straightforward.

## 6. Provisional data organisation

Use repository-friendly, inspectable and versionable formats. Keep the implementation deliberately light until the pilot has exposed the real modelling requirements.

Suggested layout:

```text
pob-map/
  inception-brief.md
  research-plan.md
  research/
    progress.md
    sources.json
    novels/
      01-master-and-commander.json
      02-post-captain.json
      ...
    notes/
      01-master-and-commander.md
      ...
    unresolved-questions.md
    schema/
```

This is a starting convention, not a commitment to a particular database, formal schema or rendering technology. A separate research protocol can be extracted from this plan if it becomes useful; avoid maintaining duplicate instructions.

### Logical model

| Entity | Minimum useful content |
| --- | --- |
| Novel | Stable ID, publication-order number, title, research status. |
| Place | Stable ID, narrative/historical name, modern name or aliases, location or geographical extent, coordinate evidence and precision. |
| Track occurrence | Stable ID, place reference or unresolved location, position in the principal ordered sequence, type of movement or waypoint, reader significance, narrative evidence. |
| Leg | Connection between successive occurrences, supporting evidence about the passage, continuity/uncertainty, optional separately identified shaping geometry. |
| Incident | Stable ID, associated occurrence or leg, short original description, significance, location or location uncertainty, evidence, and any actual effect on the passage. |
| Evidence | Source ID, locator, assertion supported or disputed, evidence classification and relevant reasoning. |

These entities may be nested or stored separately. The pilot should determine the simplest practical JSON structure. Stable identifiers should survive corrections and reorderings, allowing a reader or later maintainer to refer to a specific claim without relying on array indices.

Use WGS 84 decimal-degree latitude and longitude as the provisional geographical coordinate convention. Do not represent an uncertain offshore location with an unjustifiably exact point; allow an approximate region, a bounding extent, or no coordinates. Use historical names where helpful to readers, with modern identification recorded separately.

The track occurrence sequence, rather than arbitrary dates or coordinates, is the primary ordering mechanism. A map projection, line colours and labelling choices do not belong in the canonical research dataset.

Store original evidence and unresolved questions in structured records or companion research notes. The important thing is that future sessions can recover the reasoning and reproduce the link between a published geographical assertion and its source.

## 7. Phased programme of work

Each phase produces a repository checkpoint. Later sessions can resume from it. Phases may be revisited when discoveries warrant it, but avoid embarking on systematic collection before the pilot has established a workable methodology.

### Phase 1 — Source reconnaissance

Investigate the accessibility, quality, scope and known rights conditions of candidate sources. Identify which are likely to establish broad geographical movements and which provide useful local or narrative details. Test whether the research can proceed independently of specialist mapping datasets.

**Deliverable:** an initial source register, a short assessment of promising research approaches and any access or permission obstacles. Establish the inventory of novels and initialise the progress record. No wholesale dataset copying or reconstruction of every novel at this stage.

**Exit criterion:** a practical source strategy for the pilot novels, with any major obstacles and proposed decisions visible to the initiator.

### Phase 2 — Pilot research

Research three contrasting novels, provisionally:

- *Master and Commander* — the challenge of dense regional and local Mediterranean geography.
- *HMS Surprise* — the challenge of long intercontinental passages.
- *The Far Side of the World* — the challenge of extensive Pacific geography and potentially crossing the longitude boundary.

These choices were proposed at inception and should be checked during reconnaissance. Substitute a novel if another case would test the model materially better, and record why.

For each, establish the backbone of ordered movements first, then enrich it with significant regional and local detail, memorable incidents and consequential deviations where evidence permits. Geolocate the established places, record uncertainties and produce a provisional structured file and accompanying notes.

A very simple diagnostic drawing may be useful to expose implausible connections or incorrect ordering. It is not an artistic prototype.

**Deliverable:** independently inspectable research records and provisional data for each pilot novel, with claim-level provenance, source register updates and an account of problems encountered.

### Viability gate — after the pilots, before Phase 3

Review the pilots against the founding ambition in inception-brief.md. Would the initiator want to frame the combined map, and could a reader follow a chosen book in the right direction? Acceptance of the research does not settle either question.

- Identify where missing evidence changes the shape or ending of a journey. Distinguish gaps that targeted reading might settle from uncertainty the artwork must accommodate.
- Assess legibility at actual print size, including repeated calls and overlapping journeys. Treat audience reactions as untested until observed.
- Consider what the project adds to existing work, the cost of independent verification and whether private use alone would justify continuing if publication or collaboration proved impractical.
- Where discussion alone cannot settle a material risk, agree the cheapest discriminating test and its stopping condition. A disposable print-scale sketch may be agreed here. Keep hypothetical geometry separate from research records.

**Deliverable and exit criterion** — Record the initiator’s decision to proceed, narrow the ambition, pause or stop, with accepted limitations and any conditions. A pending test keeps the gate open. Resolve the third pilot review and agree the scope before starting Phase 3. Start with the [viability overview](viability/overview.md). The [initial discussion](research/viability-review.md) provides supporting evidence.

### Phase 3 — Review and stabilise the protocol and model

Compare the three pilot results. Do the tracks capture the geographical experience of the books? Can a separate researcher distinguish reported movements from inferred connections? Are local and incident details useful without overwhelming the primary itinerary? Can a developer draw the tracks and suppress details at different scales?

Resolve the representation of route gaps, divergent movements, uncertain events, repeated visits, leg evidence and geography crossing the antimeridian. Define the data schema, validation rules and practical completion standard. Review the level of effort and availability of material before committing to the full series.

**Deliverable:** revised protocol, agreed schema/conventions, pilot files migrated to those conventions, and a scoped plan for the remaining novels.

**Exit criterion:** the model is adequate for systematic research, subject to later versioned refinement. Significant design decisions or unresolved trade-offs should be reviewed with the initiator before proceeding.

### Phase 4 — Systematic research of the remaining novels

Work novel by novel, using the agreed methodology and keeping the data in separate files. Each novel should be a self-contained research task; if it is especially complex, divide it into named subsections while preserving the overall sequence.

Prioritise the broad itinerary before spending disproportionate effort on secondary enrichment. Investigate memorable local features and diversions, but do not hold a usable track indefinitely for an elusive minor detail.

Where a source is inaccessible or evidence falls short, report the gap. Do not invent information to meet a completion target.

**Deliverable per novel:** structured geographical record, supporting notes as needed, source register updates, unresolved questions and progress/status updates.

### Phase 5 — Dataset-wide quality assurance

Perform both mechanical validation and a geographical/editorial review, preferably with fresh eyes.

- Check that all novel IDs, stable item IDs and source references resolve and that files satisfy the agreed schema.
- Check the order of movements, repeated visits, divergent routes and boundaries of each novel.
- Check place identities, coordinate validity, geographic extent and historical naming.
- Inspect diagnostic tracks for unintended land crossings on sea passages, implausible jumps, longitude-boundary issues and misplaced incident markers.
- Check representative claims, and specifically disputed or high-significance claims, back against the evidence.
- Review consistency of significance, uncertainty, source attribution and the distinction between evidence and shaping geometry across the corpus.
- Record missing coverage and source/permission issues rather than hiding them.

**Deliverable:** validation results, corrections, outstanding-question register and a documented assessment of dataset readiness.

### Phase 6 — Establish a versioned research baseline

Draw a line under the first collection exercise. Identify the dataset version and schema version, describe the coverage and known limitations, and document the source and permission position.

The baseline can be used for private cartographic experiments even if the public release still awaits permission, substitution of data or review. A public release is a separate decision and must exclude or resolve material that is not cleared for the intended use.

The dataset must remain corrigible. Future evidence or community-proposed corrections should result in inspectable revisions rather than silent changes to apparently definitive maps.

**Deliverable:** a tagged or otherwise identifiable research baseline with a coverage summary, provenance register, known limitations and publication-readiness assessment.

## 8. Working method for each novel

A typical research session should proceed as follows:

1. Read the current protocol, source register, progress record and any existing files for the assigned novel.
2. Establish which sources are accessible and allowed for the intended research. Record what was actually consulted.
3. Reconstruct the high-level itinerary in narrative order, before concentrating on coordinates.
4. Add reader-significant ports, passages and local geography. Add brief incident and diversion records where supported.
5. Resolve historical names and locate the geographical features. Record the evidence and precision of each identification.
6. Establish which connections are documented, inferred, illustrative or unresolved. Preserve conflicting evidence and uncertain ordering.
7. Validate the structured data and inspect it for geographical coherence. Review its usefulness to a reader, not merely the number of places included.
8. Update the shared source register, research notes, unresolved questions and progress record. Leave a clear statement of what has been completed and what should happen next.

A novel is ready for the initial baseline when its principal journey is sufficiently established to communicate its broad direction and geography, the memorable detail supported by available sources has been considered, the evidence is traceable, and outstanding uncertainties are explicitly represented. A minor unresolved incident need not block acceptance. A missing major leg or unresolved rights question must remain visible; research readiness and publication readiness are separate judgements.

## 9. Continuity across AI sessions

Maintain `research/progress.md` as a concise working handover, not a chronological transcript. At minimum it should contain:

- Current research phase and protocol/schema version.
- Novel-by-novel status: not started, in progress, awaiting evidence/review, or baseline-ready; separate publication-clearance status where relevant.
- Completed tasks and links to the repository files produced or changed.
- Decisions affecting the methodology, and unresolved questions or dependencies.
- Exactly what the next session should attempt, with a bounded scope and expected output.

Keep source IDs and identifiers consistent across sessions. Change a shared schema or convention deliberately, migrate affected data where necessary, and record the decision. Do not overwrite existing evidence or discard unresolved issues simply because a new session prefers a different interpretation.

A suitable instruction for a new session is:

> Read inception-brief.md, research-plan.md, research/progress.md and any relevant research protocol, schema, source register and novel files in this repository. Undertake the next outstanding research task defined in the progress record. Follow the established evidence and provenance conventions. Produce or update the agreed repository files, validate the work, update the progress record and identify the next task. Do not fill evidential gaps by guessing. Do not proceed to a subsequent phase without satisfying its review requirements.

If direct repository access is unavailable, provide the changed files at their intended relative paths, with a brief installation/merge note. Do not claim to have updated the repository unless that has actually been done.

## 10. Starting point

The next operational task is **Phase 1: source reconnaissance**, not reconstruction of all twenty novels.

Initialise the research directory and progress record, investigate the source landscape, and recommend a practicable route into the pilot research. Resolve with the initiator any decision about relying on or seeking permission to incorporate specialist mapping data. At this point the data format is intentionally provisional and the artistic rendering choices remain open.
