# Campfire editorial gate
The automated publishing schedule is removed. The public repository's manual
workflow is owner-only on main, tests the pipeline, uses dry-run only, has
read-only permissions, has no provider key, and uploads no draft artifacts.
This avoids making unreviewed drafts accessible from public Actions.
If authorized separately, run draft generation in an owner-controlled private
workspace using approved credential storage; the script writes a local file
and never edits the deck or index. No secrets or drafts should enter Git.
Review every candidate for developmental appropriateness, optional participation,
privacy, dignity, and physical safety; compare existing text. Reject unsafe,
coercive, humiliating, discriminatory or sensitive prompts.
A human must approve the exact publication diff in a separate release.
No script in this candidate publishes approved cards automatically.
