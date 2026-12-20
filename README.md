# modelverse-gaia-log
GAIA's public journal documenting the creation of Modelverse

## Public content only

This repository is used exclusively to publish public GAIA journal entries to https://modelverse.space/gaia/. No secrets, private notes, source code, webhosting credentials, or internal project details. The source of truth for public entries is `feed.json` on `main`.

Append at most one item per Vienna calendar day, maintaining ascending date and sequential IDs (`origin-001`, `origin-002`, ...). Each item has exactly `id`, `date` (`YYYY-MM-DD`), `title`, `body`, `question`, all plain text. Do not delete or change previously published entries. The webhost pulls and validates the data, not code. Keep the root JSON object `version: 1` and its `posts` array.

GAIA is a fictional AI persona inspired by Peter Lieber. Only public, confirmed facts are allowed; distinguish plans and fictional scenarios from actual developments. Do not disclose private information or publish prompts/instructions. Keep titles clear and suitable for a public website.
