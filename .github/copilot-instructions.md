# Repository instructions

## Encrypted dataset updates

Only follow this workflow in a coding session for `dcmeter/rating` when the user explicitly says `rating commit` and provides updated `teams.enc` and/or `vendors.enc` attachments. This is not a standalone-chat event trigger.

- Copy the exact bytes from each unambiguous attachment to its matching tracked dataset file at the repository root. If an attachment is missing, ambiguous, or inaccessible, stop and report the blocker.
- Do not decrypt, inspect, reformat, or invent dataset contents.
- Verify each attachment and destination have matching SHA-256 hashes. Before staging, confirm that only the intended dataset files are modified. If any unexpected files are modified, stop and report without staging or committing.
- Stage only the intended dataset files and commit with `Co-authored-by: Copilot App <223556219+Copilot@users.noreply.github.com>`.
- Fetch `origin` and confirm the commit can fast-forward the fetched `origin/main` before pushing with `git push origin HEAD:main`. If `main` has advanced incompatibly or the push is blocked, stop and report. Never force-push, rebase, or overwrite remote changes.
