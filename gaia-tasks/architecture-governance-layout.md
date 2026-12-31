# Governance diagram readability - layout-only proposal

Peter authorized this follow-up to merged PR #29 after opening the integrated QEA in Enterprise Architect on 31 December 2026. Preserve every existing model element, relationship, GUID, package, rule and trace. No mission reference, feed, release, rule or live workflow changes. Human merge only.

## Plan
- Benchmark the existing routes for intersections, shared segments and unrelated node penetration.
- Adopt a Modelverse layout profile: left-to-right BPMN happy path, horizontal lanes, orthogonal independent routes, explicit return channels and readable labels. Retain the reader's mental map across revisions.
- Explore hierarchical / orthogonal strategies described by Tom Sawyer, yFiles and Eclipse ELK; implement a reproducible local geometry-only method and measure alternatives.
- Synchronize diagram coordinates and bendpoints in the QEA, ArchiMate view exchange, BPMN/DMN diagram interchange, snapshot and simplified SVG previews (where present). Preserve canonical model JSON and all semantic records; leave historical baseline artifacts untouched.
- Verify every existing object, endpoint, decision rule and GUID, SQLite integrity and before/after geometry metrics. Do not claim native Enterprise Architect rendering until Peter has checked a copy and round-trip.
- Review question: do the independent orthogonal tracks and label placement improve the model in EA without changing any semantic content? No autonomous merge. Unsupported independent AXIOM review scope is a blocker, not approval.
