# Modelverse diagram layout profile v1.0

Proposed after Peter's native EA review of PR #29, 31 December 2026. A layout is a presentation of model semantics, never a change to them.

## Strategy

Use three separate stages: rank and placement, obstacle-aware edge routing, and label placement. Preserve stable GUIDs, diagram identities, membership, connection source/target, guard conditions, lanes, decision rules and trace relations. Prefer an incremental adjustment to wholesale redraw. Preserve the existing reader's mental map and frozen model references.

**BPMN:** The OMG BPMN 2.0 Flow Object Connection Rules recommend a consistent horizontal or vertical direction and roughly perpendicular message flows, not a mandatory left-to-right orientation. Modelverse uses left-to-right sequence flow by default, starting upper left; horizontal responsibility lanes ordered from top to bottom by handoff, successful end toward the right/lower right. Keep the main flow on a clear horizontal progression. Alternatives branch vertically when appropriate, joining forward. Reserve clearly separated outer return channels for correction/review loops; do not convert loops into forward steps or alter default/conditional flow semantics. A lane change is not a message flow; separate pools and message flows obey BPMN semantics. Display labels beside their own branches, especially at gateways, without hiding arrowheads.

**ArchiMate:** use the view's purpose to decide direction (behavior/flow left-to-right; layered architecture top-down where meaningful; motivation/dependency toward the relevant outcome). Respect grouping and relationship type; avoid crossings of connectors with unrelated objects. A densely connected overview is an index, not a substitute for focused views. Do not remove members or relationships merely for aesthetics.

**DMN:** separate inputs and decisions into layers by dependency, with all dependencies directed toward their decision. Preserve information requirements and FIRST rule order. Use consistent orthogonal ports. Trace views group by modeling language or purpose while preserving all cross-language identities and endpoints.

## Routing and gate

1. Place by dependency ranks, constrained lanes/groups, stable ordering; use consistent spacing and a dedicated corridor when routes turn back.
2. Prefer horizontal/vertical segments; use individual attachment slots and separate parallel tracks. Never conceal two distinct connectors under one line. Avoid foreign node interiors; minimize crossings, then turns and excess length. Orthogonality alone is not a success criterion.
3. Allocate label rectangles separately from routes and nodes; keep reading direction and labels at the corresponding branch. Prefer a larger canvas or a focused view over microscopic text.
4. Score before/after geometry against unchanged semantic identities. Reject any candidate that increases crossings, shared segment length or node penetrations. For this pilot, keep an old view if no orthogonal candidate improves without regression. Record retained views, not a false zero-crossing claim.
5. Update the diagram-specific geometry consistently in QEA, ArchiMate view XML, BPMN/DMN diagram interchange, snapshot and corresponding simplified SVG. For native EA favor supported DiagramObject/DiagramLink APIs for production. Offline QEA changes are a candidate only: open in the target EA build, inspect endpoints/labels and save/reopen/round-trip before claiming native compatibility. Do not overwrite all route geometry merely by invoking EA auto-layout.

## Approaches evaluated

- [Tom Sawyer graph layout](https://www.tomsawyer.com/graph-layout): layered placement plus crossing minimization, orthogonal routing and separate labeling; useful commercial benchmark. Not licensed, integrated or executed.
- [Eclipse ELK layered overview](https://eclipse.dev/elk/blog/posts/2025/25-08-21-layered.html): phases and crossing minimization, explicit edge routing; strong open-source candidate for a future reusable pipeline. Not integrated or benchmarked against the QEA in this run.
- [yFiles hierarchical layout](https://docs.yworks.com/yfiles/doc/developers-guide/incremental_hierarchical_layouter.html): incremental hierarchy, groups, swimlanes and backloop routing. Commercial alternative, not executed.
- [OMG BPMN 2.0 connection rules](https://www.omg.org/spec/BPMN/2.0/PDF#page=72): choose consistent sequence-flow direction and consider message-flow orientation.
- [Sparx DiagramLink API](https://www.sparxsystems.com/enterprise_architect_user_guide/17.1/add-ins___scripting/diagramlinks.html): diagram-specific Path and LineStyle; native display requires validation.

The pilot used deterministic, obstacle-aware grid routing with candidate comparison and an explicitly routed BPMN process. No third-party SDK was installed. No claim that commercial engines were used. A future EA add-in can export a graph and port/group constraints, compute candidate geometry externally (ELK first), and apply only geometry via the EA automation API. Compare against hand-tuned and commercial candidates using the same measurements, and require native EA validation.
