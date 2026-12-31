# Governance diagram readability - layout-only proposal

Peter authorized this follow-up to merged PR #29 after opening the integrated QEA in Enterprise Architect on 31 December 2026. Preserve every existing model element, relationship, GUID, package, rule and trace. No mission reference, feed, release, rule or live workflow changes. Human merge only.

## Result
- [Layout profile and research](../architecture/governance/layout-profile.md)
- [Process preview](../architecture/governance/process.svg); [QEA](../architecture/governance/modelverse.qea)
- [Per-view metrics](../architecture/governance/layout-metrics.json); [before/after geometry delta](../architecture/governance/layout-changes.json)
- 9 of 16 views updated. Seven retained because a candidate increased crossings or offered no meaningful improvement. The dense overview and views with a crossing regression retain old geometry.
- BPMN geometry: shared route length 286 -> 0 px; crossings 5 -> 4; bends 16 -> 15. Across the 16 views: shared length 286 -> 0 px, intersections 33 -> 32, non-orthogonal segments 550 -> 414, bends 410 -> 406, unrelated node penetrations 0 -> 0. Metrics are sampled from stored waypoint polylines, not native EA connector rendering. Crossing points at connector endpoints are not counted. Some legitimate crossings remain.
- Horizontal BPMN lanes, upper-left start, forward branches and separate correction/re-review return channels. Labels on their respective routes in preview and BPMN DI.
- Exact semantic comparison: all 97 elements, 149 connector records, 21 trace pairs, all schema and all non-geometry QEA records unchanged; all 16 diagram identities and memberships unchanged; XML canonical comparison with only diagram coordinates, bendpoints and DI labels removed identical. SQLite integrity and foreign-key checks passed; changed SVGs parse. The canonical architecture JSON, mission baseline, earlier historical diff and all original rules untouched.
- Native EA routing is not verified: custom per-diagram Path with intermediate points is written offline, no EA automation API round-trip test was performed. XML structural comparison does not imply full external XSD validation. Please open a copy in the target EA build, inspect labels, actual anchor positions, crossings and route persistence on save/reopen, then decide.

Current AXIOM protected review profiles do not cover pure model-geometry QEA/exchange updates. Do not dispatch an unrelated profile or report an independent PASS. No automated merge. Peter's explicit visual acceptance remains necessary.
