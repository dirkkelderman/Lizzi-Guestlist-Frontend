# Lizzi-Guestlist-Frontend

<!-- BEGIN:way-of-working -->
## Way of working

Shared rules, generated from `rules/` in the roadmap repo. Change them there, not here. Where general guidance elsewhere in this file conflicts, this section wins.

**One task, one path**

1. Start from a GitHub issue with a goal and a "done when" check. If the check is missing, write it in the issue first.
2. Build on your own branch. One issue per pull request, with `Closes #n` in the body.
3. Prove it works: run the checks below and exercise the changed flow in the running app (`/verify:verify` where available). A check you could not run is reported as not run.
4. Run `/code-review` on the diff and fix what it finds.
5. Open the pull request with the evidence: what you ran, what it showed, screenshots for UI.
6. Keep going until CI is green and review comments are answered. Watching and fixing your own pull request is always allowed; don't ask.

**What you may do without asking**

| Risk | Examples | You may |
|---|---|---|
| Low | docs, tests, dead code, no change in behaviour | merge, only if CI ran on the pull request and passed, and the review is clean |
| Normal | features, UI, bug fixes, dependency updates | open the pull request; Dirk merges |
| High | the list under "This repo", plus auth, secrets, payments, personal data, migrations, DNS, deleting data | agree the approach with Dirk in the issue before building; Dirk merges |

Unsure which one? Take the higher. Scheduled runs never merge.

**Asking and handing over**

- Decide reversible details yourself and list them in the pull request under "Decisions to check".
- Ask only what blocks you: all questions in one message, each with your recommendation. Continue with whatever isn't blocked.
- Decisions and progress go in the issue as a comment, never in a handoff file in a temp folder. A new session must be able to continue from the issue alone.
- When Claude gets something wrong because a fact was missing, add that fact to this file in the same pull request, outside this section.
- In cloud sessions `gh pr` and `gh issue` can fail because GraphQL is blocked. Use `gh api repos/{owner}/{repo}/...`.

**This repo**

- **Checks:** the lint, type-check, test and build scripts this repo has. Say which ones don't exist.
- This project has been quiet for a while: confirm that it still installs and builds before you change anything, and report it if not.
- **Assume merging to the default branch deploys the live site.** Dirk merges everything.
<!-- END:way-of-working -->
