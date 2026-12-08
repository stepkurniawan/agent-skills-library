---
name: create-changelog
description: Update a Git repository's changelog.md with one bullet per new commit under the date of the manual invocation. Use only when explicitly invoked.
---

# Create changelog

1. At invocation, capture the user's local date in YYYY-MM-DD format (use `date +%F` in the user's timezone). Find the current Git repository root and capture its committed HEAD. Use `changelog.md` at that root.
2. On the first run with no existing entries, include all commits reachable from the captured HEAD. On later runs, read the full commit hash from the trailing `<!-- changelog-head: HASH -->` comment. Verify that hash resolves to an ancestor of the captured HEAD and list commits in `HASH..HEAD` using the captured hash in place of HEAD. If there are existing entries without a checkpoint, or the checkpoint is invalid or outside the current branch history, ask for the last covered commit before editing. If there are no new commits, leave the file alone.
3. Use a single `# Changelog` title. Group all newly listed commits under the invocation date as `## YYYY-MM-DD`, keeping date sections newest first. If that date exists, put the new bullets before its existing bullets. Use one `- Subject` bullet per commit in Git log order, including merge commits. Keep existing bullets and manual wording intact.
4. Save the updated content and trailing checkpoint for the captured HEAD together. The checkpoint is a Markdown comment so it stays out of the rendered changelog. Verify the number of bullets added matches the number of commits and report the date and count. Leave committing and pushing to the user unless explicitly requested.
