# Trace matrix

Follow a dependency from its source to its target. The meaning column states what that direction means. The endpoints are actual model objects in the [EA repository](modelverse.qea). [Connector GUIDs](trace.json) allow a join without labels. [Diagram](trace.svg)

| Source | Meaning | Target |
|---|---|---|
| Review and release one proposal (proposalCycle) | details | Review and release a proposal (gov-cycle) |
| Determine review action (route) | invokes | ReviewAction (ReviewAction) |
| Determine release authority (authority) | invokes | ReleaseAuthority (ReleaseAuthority) |
| Prepare one proposal (prepare) | details | Prepare proposal (gov-create) |
| Request review of current revision (request) | initiates | Review current revision (gov-review) |
| Check scope and collect independent verdict if supported (assess) | details | Review current revision (gov-review) |
| Correct same proposal and count round (correct) | details | Correct proposal (gov-revise) |
| Apply human instructions to same proposal (direct) | details | Correct proposal (gov-revise) |
| Determine release authority (authority) | details | Determine release authority (gov-decide) |
| Resolve findings or decide reserved change (human) | details | Resolve exceptions (gov-resolve) |
| Recheck evidence and merge exact version (manual) | details | Merge approved revision (gov-release) |
| Recheck delegation and attempt eligible merge (automatic) | conditional implementation | Merge approved revision (gov-release) |
| Check publication separately (verify) | details | Verify publication (gov-publish) |
| Proposal author (Author) | responsibility | Proposal author (gov-author) |
| Independent review (Reviewer) | responsibility | Independent reviewer (gov-reviewer) |
| Human decision and release verification (ReleaseLane) | human oversight | Human decision authority (gov-owner) |
| Keep corrections on one proposal (gov-same) | constrains | Correct same proposal and count round (correct) |
| Bind review to the current revision (gov-fresh) | constrains | ReviewAction (ReviewAction) |
| Limit autonomous revisions to two (gov-limit) | constrains | ReviewAction (ReviewAction) |
| Honor the human merge reservation (gov-human) | constrains | ReleaseAuthority (ReleaseAuthority) |
| Keep mandatory checks binding (gov-safe) | constrains | ReleaseAuthority (ReleaseAuthority) |
