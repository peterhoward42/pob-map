# HMS Surprise — first pilot research notes

24 December 2026 • Research protocol v0.1 • Provisional data model 0.1-pilot

**Status:** first independent research pass complete, not primary-verified or publication-cleared. This is a reviewable research record, not a definitive route or map.

## Reader-facing result

The broad geography is intelligible without reconstructing an invented sailing track. The sequence falls into five substantially different geographic episodes:

| Episode | Principal route (selected anchors only) | Reader-interest detail |
|---|---|---|
| Mediterranean | Off Toulon → French coast → Minorca → Port Mahon | Port Vendres actions; rescue from the Garden House in Mahon. |
| England | Portsmouth → London → Wolmer Cross → departure gap | Stephen's separate route via Bath and the farewell meeting. |
| Outbound ocean voyage | Equatorial Atlantic → St Paul's Rocks → Brazilian coast → Rio → southern Africa → Indian Ocean → Bombay | Storm-driven separation and return to the rocks; provisions and sloth; the severe southern passage. |
| Indian Ocean | Bombay → unidentified island toward the East Indies → China Fleet → French encounter → convoy rejoin and defence → Calcutta | Malabar Hill, Elephanta caves and the Dil episode; interrupted diplomatic mission and burial; Maidan. |
| Homeward voyage | Southern African passage (inferred) → St Helena bypass → Tenerife sighting → Madeira → at sea | Madeira is a call, not the final destination; the ending occurs aboard ship after Sophia's reunion with Jack. |

The arrows above denote order, not straight navigation lines. They deliberately compress the fuller data. The JSON holds 40 place identities (including unresolved positions), 32 principal occurrences, 31 connection records, five subsidiary tracks, 11 incidents and ten non-travel references. These counts are inventory counts, not assertions of 32 unique anachronistically precise waypoints.

The first complete pilot is successful at intercontinental scale. Regional detail is promising: the rescue geography, Brazilian calls and Indian scenes are separable. It remains impossible to judge completeness of quiet intervening calls or exact local movement without reading the primary novel.

## Evidence and method

1. Read the public chapter commentary for all eleven chapters in Press Gang (the exact chapter URLs are enumerated in the source register). Organised travel from the sequence of chapters, rather than extracting a pre-existing route.
2. Consulted the general synopsis (wiki-03), the book-03 portion of Michael Schuyler's *The Butcher's Bill*, and Don Seltzer's chronology. Used Schuyler selectively for incident and chapter locators; a quoted page locator is **not** a primary-text verification. Source dependencies have not been established for every claim.
3. The accessible public primary preview covers the opening scene, not the full voyage. All positively asserted narrative movement is therefore secondary-reported, with separate inference where appropriate. No protected novel text reproduced. Earlier reconnaissance also consulted Joshua Corey's book essay for context; it is not treated as a granular route source.
4. Geographic identification uses individual GeoNames records and a few separate place references (St Paul's Rocks study, UNESCO Elephanta listing, modern Maidan coordinates). Coordinates rounded to 0.01 degrees; these are anchor locations and **not nautical fixes**. For a city, the representative modern point can be some distance from the historical port. For an offshore occurrence, the point is the landmark being referred to, never the point at which the ship is asserted to have been. Credit: GeoNames contributors, CC BY (https://www.geonames.org/export/); specific feature IDs and links are in the JSON and source register. Other geographic references likewise retain source locators. No coastal polygon, nautical course or historical map geometry imported.
5. Explicitly did not consume routes from Horn's project or Dean King's atlas. A third-party literary-map result appeared during search; its route was not consulted or used. No sweeping claim of legal clearance or novel-level completeness is made.

## Decisions and uncertainties to inspect

| Issue | Treatment in this pilot | Primary-text follow-up |
|---|---|---|
| French coastal operations | Schuyler p. 39, novel ch. 2, distinguishes an initial unnamed signal station and Port Vendres. Both preserved despite latter being a coastal action rather than a confirmed harbour call. | Find name of first station, if given; test sequence. |
| Mahon rescue and return | Minorca rendezvous and Port Mahon entry separated; gunboat, not Lively, for Aubrey's rescue movement. Garden House retained as unlocated local incident. | Identify rendezvous, gunboat's return to Lively, and any actual Gibraltar call. |
| England | Portsmouth, London and Wolmer Cross are reported but coast-to-coach transitions are incomplete. Plymouth is a stated intention, not admitted as embarkation or actual call; even departure port remains unresolved. Opening and convalescence branches remain separate. | Locate Wolmer Cross and Mapes Court if identifiable; verify embarkation and whereabouts of the ship. |
| St Paul's Rocks | Two occurrences for the ship, with forced displacement between; Stephen's continuous island stay kept separate. General synopsis says 2 days; Schuyler p. 41 says several; Press Gang ch. 6 reports no exact duration; Corey's essay describes a longer spell. No exact duration assigned. | Confirm any explicit coordinates, duration and boat/ship movements. |
| Brazil | Ch. 6 separates initial provisioning from Rio. General synopsis also describes repair at initial stop. Location of that stop is not established; no named port guessed. | Determine whether named landfall and any other repair call are specified. |
| Cape and southern storm | Outbound cape passage explicit in commentary; storm relative order broad, not an exact track. 'Madagascar astern' supplies only a relative cue. Return Cape passage marked **inferred** on Seltzer's interpretation. | Check cape/latitude sequence, route relative to Madagascar, return calls and whether rounding is explicit in text. |
| Bombay | Selected Malabar Hill, Elephanta, bazaar and burning ghats. Real modern landmarks do not identify exact historical scene points. Mumbai gazetteer city reference does not coincide with old harbour. | Seek historic port and street-level identifications; verify local excursion order. |
| Turn-back | Mission headed toward Kampong and Sunda Strait but terminates at an unlocated island/bay. Do not place the burial on a named island from proximity alone. | Look for island, bay, soundings or bearings. |
| 89° E / Linois | Longitude is reported by commentary, no latitude. General synopsis distinguishes first contact away from fleet, rejoin and main defence. Represented in that order without coordinates; actual historical Pulo Aura not substituted. | Confirm exact fictional position, heading and movement order. |
| Destination after action | Schuyler printed p. 46 (9:329) says Bombay; Press Gang ch. 9 says Calcutta, followed by ch. 10 there, and synopsis also reports Calcutta. Retain Calcutta, explicitly disclose conflict; no speculative additional Bombay call. | Verify novel text ch. 9–10 and any intermediate calls. |
| Calcutta | Hooghly river setting and Maidan duel recorded at local scale, no invented river waypoint or duel point. | Verify harbour approach and exact place if named. |
| Closing voyage | St Helena explicitly bypassed, Tenerife sighted, Madeira visited, then Sophia joins at sea. Schuyler p. 47 includes an anomalous page locator for final reunion (11:237), so rely on chapter 11 order rather than that final page number. England is prospective or later remembered, not present-time landfall. | Check Madeira harbour, exact closing position and any intervening calls. |

## What the model is being asked to do

- **Place vs occurrence:** one place identity can appear more than once (St Paul's Rocks), while the principal sequence and a subsidiary stay describe different movement.
- **Legs vs geometry:** every consecutive pair has a leg; evidence may support order alone, an observed passage, or inference. Gap means a connection is not established at the desired detail. All shaping geometry is null. Drawing a line through all anchors would incorrectly imply crossings of land and certainty about ocean routing.
- **Branches:** some begin before the principal track has an established scene; some leave and rejoin within a single port call. Stored as ordered lists, not forced into a single track. Branch passage details remain deliberately unmodelled; Phase 3 should decide if leg structures should be shared.
- **Place vs narrative confidence:** locational certainty and evidence classification are different concepts. A precisely identifiable rock need not fix the ship; a richly described fictional scene need not have coordinates. Three partial coordinate constraints (equator, meridians) are explicit, not paired with an invented second coordinate.
- **Exclusions:** preserve reasons that prospective, bypassed, historical-analogue and recalled places are not landfalls. Bypasses and sightings can be significant sea occurrences, but not port calls.
- **Reader interest:** scale labels are editorial, not absolute cartographic zoom levels. The same record could support a high-level intercontinental structure and local annotations without pretending every incident warrants a separate line bend.
- **Stability:** IDs describe entities/events rather than ordinal positions. This is a pilot convention, not yet a formal schema. Coordinates and source references are separate. The provisional vocabulary includes a geographic-reference classification solely for modern place lookup, distinct from narrative attestation.

A diagnostic drawing has not been included: since exact sea fixes and reliable shaping geometry are absent, a line drawing would hide some of the most important evidence limitations. In Phase 3 the rendering convention should distinguish anchors, partial regions, offshore relations, uncertain legs and schematic paths.

## Validation performed

Parsed both JSON files; checked uniqueness of place, occurrence, branch, leg, incident and exclusion IDs; checked all place, branch-anchor and source references; verified each of the 31 legs joins exactly the consecutive principal occurrences; checked latitude/longitude ranges and that all 18 point records are feature-only anchors; checked no leg carries invented shaping geometry. Verified 20 novels remain in the inventory and the book-end occurrence is at sea. This is structural validation, not independent proof of the literary claims.

## Next steps

Review this first data structure and the level of reader-facing detail. Next bounded pilot: *Master and Commander*, with its dense coastal movements, small local features, repeated places and vessel changes. If the initiator wants a collaboration with Tom Horn, now is the first-pilot checkpoint agreed for considering that approach. Do not import any curated mapping without verified authority. Complete book 10 after book 01 and only then review/stabilise model and protocol (Phase 3).

Primary verification and publication rights remain open. Working files should be reviewed and kept private until the initiator has settled appropriate publication conditions.
