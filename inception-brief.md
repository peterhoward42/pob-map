# Mapping the voyages of Aubrey and Maturin

## Inception brief

### The founding idea

Patrick O'Brian's Aubrey–Maturin novels encompass an extraordinary geographical sweep. The idea behind this project is to bring that geography together in a single piece of cartographic artwork: a world map showing the journeys undertaken in the novels, with each journey identifiable by its book.

The original ambition is to make available a downloadable, print-quality PDF that readers might have printed and framed. A2 landscape (594 × 420 mm) is a useful initial target, although a vector-based document would allow the artwork to be printed at a variety of sizes without loss of sharpness.

The map should be attractive as a whole when viewed from across a room, while rewarding closer inspection by allowing readers to identify and follow individual journeys. It is intended as literary cartographic art rather than a navigational chart or an exhaustive historical reference.

### From artwork to a publishing capability

Rather than producing a single definitive map, the project could establish a reusable pipeline for generating maps from a common geographical dataset. Once the underlying methodology is established, many otherwise difficult design decisions can become configurable options.

These might include map projection (Mercator, Robinson, Equal Earth or others), the centring of the world map, colour palettes, line treatments, directional markers, typography, geographical labelling and the means by which tracks are associated with novels. Identification might use colours, numbered markers, a separate key, direct labelling or combinations of these.

A website could eventually expose these choices to readers, allowing them to preview and generate their own printable artwork. It could also allow readers to select individual novels or combinations of novels. The website is a possible development of the project, not a prerequisite for the initial work.

### Scope of the geographical reconstruction

The fundamental unit is the novel. Each novel is represented by one ordered geographical track, encompassing its successive voyages without requiring them to be separately identified. The direction of travel is essential; an unordered collection of visited places would not be sufficient.

The desired level of detail is broad geographical movement: departure ports, arrival ports, significant intermediate locations, passages through channels and straits, and movement around major land masses. The actual course sailed, precise navigation, naval engagements, encounters and other narrative events are outside the intended scope. Exceptionally significant deviations, such as being driven a great distance off course and subsequently returning, may be worth representing where readily established.

Continuity between successive novels need not be modelled. Each book is treated independently, even where its story continues a voyage begun in another book. Repeated visits to the same location within a novel should remain representable.

The track is a conceptual geographical reconstruction, not a claim to reproduce the ship's actual position throughout the story. Where the narrative leaves gaps, geographically plausible connecting points may be introduced. Any substantial discontinuity or unresolved gap should remain identifiable rather than being silently presented as established fact.

### Research and existing work

A considerable amount of relevant work has already been undertaken by O'Brian enthusiasts. In particular, Tom Horn's Patrick O'Brian Mapping Project and associated atlas appear to be highly relevant:

- [Patrick O'Brian Mapping Project](https://www.cannonade.net/index.php)
- [A Patrick O'Brian Atlas](https://www.cannonade.net/blog/a-patrick-obrian-atlas)
- *Harbors and High Seas*, Dean King's published geographical companion to the novels.

These are promising research leads identified in the inception discussion. Their underlying data, completeness, accessibility and licensing have not yet been investigated in detail.

It may be possible to reconstruct the broad tracks independently using plot summaries, discussions, geographical references and the novels themselves. Alternatively, permission might be sought to use or adapt existing geographical datasets. No assumption is made that existing curated data or cartographic artwork is freely reusable. The rights position of the source material and the intended public distribution should be considered before publication. The base-map data should likewise have suitable reuse permissions.

The project should complement rather than duplicate or appropriate the considerable work already undertaken by enthusiasts.

### The geographical data model

The first substantive technical objective is to establish a canonical, presentation-independent geographical dataset. At its simplest, each novel has an identifier, a title and an ordered array of waypoints, each with latitude and longitude and, where appropriate, a place name.

For example, the following is an illustrative fragment, not a validated reconstruction:

```json
{
  "novel": 1,
  "title": "Master and Commander",
  "waypoints": [
    { "name": "Port Mahon", "latitude": 39.89, "longitude": 4.27 },
    { "name": "Cagliari", "latitude": 39.21, "longitude": 9.11 }
  ]
}
```

Array order establishes direction. Coordinates should be independent of the eventual map projection. Unnamed intermediate waypoints should be possible.

Three additional concepts are worth investigating during the initial experiments:

- **Provenance:** the source or reasoning supporting a location or passage.
- **Certainty:** whether a location or passage is explicitly established, supported by secondary material, inferred or unresolved.
- **Waypoint role:** whether a point represents a narratively established location or is introduced to shape a plausible geographical connection.

These distinctions would support research, subsequent corrections and transparent treatment of uncertainty. Their precise representation is deliberately left open until tested against real examples. In particular, some uncertainty and provenance may belong to a connecting segment rather than an individual waypoint.

### The production pipeline

The proposed separation of concerns is:

1. **Research and data collection:** establish the ordered geographical movements for each novel.
2. **Canonical geographical dataset:** store those movements independently of any particular map or artistic treatment.
3. **Cartographic transformation:** project the coordinates and base-map geometry, handling longitude boundaries and other projection-specific issues.
4. **Visual composition:** apply configurable styling, track identification, direction markers, labels, keys and page layout.
5. **Rendering and publication:** generate screen previews, SVG artwork and print-ready vector PDFs from the same underlying data.

This separation allows geographical research to proceed independently of artistic experimentation. It also allows alternative data sources to be incorporated without fundamentally changing the rendering system.

The major visual challenge is likely to be the congestion of overlapping routes, particularly in frequently visited waters. Twenty distinct colours alone may not be sufficient to identify the novels reliably. The interaction between line treatments, markers, keys, typography and map projection should therefore be explored experimentally rather than settled in advance.

### Initial experiments

Before undertaking a comprehensive reconstruction, it would be useful to test the data model against a small number of contrasting novels. The following were suggested as candidates, subject to checking their actual geographical characteristics:

- *Master and Commander*, for dense regional Mediterranean movements.
- *HMS Surprise*, for long intercontinental passages.
- *The Far Side of the World*, for Pacific geography and potential longitude-boundary complications.

The initial renderings can be extremely crude. Their purpose is to establish whether the model can express the relevant geography, whether the projection and rendering pipeline behaves correctly, and whether the direction of travel remains intelligible.

Once the model is sufficiently mature, a systematic data collection exercise can establish an initial complete dataset for the twenty completed novels. Whether to include the unfinished twenty-first novel remains open. A development baseline can then be established, allowing the emphasis to shift towards cartographic and artistic experimentation.

No particular programming language, framework, mapping library or deployment architecture has yet been selected.

### A living geographical companion

The Patrick O'Brian Appreciation Society on Facebook is a natural potential audience and source of collective expertise. A longer-term possibility is that the website could become a living geographical companion to the novels, rather than merely a means of distributing artwork.

Readers might identify inaccuracies, propose corrections to particular sections of a track and provide supporting chapter references or reasoning. Other readers could discuss the proposals, with accepted changes incorporated into the canonical dataset by an appropriate maintainer or review process.

Subsequently generated maps and PDFs would automatically reflect the revised data. This implies that the dataset should be versionable, with previous states recoverable, even if community editing is not implemented initially.

The mechanics of submitting, discussing and accepting corrections are not yet decided. There is no need to build accounts, voting, moderation or other community infrastructure before demonstrating the basic capability.

### Relationship with the existing community

An important motivation is to offer a complementary technical capability to people who have already invested substantial time and personal commitment in the geographical study of the novels.

The intention is to develop the idea sufficiently to make its possibilities tangible, then approach relevant existing contributors, potentially including Tom Horn, before embarking on an independent public initiative. They might be interested in adopting the project, contributing their knowledge, supplying data with permission or shaping its future direction.

The initiator has no requirement for personal recognition or acknowledgement and would be happy to hand the work over. The objective is to make something enjoyable and useful for the community, without stepping on the toes of those who have already devoted years to the subject.

### Immediate next step

The project begins with a small geographical research and data-modelling exercise, followed by a rudimentary rendering prototype. The first milestone is not a polished poster or a public website, but a credible representation of several contrasting journeys and a demonstration that the same geographical data can support different cartographic presentations.

The larger artistic, publishing and community possibilities can then be explored on a sound technical foundation, without committing prematurely to any one of them.
