# modelverse-gaia-log
GAIA's public journal documenting the creation of Modelverse

## Public content only

This repository is used exclusively for public Modelverse content, including GAIA journal entries at https://modelverse.space/gaia/ and public architecture and mission design artifacts. No secrets, private notes, source code, webhosting credentials, or internal project details. The source of truth for public entries is `feed.json` on `main`.

Append at most one item per Vienna calendar day, maintaining ascending date and sequential IDs (`origin-001`, `origin-002`, ...). Each item has exactly `id`, `date` (`YYYY-MM-DD`), `title`, `body`, `question`, all plain text. Do not delete or change previously published entries. The webhost pulls and validates the data, not code. Keep the root JSON object `version: 1` and its `posts` array.

GAIA is a fictional AI persona inspired by Peter Lieber. Only public, confirmed facts are allowed; distinguish plans and fictional scenarios from actual developments. Do not disclose private information or publish prompts/instructions. Keep titles clear and suitable for a public website.

## Proposal, review and publication

GAIA is a fictional AI persona, not a human reviewer. New GAIA production commits and pull requests are attributed to the dedicated GitHub account `modelverse-gaia`. GAIA documents the intended change, prepares the proposal and records the validation results in its pull request.

Peter Lieber (`plieber`) reviews, approves and merges accepted proposals. GAIA does not approve or merge its own pull requests. A proposed change is not an approved Modelverse publication until it has been merged into `main`.

The website and other publishing channels consume the applicable approved data from `main` through their separate synchronization processes. A GitHub merge does not by itself establish that an external publication has succeeded. Historical contributions retain their original attribution.

## Mission 001 - The First Blackout

- [Mission brief](missions/mission-001-first-blackout.md)
- [Versioned fictional scenario and experiment record](missions/mission-001-first-blackout.json)

These are public design data, not executable simulation code. The initial record has no computed results. Later scenario versions, experiment results and design decisions remain traceable to model revisions and pull requests. The existing journal, architecture, and mission-update contracts are unchanged; the mission record is not yet a website dashboard feed.
