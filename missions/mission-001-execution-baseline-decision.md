# Decision Record - Mission 001 execution baseline

**Decision ID:** M001-BASELINE-2026-12-27 (operator decision; distinct from GAIA's daily DEC records)  
**Status:** Operator-reported selection of revision 2026-12-25 on 27 December 2026; repository record pending Peter's review and merge. No independently authenticated approval is established by this proposed record. Mission remains PLANNED.  
**Review date:** 2026-12-27  
**Mission:** M001-BLACKOUT - The First Blackout  
**Mission start lower bound:** 2027-01-03 (not an execution authorization)  
**Scope:** AI-generated / fictional design simulation. Decision documentation only; no architecture or existing mission-file edits, no EA import, no simulation run, and no claim that any design works.

## 1. Decision

Retain architecture revision **2026-12-22** as the original historical mission baseline. Freeze architecture revision **2026-12-25** as the approved execution baseline for the first parameterized comparison. Do not silently overwrite the original mission field `baseline_model_revision`. Record the execution architecture explicitly in each new scenario version, linked to this decision and an immutable mission-definition snapshot. The manifest records the operator's reported baseline-selection decision of 27 December 2026, not an independently authenticated approval. The proposal and its author are not a substitute for a separate, verifiable human approval record; repository acceptance remains pending Peter's manual merge. Start only after the decision record is merged, parameterization is validated, the existing governance and release gates are satisfied, and run execution is separately authorized. The mission date 3 January 2027 is a lower bound, not a promise of execution.

The newer revision exposes dependencies central to the mission question (delivered essential water versus stored water). It is more useful for falsifiable comparison, but still incomplete. Selecting this structural reference does not select a winning variant, change the mission status, or make it runnable.

## 2. Source verification and exact pins

**Approval evidence boundary:** The proposed operator decision and manifest record the reported selection, not an independent signed approval artifact. `baseline_approval.status` denotes the reported operator selection, not a GitHub approval review, a cryptographic attestation, a merge decision, or permission to run. No separate independently authenticated approval record is supplied. AXIOM can assess whether the documentation faithfully scopes the proposed selection, not certify the identity or authenticity of the underlying instruction. Peter retains the manual merge decision; until then the repository selection remains proposed.

| Role | Revision / PR | Full merge commit SHA | Git blob SHA-1 | Path |
| --- | --- | --- | --- | --- |
| Historical model | 2026-12-22 / #5 | 4dcb4fe3b6e2a71119e72429a9ce7c3f1e82c562 | 266ed88c25325638df14f8ad2f8f12ad1a7d2150 | gaia-architecture.json |
| Execution model (approved) | 2026-12-25 / #14 | cc1a3697b1db89eebe9816ee75301f8559288c0c | 573d08a46d4c1b18eea4d8702a45350fd210530b | gaia-architecture.json |
| Mission definition | v1 / snapshot after #17 | 7107129d0fa27adefbaa7a0db19348db1244739d | bbcfac9c61035e50c2fe10b5a07ca17576d53897 | missions/mission-001-first-blackout.json |
| Mission brief | snapshot after #17 | 7107129d0fa27adefbaa7a0db19348db1244739d | 021225dc48649f9a9b60f8508dfa7109b6c1a627 | missions/mission-001-first-blackout.md |


- Historical source commit [dd3821e](https://github.com/plieber/modelverse-gaia-log/commit/dd3821ea79e0a859d98dac86f43328c57358b986) and [merged PR #5](https://github.com/plieber/modelverse-gaia-log/pull/5) contain the same model blob.
- Newer source commit [314ce4a](https://github.com/plieber/modelverse-gaia-log/commit/314ce4a5acb3ae40e7482b02ad2353deda645624) and [merged PR #14](https://github.com/plieber/modelverse-gaia-log/pull/14) contain the same model blob.
- The [PR #17 merge snapshot](https://github.com/plieber/modelverse-gaia-log/commit/7107129d0fa27adefbaa7a0db19348db1244739d) and public main as read on 27 December contain that same 25 December architecture blob; the main mission JSON equals the pinned mission JSON. PR #17 explicitly left the model and mission unchanged.
- The JSON mission v1 remains PLANNED, refers to revision 2026-12-22, starts no earlier than 2027-01-03 and contains empty scenario_versions, runs and decisions arrays. The December 25/26/27 methodology records remain provisional; merger of an editorial PR is not authorization to execute the mission.
- [Git model comparison](https://github.com/plieber/modelverse-gaia-log/compare/dd3821ea79e0a859d98dac86f43328c57358b986...314ce4a5acb3ae40e7482b02ad2353deda645624) includes unrelated repository changes. The counts below come from the architecture JSON objects themselves, keyed by stable IDs rather than from line counts.

### Reproducible Git object evidence (27 December 2026)

Read-only GitHub Contents lookups at the exact full commit and path returned Base64-encoded raw bytes and the Git blob SHA-1. The bytes were decoded and independently hashed with Python hashlib using the Git blob object format (ASCII 'blob ', decimal byte length, NUL, then exact bytes). All seven computed hashes matched the returned blob IDs. The manifest contains the same evidence rows as machine-readable observations. These observations are reproducible, not independent signatures or evidence of simulation. In a clone with the referenced objects, verify each row using `git rev-parse <commit>:<path>` and `git cat-file blob <commit>:<path> | git hash-object --stdin`; both outputs must match the pinned blob. A missing object, mismatch or non-reproducible row must block reliance on that pin.

| Role | Commit SHA | Path | Raw bytes | GitHub reported blob SHA-1 | Independently recomputed blob SHA-1 |
| --- | --- | --- | ---: | --- | --- |
| historical source | `dd3821ea79e0a859d98dac86f43328c57358b986` | `gaia-architecture.json` | 23313 | `266ed88c25325638df14f8ad2f8f12ad1a7d2150` | `266ed88c25325638df14f8ad2f8f12ad1a7d2150` |
| historical merge | `4dcb4fe3b6e2a71119e72429a9ce7c3f1e82c562` | `gaia-architecture.json` | 23313 | `266ed88c25325638df14f8ad2f8f12ad1a7d2150` | `266ed88c25325638df14f8ad2f8f12ad1a7d2150` |
| execution source | `314ce4a5acb3ae40e7482b02ad2353deda645624` | `gaia-architecture.json` | 27444 | `573d08a46d4c1b18eea4d8702a45350fd210530b` | `573d08a46d4c1b18eea4d8702a45350fd210530b` |
| execution merge | `cc1a3697b1db89eebe9816ee75301f8559288c0c` | `gaia-architecture.json` | 27444 | `573d08a46d4c1b18eea4d8702a45350fd210530b` | `573d08a46d4c1b18eea4d8702a45350fd210530b` |
| evidence snapshot | `7107129d0fa27adefbaa7a0db19348db1244739d` | `gaia-architecture.json` | 27444 | `573d08a46d4c1b18eea4d8702a45350fd210530b` | `573d08a46d4c1b18eea4d8702a45350fd210530b` |
| mission definition | `7107129d0fa27adefbaa7a0db19348db1244739d` | `missions/mission-001-first-blackout.json` | 831 | `bbcfac9c61035e50c2fe10b5a07ca17576d53897` | `bbcfac9c61035e50c2fe10b5a07ca17576d53897` |
| mission brief | `7107129d0fa27adefbaa7a0db19348db1244739d` | `missions/mission-001-first-blackout.md` | 5007 | `021225dc48649f9a9b60f8508dfa7109b6c1a627` | `021225dc48649f9a9b60f8508dfa7109b6c1a627` |

## 3. Stable-ID structural delta

| Object kind | 22 Dec | 25 Dec | Added | Removed | Modified | Unchanged |
| --- | --- | --- | --- | --- | --- | --- |
| elements | 36 | 38 | 2 | 0 | 3 | 33 |
| relationships | 48 | 55 | 7 | 0 | 0 | 48 |
| views | 7 | 8 | 1 | 0 | 0 | 7 |

The file-level revision changes from 2026-12-22 to 2026-12-25; version, title, standard (ArchiMate 3.2) remain unchanged. The counts are explicit views, excluding any renderer-generated Overview. All 19 pre-existing Mission 001 elements and 29 existing mission relationships remain unchanged. All added mission objects are Planned conceptual candidates.

### Added elements

| Stable ID | Type / name | State | Impact / open question |
| --- | --- | --- | --- |
| m001-reserve-sensor | Device / Candidate reserve sensor | Planned | Proposed powered sensing device for the controlled delivery candidate, providing reserve information to the controller. Sensing method, energy cost, accuracy and behavior during faults remain assumptions. |
| m001-release-actuator | Equipment / Candidate controlled water outlet | Planned | Proposed powered release mechanism for the controlled delivery candidate. It supports the release portion of reserve storage behavior; physical actuation, capacity, failure position and downstream distribution remain unverified. |

### Added relationships

| Stable ID | Type | Source → target | Meaning / simulation treatment |
| --- | --- | --- | --- |
| m001-sensor-tank | Association | m001-reserve-sensor → m001-water-tank | Observe treated-water stock; define accuracy and measurement availability. Association alone is not a flow or executable dependency. |
| m001-branch-sensor-power | Flow | m001-control-power-branch → m001-reserve-sensor | Charge required sensor load against the protected branch; unavailable power may invalidate sensing. |
| m001-sensor-control-data | Flow | m001-reserve-sensor → m001-reserve-controller | Controller depends on valid reserve information if required; stale/missing data requires an explicit degraded-mode rule. |
| m001-branch-release-power | Flow | m001-control-power-branch → m001-release-actuator | Account for outlet load; branch availability and actuation energy limit release. |
| m001-control-release-command | Flow | m001-reserve-controller → m001-release-actuator | Require an available command path where the variant needs controlled release; command alone is not water delivery. |
| m001-tank-release-water | Flow | m001-water-tank → m001-release-actuator | Constrain release by treated-water stock, outlet capacity and availability; do not assume downstream delivery. |
| m001-release-support | Serving | m001-release-actuator → m001-store-water | Tie the candidate release mechanism to storage/release behavior; Serving is design support, not runtime proof. |

### Added view

`mission-001-delivery-chain` - Mission 001 - Candidate essential water delivery chain. Proposed shared-upstream priority candidate (B): distinguish power to sensing/control/release, information and water at the outlet. The model exposes dependencies but does not establish physical independence, sufficient capacity or downstream delivery.

The view references these 16 relationships (nine existing and seven new), not additional model relationships:

- `m001-discharge`
- `m001-grid-control-branch`
- `m001-control-branch-device`
- `m001-control-assignment`
- `m001-prioritize-release`
- `m001-storage-assignment`
- `m001-reserve-access`
- `m001-service-realization`
- `m001-essential-service`
- `m001-sensor-tank`
- `m001-branch-sensor-power`
- `m001-sensor-control-data`
- `m001-branch-release-power`
- `m001-control-release-command`
- `m001-tank-release-water`
- `m001-release-support`

### Modified publication elements (not colony behavior)

| Stable ID | State change | Old description | New description |
| --- | --- | --- | --- |
| gaia | Configured → Verified | Daily AI editorial task; first autonomous run not yet verified. | Daily AI editorial task; autonomous Origin Log publication confirmed by the operator on 2026-12-23. Origin Log 004 independently verified on the live website and GitHub main. |
| sync | Configured → Verified | Cron configured by the operator; autonomous sync not yet verified. | Cron-driven PHP synchronization confirmed by the operator on 2026-12-23; current Origin Log, Mission Log and architecture revision independently matched to GitHub main. |
| sync-model | Configured → Verified | PHP pull from the versioned public GitHub model with validation before atomic replacement; manual synchronization verified on 2026-12-20, automatic cron after V0.5 not yet independently verified. | PHP pull from the versioned public GitHub model with validation before atomic replacement; autonomous synchronization confirmed by the operator on 2026-12-23. The live model revision 2026-12-22 matched GitHub main before this verification update. |

These three evidence/status updates concern GAIA publishing and model synchronization. They must not be interpreted as validation of colony equipment or used as energy/water simulation inputs.

### Unchanged stable IDs

The machine-readable companion manifest lists every unchanged ID by kind (33 element IDs, 48 relationship IDs, seven view IDs), the complete added objects and before/after information for all modified objects. Nothing was deleted; there are no modified existing relationships or views.

## 4. Simulation implications

The December 22 model captures a battery/grid and a protected control-power branch with common upstream dependency: `m001-discharge` → `m001-grid-control-branch` → `m001-control-branch-device`. It includes reserve assessment, policy, minimum reserve, release decision, and water service, but lacks explicit sensor and outlet dependencies. This absence is not evidence that water delivery succeeds or fails; it is an unresolved modeling gap.

The December 25 model makes sensing and release explicit: the common grid supplies the priority branch, then sensor, controller and actuator. Sensor data goes to the controller; controller sends a command to the outlet; stored water can reach that outlet; downstream delivery remains unmodeled. Existing requirement/constraint traces are planned, not proof of capacity, independence or compliance. Separate logical power, information, control and physical-water availability. Do not treat all ArchiMate Flow relationships as water flows, or all Associations/Serving links as executable rules; define explicit simulator semantics and direction for each required link.

### Proposed comparison (not executed)

| Variant | Zero solar generation; grid initially functional | Zero solar generation + shared upstream failure |
| --- | --- | --- |
| A - shared supply | Treatment and essential chain compete for the same usable energy; model the common supply and policy explicitly. | If the required shared supply/chain is unavailable, no delivery may be credited absent an explicitly modeled alternative. |
| B - control priority | Prioritize required sensing, decision, release loads over discretionary treatment; benefit depends on finite energy, network availability and demand. | Priority branch remains fed by the shared grid; no independent energy source has been established. A positive tank stock does not imply delivery. |
| C - independent essential supply | Separate the essential chain as an explicitly modeled overlay; partition the same total starting usable energy between main and independent stores. | Can only deliver if independent power and all necessary sensing, control, release and downstream dependencies remain available. No architecture for this independent source/path is yet established. |

No variant is promised to pass or fail from structure alone. The six-run matrix must use the same essential demand and water stock/capacity, same duration, common energy budget, and identical defined outage per case. C may partition energy; any extra storage or equipment is explicit, and added-energy sensitivity is a separately versioned comparison. A and C are alternatives to be represented with explicit versioned topology/behavior overlays on the common reference; do not assume the reference model already contains all three executable designs.

## 5. Alternatives for version governance

1. **Run with only the historic 22 December model.** Preserves literal mission reference but requires unmodeled delivery assumptions or explicitly separate overlays. Less suitable as the common first execution snapshot.
2. **Replace the historical date with 25 December.** Easy, but erases the meaning of the original baseline and invites retrospective ambiguity. Reject.
3. **Keep the historical baseline and explicitly pin the approved execution baseline in each scenario version.** Selected. Supports replay of older versions and continuous model evolution while making the comparison reproducible.

Keep commit SHA + path + blob SHA as authoritative. A revision date, moving branch such as main, or even a tag alone is not sufficient. Optional protected annotated/signed tags can be convenient human-readable pointers; retain the exact Git objects in a controlled archive/mirror.

## 6. Enterprise Architect and scenario reproducibility

Before any reproducible comparison, follow the applicable separately authorized simulation workflow. Distinguish two modes: (a) an EA-backed mission comparison requires the EA import artifact hash and stable-ID-to-GUID mapping hash before runs or EA reproduction claims; (b) a separately, explicitly authorized deterministic scratch computation that does not use EA requires immutable model/scenario/overlay/input/engine/config/output hashes and replay evidence, but EA artifact and GUID mapping hashes are not applicable (null with documented reason, not fabricated). Scratch computations remain noncanonical exploratory work; no mission result, EA reproduction or run authorization may be inferred. No scratch computation or EA run is authorized by this decision. All current execution references remain null and NOT_RUNNABLE.
1. Preserve the approved baseline and the original mission JSON separately; confirm this record is merged before treating it as canonical. Resolve both immutable Git model references and validate blob IDs (authoring commits and merged copies agree).
2. Import the frozen 25 December model into a separate EA project/package or immutable baseline repository; never import over the historical reference. Capture exact EA version/build, model interchange/importer version and hash, export or EA repository artifact hash, and mapping of every ArchiMate stable ID to its EA GUID (including relationships and views). Validate counts, unique identities, relationship types/endpoints, and explicit views. Record any EA transformations or losses. Retain the imported artifact and mapping; no assumption that JSON is natively executable in EA.
3. Freeze a parameterized scenario version (e.g. M001-S001, illustrative ID only) using the common execution model and all variant overlays. It must contain actual capacities, demand, rate/efficiency/loss limits, raw-water supply, treatment cost/yield, sensing/control/release loads, downstream path and degraded-mode rules, outage onset/duration/disabled components, exact variant allocation/topology, update order and numeric rounding. The existing seed sets 10 virtual residents, 72 hours, one-hour steps, initially full battery and treated-water reserve, zero generation, fictional EU/WU units; it is not a complete scenario.
4. Implement deterministic, versioned resource accounting and dependency evaluation. Capture simulation engine (or EA simulation configuration) version/commit/hash and exact input parameters/overlays; for EA-backed runs also capture EA artifact/mapping hashes. For a separately authorized non-EA scratch computation document the null/not-applicable EA evidence explicitly, and do not claim EA equivalence or amend canonical run records. Each run restarts from the same immutable starting state for its case. Validate six runs (2 cases x 3 variants), no negative stock, no resource creation, capacity/rate limits, energy/water balances including losses, delivered + unmet = demand, no delivery when a necessary chain is unavailable except explicitly modeled degraded mode. Add negative tests with positive stored water and an unavailable required sensor/controller/outlet/downstream path; shared upstream failure and empty independent store.
5. For each run, append unique run ID, scenario reference, model/overlay refs, engine/config hashes and, for EA-backed runs, imported EA artifact and mapping hashes, time, ledger, output hash, pass/fail, first unmet hour or null, final stocks, total unmet essential demand, and resource/equipment deltas and residual dependencies. Success requires zero unmet essential demand for each of the 72 hours. Re-execute with the same inputs and verify reproducibility. A mission can conclude with all variants failing, provided evidence and architecture decision are documented.

A model or scenario edit after freezing must result in a new explicit scenario version with its own immutable references and rationale; old results never get reinterpreted as runs of new versions. The companion [execution baseline manifest](mission-001-execution-baseline.json) records the approved immutable pins. It is not a scenario or run. Future model changes must not silently repin this decision; any alternative execution reference requires a newly authorized, versioned scenario.

## 7. Unresolved gates and consequences

- The proposed record reports Peter's selection of the 25 December reference on 27 December 2026. No independent approval artifact is supplied. This record and its companion manifest require repository review and Peter's manual merge; separate parameterization, scratch-computation (if any), and run authorization remain pending.
- No parameterized scenario, EA import/map, executable engine or runtime evidence was verified; both model revisions contain Planned design assets, not validated hardware. The current mission record has no runs.
- The independent supply for C and downstream distribution in all required variants are not established. Requirements and constraints need sized, traceable acceptance criteria. These must be resolved or made explicit as controlled assumptions before quantitative comparison.
- A shared-priority design is not an independent backup. Treat both outage cases distinctly.
- The companion JSON manifest is a decision artifact, not a deployed schema or runnable simulation input; unknown execution references are null and run status is NOT_RUNNABLE. This documentation change adds only the decision and manifest; no existing model, mission file, EA project, feed or simulation result is edited.

## References

- [Historical merged model](https://github.com/plieber/modelverse-gaia-log/blob/4dcb4fe3b6e2a71119e72429a9ce7c3f1e82c562/gaia-architecture.json); [PR #5](https://github.com/plieber/modelverse-gaia-log/pull/5).
- [Approved execution merged model](https://github.com/plieber/modelverse-gaia-log/blob/cc1a3697b1db89eebe9816ee75301f8559288c0c/gaia-architecture.json); [PR #14](https://github.com/plieber/modelverse-gaia-log/pull/14).
- [Pinned mission definition](https://github.com/plieber/modelverse-gaia-log/blob/7107129d0fa27adefbaa7a0db19348db1244739d/missions/mission-001-first-blackout.json); [pinned mission brief](https://github.com/plieber/modelverse-gaia-log/blob/7107129d0fa27adefbaa7a0db19348db1244739d/missions/mission-001-first-blackout.md).
- [DEC-2026-12-25-01](https://github.com/plieber/modelverse-gaia-log/blob/cc1a3697b1db89eebe9816ee75301f8559288c0c/gaia-tasks/2026-12-25.md), [DEC-2026-12-26-01](https://github.com/plieber/modelverse-gaia-log/blob/fca34c839a84772afb037b4426451ed391f8b76a/gaia-tasks/2026-12-26.md) / [PR #16](https://github.com/plieber/modelverse-gaia-log/pull/16), [DEC-2026-12-27-01](https://github.com/plieber/modelverse-gaia-log/blob/7107129d0fa27adefbaa7a0db19348db1244739d/gaia-tasks/2026-12-27.md) / [PR #17](https://github.com/plieber/modelverse-gaia-log/pull/17).
