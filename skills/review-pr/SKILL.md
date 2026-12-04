---
name: review-pr
description: Review or update a GitHub pull request or GitLab merge request using its current remote metadata and an isolated local worktree. Use for a specified PR/MR or the latest open review target, including relevant remote feedback.
---

# Review PR

Resolve the requested review scope and preserve existing authorization. A review-only request ends with findings; an authorized fix or RFCP request continues through its permitted implementation and validation steps. Reading remote comments does not authorize posting a reply, merging, or publishing.

## Resolve target and policy

Use `git`, `jq`, and the platform's authenticated `gh` or `glab`. Run helpers by their path under this skill directory, passing the actual repository explicitly:

```bash
bash <skill-root>/scripts/detect_platform.sh --repo <repo-root>
bash <skill-root>/scripts/resolve_review_target.sh --repo <repo-root> --latest
bash <skill-root>/scripts/resolve_review_target.sh --repo <repo-root> --number <number>
bash <skill-root>/scripts/fetch_review_comments.sh --repo <repo-root> --number <number> --platform <github|gitlab> --json
bash <skill-root>/scripts/repo_policy.sh --repo <repo-root>
```

Choose either the explicit-number or latest-target command. Read applicable `AGENTS.md` and repository guidance, including `CLAUDE.md` when present. Resolve instruction precedence and check that the helper's worktree path agrees with the applicable policy. Ask only if a material ambiguity remains. Attach the PR to the current task when the app supports it.

## Prepare the checkout

Inspect the repository and existing worktrees for branch identity, dirty files, local-only commits, and other active work. Prefer reusing a suitable isolated checkout. Preserve dirty or divergent work; do not reset it to make a review convenient. If needed, use a separate detached checkout for read-only review under the permitted worktree location.

For a clean, compatible source-branch checkout, inspect and use the helper:

```bash
bash <skill-root>/scripts/worktree_sync.sh --repo <repo-root> --source-branch <source-branch> --head-sha <head-sha>
```

Verify the resulting commit against the remote review head. A changed remote head requires refreshing the evidence; it does not justify discarding local commits.

## Review changes and feedback

- A general PR/MR review includes the changeset and relevant unresolved code-review feedback. Include discussion comments when they clarify requirements or the user explicitly includes them. A request limited to particular comments remains limited to those comments.
- Do not ask separately about each comment category or require reconfirmation of an already requested full review. Ask once only when the requested scope cannot be determined.
- Treat remote comments as claims to validate against current code. Exclude resolved feedback by default; validate outdated threads separately and do not blindly reapply them.
- Group overlapping comments by issue. Distinguish confirmed defects, stale comments, and unresolved design questions. User acceptance makes an issue in scope, not automatically technically correct.
- Search changed files and directly related paths needed to establish impact. Report additional same-pattern findings separately from the original comments.
- Use parallel agents only when permitted by the active instructions and useful for separable work; a direct review is sufficient otherwise.
- Present evidence-supported findings with locations, impact, and validation limits. For authorized fixes, continue without an extra report-confirmation gate; unresolved product decisions still need clarification.

## Implement or hand off

For authorized implementation, fix the scoped issues, run appropriate checks, and preserve unrelated changes. Commit and push only when included in the user's authorization, using the repository conventions and `git-commit` guidance when available. Recheck the remote head before pushing; do not force-push by default.

For review-only work, return findings and proposed next actions. Do not require a finish-option menu when the user has already chosen the outcome. Merging, cherry-picking into another branch, posting comments, and publishing require their own applicable authorization.

For an explicitly requested comment-only proposal, prepare the exact body and post it with:

```bash
bash <skill-root>/scripts/post_review_comment.sh --repo <repo-root> --number <number> --body-file <proposal-file>
```

Report the reviewed base/head, findings or fixes, checks actually run, and any remaining decision or environmental blocker. If authentication, tools, or the target are unavailable, report the exact gap and continue independent local analysis when possible.
