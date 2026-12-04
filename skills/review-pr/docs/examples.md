# Review PR Examples

Run commands using the installed skill's actual directory. `<repo-root>` is the repository being reviewed, not the skill directory.

## Resolve a target

```bash
bash <skill-root>/scripts/detect_platform.sh --repo <repo-root>
bash <skill-root>/scripts/resolve_review_target.sh --repo <repo-root> --latest
```

For a specific target, replace the second command with:

```bash
bash <skill-root>/scripts/resolve_review_target.sh --repo <repo-root> --number 128
```

## Inspect policy and feedback

```bash
bash <skill-root>/scripts/repo_policy.sh --repo <repo-root>
bash <skill-root>/scripts/fetch_review_comments.sh --repo <repo-root> --number 128 --platform github --json
```

For a general review, inspect the changeset and relevant unresolved feedback. For a request limited to selected comments, validate only that scope and any dependencies needed to assess it. Separate outdated feedback, confirmed issues, and unresolved design questions. Existing scope does not need another confirmation menu.

## Prepare the checkout

```bash
bash <skill-root>/scripts/worktree_sync.sh --repo <repo-root> --source-branch feat/example --head-sha <sha> --dry-run
```

Inspect the output and local branch state before running without `--dry-run`. Preserve dirty work and local-only commits. The requested SHA must match the fetched source-branch head; a changed review head requires a fresh review target.

## Complete the requested outcome

- Review only: return findings, evidence, and validation limits.
- Fix: implement and validate scoped defects; do not infer push permission.
- RFCP: review, fix, validate, commit, and push within the established scope; merging and publication remain separate.
- Post proposal: prepare the exact text, then use the following helper only when remote commenting is explicitly requested.

```bash
bash <skill-root>/scripts/post_review_comment.sh --repo <repo-root> --number 128 --body-file <proposal-file>
```

## Installer dry run

From the source repository:

```bash
bash install-skill.sh --agent codex --scope user-global --method symlink --dry-run
```
