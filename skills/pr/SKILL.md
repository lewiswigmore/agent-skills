---
name: pr
description: "Create and update GitHub pull requests with concise descriptions, accurate titles, optional Mermaid change diagrams, and linked-issue status synchronization."
license: MIT
metadata:
  author: lewiswigmore
---

# Pull request workflow

Use this skill when creating a GitHub pull request or materially changing its scope, implementation, readiness, or merge state. Use the `gh` CLI for GitHub operations.

## Prepare the pull request

1. Read the repository's contributor and agent instructions, pull request template, and documented title conventions. Follow any explicit repo-specific exception to the title format below; do not invent one.
2. Review the actual diff and relevant test results. Describe only changes and checks that are supported by the repository state. If verification was not run, say so and give the reason.
3. Use one accurate type and scope in the title:

   ```text
   <type>(<scope>): <short summary>
   ```

   For example: `fix(app): prevent duplicate form submissions` or `security(api): validate webhook signatures`. Keep the summary short, use one prefix only, and do not overstate the change.

## Write the description

Keep the description concise and include these sections:

```markdown
## Summary
- What changed and why.

## Verification
- Checks run and their results, or why verification was not run.

## Impact / risk
- User or system impact, compatibility or rollout concerns, and relevant mitigations.
```

Tailor the bullets to the change; omit empty boilerplate. Be explicit about behavior changes, migrations, compatibility, and meaningful risks.

### Optional before/after diagrams

Use Mermaid only when a material behavior, architecture, data-flow, or user-journey change is clearer as a diagram. Do not add a diagram for a mechanical, documentation-only, or otherwise self-evident change. When useful, label both states and show only the relevant flow:

**Before**

```mermaid
flowchart LR
  User --> App
  App --> Database
```

**After**

```mermaid
flowchart LR
  User --> App
  App --> Queue
  Queue --> Worker
  Worker --> Database
```

## Synchronize linked issues

When a PR is created or materially changes, synchronize its linked issues only when their lifecycle state meaningfully changes. Do not update issue status for each commit or wording-only edit.

1. Find only issues explicitly referenced by the PR or linked by GitHub. Inspect the PR body and, for an existing PR, `gh pr view <PR> --json body,closingIssuesReferences`. Also check GitHub's linked issues / Development section when available. Do not infer an issue from a branch name, title, nearby work, or a guessed number. If the link is ambiguous, leave issue state unchanged.
2. For each confirmed issue, inspect its current state and project association. Prefer the applicable linked GitHub Project's `Status` field when present and editable; map its actual field options to the same meanings below. Otherwise, use exactly one of these labels:

   | Label | Meaning |
   | --- | --- |
   | `status:todo` | Work has not started |
   | `status:in-progress` | Implementation is active, including a draft PR or active requested changes |
   | `status:review` | The PR is ready and awaiting review |
   | `status:done` | The PR is merged and the entire issue is resolved |

   If using labels, preserve every unrelated label, remove any other `status:*` label from this four-label set, and leave exactly one matching the issue's current lifecycle state. Create the needed label if it is missing; do not delete labels.
3. Make changes only at meaningful transitions: work starts (`Todo` to `In Progress`), a PR becomes ready for review (`In Progress` to `Review`), active implementation resumes after requested changes (`Review` to `In Progress`), or a merged PR fully resolves the issue (`Review` / `In Progress` to `Done`). A draft PR is `In Progress`; a ready PR awaiting review is `Review`, including one opened ready for review. Leave state alone for copy edits or ordinary commits.
4. Never close an issue for an unmerged PR. Mark it `Done` or close it only after the PR is merged and the whole issue is resolved. If the PR merges but the issue still needs work, keep it open and use the state that reflects that work.
5. After updating, reread the issue and confirm its open/closed state and selected project status or single status label. Report any failed or unverifiable update; do not imply success.

## Create or update the PR

Use the repository's documented template and base-branch conventions. Create the PR only when requested or needed for the task, then verify its title, body, base branch, draft/readiness state, and linked issues with `gh pr view`. For a material update, report the changed scope and any issue-status transition performed.
