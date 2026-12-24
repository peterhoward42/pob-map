# Phase 1 — Source assessment

**Date:** 23 December 2026  
**Protocol:** research-plan.md v0.1  
**Status:** reconnaissance complete; proposed pilot strategy awaiting initiator review

## Recommendation

Proceed to a small independent pilot. Public narrative resources appear sufficient to build a **provisional broad track**, and to find a surprisingly useful selection of reader-significant local details and diversions. They do **not** establish that all movements in all twenty books can be recovered reliably without access to the novels.

Two discoveries change the economics of the project:

- Michael R. Schuyler's [*The Butcher's Bill*](https://www.patrickobrian.com/butchers%20bill.pdf) is a substantial, sequence-sensitive **non-cartographic** index to events throughout the series. It is particularly valuable for finding relevant chapters in the books.
- Tom Horn's [mapping project](https://www.cannonade.net/index.php) is much more comprehensive than a few sample maps, and his [combined world map](https://www.cannonade.net/blog/a-patrick-obrian-atlas) already addresses part of the founding ambition. A collaboration might ultimately be much more valuable than duplicating his fourteen years of work.

Recommend retaining the three proposed pilots, but beginning with *HMS Surprise*: it offers the strongest combination of independently written accounts, long-distance passages, named smaller features, and a consequential diversion. Use it to establish the research method, then test that method against the denser Mediterranean and less determinate Pacific cases.

No specialist tracks or waypoint datasets were extracted, traced or incorporated. No complete novels were read; public samples and selected reference passages were inspected. The observations below are small tests of source capability, **not pilot datasets or a finished itinerary**. Source identifiers resolve in [sources.json](sources.json).

## 1. Source landscape

| Priority | Source | What it is good for | Limits |
|---|---|---|---|
| 1 — primary where available | Authorized editions of O'Brian's novels | Sequence, actual vs intended travel, visits vs recollections, meaningful local detail | Full-text access has not been established in this environment. The public Perlego previews were inspected; they provide openings, not complete routes. |
| 2 — backbone | Wikipedia plot summaries (wiki-01 / wiki-03 / wiki-10) | Rapid survey of major destinations and broad sequence | Coverage varies markedly; editability, omitted passages and unverified dependencies. Verify novel boundaries and individual claims. |
| 2 — detail finder | Schuyler (schuyler-bill) | Incident context and chapter/page locators across the series | Curated for incidents and people, not voyages; recalls other books and historical events; all rights reserved. |
| 2 — chapter-level supplement | Press Gang (press-gang) | Close reading and narrative context, especially book 03 | Series coverage incomplete or unverified; date/edition and dependencies need checking. |
| 3 — corroboration | Corey (corey-03), Seltzer (gunroom-seltzer), SuperSummary (summary-super-01) | Reader salience, plot checks, historical context | Not a uniform geographic catalogue. Some content gated. Date inferences are not the same as plot order. |
| 4 — comparison only | Cannonade, King | Exceptional geography coverage; useful for later discrepancy checks and possible collaboration | No extraction permission established. A specialist's plotted line may include deductions. |
| 4 — targeted questions | Gunroom, Appreciation Society | Collective expertise, difficult names and chapter references | Require a specific, attributable response; don't treat community consensus as primary evidence. |

Bibliography: the [Norton release announcement](https://www.patrickobrian.com/pobebookrelease.pdf), p. 1, establishes the twenty-book order. The [Compendium list](https://www.patrickobrian.com/am_chrono.htm) supplies the UK/US title distinction for book 15 and identifies the unfinished novel. The publisher confirms that the series appeared in ebook form in 2011; this is an access lead, not evidence that this researcher can read all books digitally.

The three inspected HarperCollins samples (primary-01-sample, primary-03-sample, primary-10-sample) are identifiable editions with chapter-level locators. Perlego advertises subscription access and does not offer external ebook file downloads; a subscription should not be purchased on the assumption that it grants an AI session programmatic access or permission to process whole texts.

### The particularly useful discovery: Schuyler

The 2006 PDF has 286 pages, arranged by novel, with extensive reference tables. Its introduction explains the distinction between events in the current story and events related retrospectively; p. 8 explains the Norton paperback pagination. It has an index and entries on characters, illness, accidents, and other significant events. The examples below establish why it is worth consulting early in each novel's research.

Its scope is also its weakness: a quiet but important port call can be omitted; a prize sent separately to a port must not be confused with Aubrey's own visit. The referenced page is a pointer to the novel, **not** confirmation that we have read that page. Record observations from Schuyler as secondary-reported until directly checked. Use selected claims, not transcriptions of his series-wide index.

## 2. Pilot capability tests

The following are deliberately small observations drawn from narrative sources, rather than from map datasets. They show both what is recoverable and what remains uncertain.

| Pilot | Broad geographical evidence | Local/narrative detail test | What still needs resolving |
|---|---|---|---|
| 01 — *Master and Commander* | Opening at Mahon verified directly in the novel sample (primary-01-sample, ch. 1); wiki-01, Plot, gives early convoy/cruising context and the closing Gibraltar/Algeciras episode. | Schuyler, PDF p. 13, points to a significant action at Almoraira Bay (novel ch. 7, pp. 221–225). This is precisely the kind of reader-significant detail a generic summary omits. | Full sequence of convoys, Spanish/Italian coast visits, repeated returns to Mahon, and the distinction between the ship's own track and that of its prizes. Confirm historical place identification separately. |
| 03 — *HMS Surprise* | wiki-03, Plot summary, distinguishes Mediterranean service in Lively from the subsequent eastward voyage in Surprise and reports Brazil, passage round southern Africa, India and the Atlantic homeward passage. | Press Gang, ch. 5, describes the visit to St Paul's Rocks and associated storm; Schuyler, PDF p. 41, provides novel ch. 5–6 locators for the same incident. Corey discusses it as memorable. | Exact Brazilian repair stop, East Indies turn-back and subsequent movement, ports actually called at versus bypassed, final observed position rather than extrapolating to home. |
| 10 — *The Far Side of the World* | Primary sample ch. 1 establishes Gibraltar as the current setting. wiki-10, Plot summary, provides Brazil, the Horn, Chilean waters and Galápagos as broad geographic evidence. | Schuyler, PDF pp. 129–130, references the Penedo repair and grounding at ch. 4:154 and ch. 5:167. His pp. 130–131 also identify the Diego Ramirez episode at ch. 6:209–212, a detail worth checking. | Last part of the Pacific pursuit: what was reached, where the boat separation occurred, whether the wreck island is identifiable, and where the book actually ends. Do not supply an invented island or infer arrival in the Marquesas just from destination language. |

### What the tests reveal about evidence quality

- **Narrative order vs geography:** primary-10-sample opens with references to Zambra Bay, Malta and other places already associated with preceding events. Do not import those travels from the previous novel simply because they appear in book 10. Likewise, the Press Gang ch. 5 commentary identifies a transition between a scene in Bombay and the ship still in the Atlantic; a place name or even a scene is not necessarily the ship's location.
- **A leg is not a port call:** Press Gang ch. 11 says St Helena was bypassed on the return from India and distinguishes sighting Tenerife from reaching Madeira. Record these roles separately. Seltzer's HMS Surprise section differentiates rounding the Cape from stopping at Cape Town.
- **Agreement and disagreement:** independent-looking accounts of the rocks episode agree that Maturin was left behind during a storm, but are not consistent about the duration before rescue. For this project the diversion and separation matter more than its duration. Preserve the discrepancy if it affects reconstruction; verify in the novel. Do not assume sources are independent merely because different websites host them.
- **Historical analogue is not fictional fact:** Seltzer explicitly contrasts real historical chronology with the novels, acknowledges distortions and groups the long sequence of later books into an extended period. Never substitute a historical ship's real route for a fictional ship's voyage.
- **Title collisions and bad summaries:** BookRags' page labelled *The Far Side of the World* describes the return to England and the later anti-slavery commission of *The Commodore*. This contradicts the primary excerpt and other accounts of book 10. Its linked chapter-one sample is also inconsistent. Reject the guide for book 10 rather than trying to reconcile it. The 2003 film likewise combines material and is excluded as novel evidence.

The first pilot tests are therefore encouraging, especially for a conceptual world-map backbone, but completeness must be demonstrated rather than assumed. Master and Commander's broad summary is particularly thin about local and repeated passages. For chapter-specific gaps, return to lawful primary access or a reader's specific, verifiable chapter reference.

### The longitude boundary

Keep book 10 for Pacific geography, rounded-Horn passage and uncertain offshore location. Its sampled narrative establishes an east-to-west Pacific movement but **does not demonstrate an antimeridian crossing**; the Marquesas are in the eastern Pacific. Do not manufacture a crossing as a modelling test.

Book 15 (*Clarissa Oakes*, US *The Truelove*) is a promising genuine candidate for later longitude-boundary validation: wiki-15 reports movement from the Sydney area to Annamooka in Tonga and onward to fictional Moahu. The crossing still needs narrative verification, actual route direction and geography. If the three pilots do not exhibit a verified crossing, use a clearly labelled synthetic seam-crossing leg during Phase 3, or add a tightly scoped book-15 case by agreement. A synthetic fixture must never become literary evidence.

## 3. Identifying places independently of the narrative

Recommended order:

1. **GeoNames** (geo-geonames) for ports, settlements and alternative names. It reports WGS 84 and CC BY data, with attribution required. Record the feature ID and type, not just coordinates.
2. **Marine Regions** (geo-marine-regions) for water features, areas and spatial extent. It supplies persistent marine feature identifiers, and its published terms specify CC BY for its products, with requests about sharing and attribution.
3. **Local heritage authorities and date-appropriate charts** for ambiguous historic identities; record the individual work and its terms. No historic chart was consulted in this reconnaissance. The Rumsey collection is a lead, not clearance.
4. **Natural Earth** (geo-natural-earth) for general coastline and a future world-map diagnostic. The publisher states its raster and vector data are public domain. Its scale is unsuitable for precise local navigation; no data was imported.

A practical test exposed why a geocoding result cannot stand alone: two GeoNames records called Penedo are in Amazonas and Bahia (IDs 12960883 and 3392353), neither identified as the historic Alagoas town. [IPHAN's Penedo (AL) page](https://www.gov.br/iphan/pt-br/patrimonio-cultural/patrimonio-material/bens-tombados/conjuntos-urbanos-tombados-cidades-historicas/nordeste/penedo-al) independently identifies a historic town beside the São Francisco River. This makes Alagoas a strong candidate to resolve with the text in book 10, but does not locate the shipyard or attest the fictional ship's visit. No coordinates are asserted here.

A model should represent a bay, sea or island group at its own scale, and represent an unresolved offshore incident as uncertain rather than substituting a named modern point.

## 4. Existing geographical work and rights

**Horn:** the index lists all twenty finished novels and the unfinished twenty-first, with three separate tracks for *The Mauritius Command*. The statistics page reports completion in April 2020, 6,514 book pages analysed and 14,710 plotted points. The world-map post explains that track breaks represent missing location information. These are the author's own descriptions, not an independent audit of the data. The individual pilot map pages serve JavaScript-based interactive maps; page shells were retrieved, but visual layers, map popups and coordinate payloads were not examined in detail. The site credits copyright to Horn and separately credits material from the novels to their publishers. No open license, raw route-data export grant, or permission for republication was established.

**King:** the third edition of *Harbors and High Seas* covers all twenty completed books (Holt Paperbacks, 2000, ISBN 9780805066142). The publisher's description and the public ebook preview show per-book treatment and geographic entries. King's second-edition preface explicitly acknowledges conjectural fictional-place placements and contradictory narrative cues. The complete book and its maps were not read. This is a strong targeted reference and comparison candidate, not a primary text.

**Permissions:** the register records known published terms and unknowns, not legal advice or a blanket permission judgment. The novels remain copyrighted, even where previews are readable. A secondary summary's license does not clear underlying literary rights, and access to a published atlas does not authorize its extraction. Wikipedia's general text license is CC BY-SA 4.0 (often also GFDL); record source URLs, relevant revision IDs on future use, and comply with applicable attribution and share-alike obligations for any reused expressive text. Avoid copying passages or map shapes. Individual place observations should be expressed minimally and independently, with source locators; systematic adaptation or a public literary dataset merits explicit rights review. Do not place permission-sensitive working material in the public repository.

The best path is to keep the first pilot independent of specialist route geometry, then show the small demonstrator to Horn before committing to full independent collection. Ask if he is interested in a presentation pipeline and whether he could license or supply a clean dataset without third-party excerpts, specifying permitted uses, provenance, uncertainty fields and attribution. Horn's Atlas derives from his mapping project, so the two cannot be counted as independent sources. No contact has been initiated.

## 5. Proposed working strategy and Phase 1 exit

1. Obtain or confirm a lawful way for the researcher to access the relevant novel text, especially selected chapters. If unavailable for the first pass, use public narrative accounts provisionally and leave targeted primary verification requests.
2. In the next session, research book 03 only: begin with broad sequence from independent narrative sources, then seek reader-significant local places and diversions using Press Gang and Schuyler as finding aids. Log book, chapter, page/edition, specific assertion and source classification. Preserve contradictions and actual/intended/mentioned distinctions.
3. Geolocate named features through the location sources above, recording identity confidence and location precision separately. Do not infer a precise sea track; any intermediate drawing positions must be separately labelled illustrative.
4. Deliver one provisional book JSON and companion notes, update the register/progress/questions, and assess whether time and source limitations warrant revising the approach. Then tackle books 01 and 10. Review all pilots before Phase 3.
5. No consultation of Horn's or King's route geometry for reconstruction unless and until the initiator authorizes a separate comparison step; no appropriation or public dataset release on the strength of this reconnaissance.

**Exit judgement:** Phase 1 has produced a practical starting strategy and an evidence-based source assessment. Independent reconstruction is plausible for a useful broad track and selected details, not proven for exhaustive local detail. Phase 2 is ready for review/authorization; full primary access, specialist-data permissions and eventual publication rights remain open. See [unresolved-questions.md](unresolved-questions.md).
