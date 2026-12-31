# Review and release | Model comparison

[Architecture Log](../../gaia-tasks/architecture-governance-traceability.md) · [ArchiMate exchange](model.xml) · [BPMN 2.0](review.bpmn) · [DMN 1.3](release.dmn) · [Enterprise Architect](modelverse.qea) · [Trace matrix](matrix.md)

AI-generated design study, 31 December 2026. Human merge only. No operational configuration is included.

## Layout-only refinement after PR #29

See [layout profile](layout-profile.md), [measured comparison](layout-metrics.json), [layout-only geometry delta](layout-changes.json) and [approval task](../../gaia-tasks/architecture-governance-layout.md). The earlier semantic comparison against the 25 December base below (including changes.json and all-before.svg) is historical evidence of PR #29; it is not regenerated or reinterpreted as a new semantic change. The new snapshot contains the currently proposed diagram geometry. No canonical model, mission, rule, relationship, GUID or cross-language trace was changed.

## What changed (PR #29 historical semantic comparison)

Base [eec6fa1](https://github.com/plieber/modelverse-gaia-log/tree/eec6fa14219705f270e869216ea56e7d1f345468) uses the accepted 25 December architecture. Its model blob is identical to the [frozen Mission 001 reference](../../missions/mission-001-execution-baseline.json). That reference remains fixed. No change to a mission, journal feed, live workflow or publication target is part of this proposal.

| Semantic scope | Before | Proposed | Change |
|---|---:|---:|---|
| ArchiMate concepts | 38 | 63 | 25 added |
| ArchiMate relations | 55 | 94 | 39 added |
| BPMN process, lanes and flow nodes | 0 | 23 | 1 process, 3 lanes, 19 nodes |
| BPMN sequence flows | 0 | 23 | 23 added |
| DMN input data and decisions | 0 | 11 | 9 inputs and 2 decisions |
| Information requirements | 0 | 10 | 10 added |
| Cross-language traces | 0 | 21 | 21 added |
| Total non-package objects / connectors | 38 / 55 | 97 / 149 | 59 / 94 added |

No prior semantic object or relationship was removed, renamed, moved or modified. The architecture revision advances to 31 December. The comparison uses the same layout algorithm on both versions. It compares reconstructed diagrams, independent of any previous website screenshot.

| Diagram | Before | Proposed |
|---|---|---|
| Derived overview | [38 elements](all-before.svg) | [63 elements](all.svg) |
| Role assignments and handoffs | Absent | [Lifecycle](gov-lifecycle.svg) |
| Information dependencies | Absent | [Records](gov-records.svg) |
| Application support | Absent | [Services](gov-support.svg) |
| Process requirements | Absent | [Controls](gov-controls.svg) |
| Process | Absent | [BPMN](process.svg) |
| Required decisions | Absent | [DMN](rules.svg) |
| Cross-language dependencies | Absent | [Traces](trace.svg) |

All eight existing explicit views retain their membership and calculated geometry. Seven new diagrams bring the total including the derived overview to 16. The overview gains members and reroutes links. The SVGs are simplified reading views. For notation, access direction and relationship types consult the exchange files.

## Reproduce the comparison

1. Read [baseline](baseline.json) and [proposal](snapshot.json). Each contains three maps. Join elements and relationships by stable key and confirm their EA GUIDs. Compare the union of keys, classifying left only as removed, right only as added and common records by changed field. Use the same rule for diagrams. See [field changes](changes.json).
2. For semantic objects compare name, type, notes, properties, package and endpoints including trace direction. Package 2 holds ArchiMate, 3 BPMN, 4 DMN and 5 trace views. For decisions compare ordered rule rows in the notes. Preserve row order because the hit policy is FIRST. Compare rule inputs and decision dependencies. Ignore creation times, serialization order and local database row numbers.
3. For each diagram compare node membership, rectangle in pixels from the top left, connector membership, ordered route points, appearance class and lanes. A moved shape with unchanged model data is a layout change. Keep diagram title and description separate. The overview was laid out with Graphviz dot 2.42.4, left to right, rank spacing 0.95 and node spacing 0.58. Use the stored coordinates for exact comparison.
4. Escalate concurrent edits of the same field, changed endpoints, removal of referenced objects, ID collisions, changed rule order and conflicting reroutes. No competing model branch is assumed. These two-way snapshots cannot detect all concurrent edits, compare every EA-specific style, reconcile identities automatically or perform a three-way merge. No LemonTree run took place. Keep GUIDs and Git history to permit a later native model comparison.

## Decision contract

[Decision view](rules.svg) · [17 test records](cases.json)

Each record refers to one proposal. ReviewAction decides whether to seek a current verdict, correct the same proposal, consider a release, register a preference dispute or escalate. ReleaseAuthority consumes that result. Both tables use FIRST, evaluated from the top. Review and correction loop back before the release step. A blocked or escalated result permits investigation, never immediate release.

| Input | Meaning |
|---|---|
| Supported | Trusted review coverage for the entire change |
| Current | Verified independent review on both current versions |
| Verdict | pass, change, preference or hold |
| CanCorrect | Fresh concrete, unused request in scope with no human conflict |
| Rounds | 0, 1 or 2 already used, including earlier requests still counted after dismissal |
| Mandatory | All mandatory checks pass, including evidence and rights |
| Reserved | Human reservation or unresolved human intervention |
| Delegated | Eligible content AND explicit activation AND Vienna local date in the inclusive interval stated in the log |
| ProvenPair | Two independently evidenced direct corrections and valid alternatives |

Validate types and bounds first. Reject missing or ambiguous evidence. A hold, comment or superseded verdict cannot authorize a correction. For a changed base or head set Current to false. Check all conditions again directly before taking action. The decision model consumes these assertions. It does not authenticate users, read a clock or execute a merge.

## Integrated model and restoration

The [JSON model](../../gaia-architecture.json) owns ArchiMate semantics. The BPMN and DMN files own their respective flow and rule definitions. [Trace records](trace.json) mirror the integrated dependency endpoints and GUIDs. The QEA contains the cross-language connectors. Keep them synchronized in one proposal and resolve disagreements before acceptance.

A copy of an existing Modelverse Enterprise Architect QEA supplied the schema and reference dictionaries. The working copy was cleared of prior project instances and populated offline. The original source was left intact. The exchange IDs follow the existing UUIDv5 URL namespace convention under https://modelverse.space/gaia/architecture/v0.1/ with element-, rel- and view- prefixes. The 13 matching objects, 11 connectors and three diagrams retain their earlier EA GUIDs. For new items use UUIDv5 in the URL namespace under https://modelverse.space/architecture/governance/ with object/, connector/ or diagram/ and the stable key. Never regenerate a matching identity on import.

1. Open a copy of the supplied QEA in Enterprise Architect. Enable ArchiMate 3, BPMN 2.0 and DMN technologies. Check the four packages and inspect the process child diagram, both decisions and the trace view. The DMN tables are included as ordered notes and XML memo tags. Native decision editor binding and simulation have not been verified.
2. To reconstruct, start with a clean native EA project. Import the ArchiMate, BPMN and DMN files into separate packages using the installed importers. Where an importer is unavailable, create the keyed objects, types, attributes, flows and ordered decision rows from the exchange and snapshot. Resolve each exchange ID to its alias, record the corresponding GUID and reconcile any regenerated IDs against the supplied QEA before comparing.
3. Create one directed UML Dependency with stereotype trace for every row of trace.json. Set the client to sourceGuid and supplier to targetGuid. Use the row meaning as the name. Restore the diagram memberships and geometry from the snapshot. Do not duplicate imported objects.
4. In the traceability window, follow proposalCycle to gov-cycle, route to ReviewAction and authority to ReleaseAuthority. Compare all 21 source and target pairs, save a copy, reopen it and re-export each notation. Repeat the checks below. Record the EA build and differences before claiming native compatibility.

## Evidence and limits

- The ArchiMate 3.2 relationship catalogue accepted all 94 triples. Original arrays are intact prefixes. The XML passed the locally available Open Group ArchiMate 3.x diagram schema (version 3.1). This is separate from semantic validation.
- The BPMN and DMN files passed the BPMN20 and DMN13 schemas from [bpmn-moddle](https://github.com/bpmn-io/bpmn-moddle/tree/main/resources/bpmn/xsd) and [dmn-moddle](https://github.com/bpmn-io/dmn-moddle/tree/main/resources/dmn/xsd). All process nodes are reachable and have a route to an end. The BPMN is descriptive, not executable.
- A limited interpreter read the emitted tables, checked 17 expected outcomes and exercised 1,536 combinations for correction limits and delegated release safeguards. Date and activation are precomputed inputs. This is not a full FEEL runtime test.
- SQLite integrity and foreign-key checks passed. All 97 aliases and GUIDs, 149 connector endpoint pairs, 21 trace pairs and 16 diagram object sets were checked against generated data. Two consecutive local builds returned the same file hashes.
- Pending independent model review, native EA opening, visual inspection, rule editor verification and round-trip testing. No website rendering, external publication or production action is asserted.
