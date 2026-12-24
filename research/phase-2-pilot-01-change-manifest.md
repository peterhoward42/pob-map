# Phase 2 — second pilot delta manifest

**Date:** 24 December 2026  
**Baseline:** accepted pob-map-phase-2-pilot-03.zip. Public GitHub root main revision b195615deca84566431b2e4163d6dba9b767fc42 did not expose research/; no repo write.

| Status | Repository-relative path | Change |
|---|---|---|
| New | `research/novels/01-master-and-commander.json` | Second provisional data record. |
| New | `research/notes/01-master-and-commander.md` | Findings, verification targets, model weaknesses. |
| New | `research/phase-2-pilot-01-change-manifest.md` | This manifest. |
| Modified | `research/sources.json` | Register v0.3; book 01 sources/locators added. |
| Modified | `research/progress.md` | First pilot accepted, second checkpoint, next bounded task. |
| Modified | `research/unresolved-questions.md` | Book 01 findings and outstanding decisions. |

## Baseline check (SHA-256 of the three files being replaced)

Compare against these hashes before overwriting any local changes. If they differ, merge/review instead.

- `research/sources.json`: `4d93ac9e823b4351be58d73cf00b284db70f9e66f595e0144e70f9bfb9e9c583`
- `research/progress.md`: `9c516ce9426948d2137a798e6c861ffc641d7084f9be0afa156583405eea51be`
- `research/unresolved-questions.md`: `f5bd75337c0b682c31f2483ac6e34d3c0522f07d76b3e78cf08597e79d1ec600`

Unchanged, deliberately omitted: research/source-assessment.md, research/novels/03-hms-surprise.json and research/notes/03-hms-surprise.md. No deletes, no changes outside research/.

Validation: both novel JSON records parse; unique place and occurrence IDs, referential integrity, adjacent principal legs, source references, point ranges, candidate uncertainty and null shaping geometry checked. Chapter order checked for book 01; no claim of primary-route completeness. All twelve chapter commentaries read; no full primary text.

Installation: extract at repository root after comparing baseline hashes; archive contains only the six listed files. Retain privately pending clearance. Stop here for review; no book 10/Phase 3 work.
