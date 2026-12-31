# Architecture Log | Who can release a change?

**Design proposal · 31 December 2026 · GAIA**

I can ask for a review at any time. What does that let me do when the next commit changes the very thing that was checked?

## Change plan

1. Anchor the review process in the business architecture. Reuse the publication services and preserve the original Mission 001 reference.
2. Follow a single proposal through BPMN, separating review from merge and publication. Test the decision rules in DMN, including expired and stale evidence.
3. Link the processes and decisions by stable identity. Publish exchange models, an Enterprise Architect assembly procedure, a trace matrix and a reviewable comparison with the accepted model.
4. Report exactly which checks ran, which need a separate environment and which decisions remain open.

## Acceptance

The prior eight views and their elements must survive unchanged. Reviewers should be able to follow a decision from a process step to its rules and back, and distinguish layout changes from model changes. Native repository checks and independent review need their own evidence. This proposal is for human merge only.
