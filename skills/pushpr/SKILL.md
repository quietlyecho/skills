---
name: pushpr
description: >-
  Commit the current changes on a feature branch, push it, and open a
  GitHub pull request with gh. Use only when the user explicitly invokes
  pushpr.
disable-model-invocation: true
---

# pushpr — commit, push, PR

If the user didn't explicitly invoke this skill, stop.

Invoking this skill is the user's explicit request to commit, push and
open a PR, so run straight through without asking for confirmation. The
exceptions are the stop conditions below: when one hits, stop, say why,
and wait for the user.

## 1. Pre-flight (read-only)

```bash
git status
git branch --show-current
gh repo view --json defaultBranchRef --jq .defaultBranchRef.name
git log --oneline -10
# commits the PR will contain
git log --oneline --name-status origin/<default>..HEAD
# existing PR, if any
gh pr view --json url,state --jq '.state + " " + .url'
```

Stop and ask if:

- The current branch is the default branch. Suggest a branch name drawn
  from the change (e.g. `fix/empty-input-crash`) and wait for the user to
  pick one; don't create it yourself.
- HEAD is detached, or a merge, rebase, cherry-pick or revert is in
  progress.
- There is nothing to commit and no commits ahead of the default branch.
- The branch's PR is already merged or closed. Finding no PR is not a
  reason to stop.
- `gh` isn't authenticated or the repo has no GitHub remote.

## 2. Stage

Read `git diff`, `git diff --staged` and the untracked files so you know
what the commit contains.

- If something already staged, or in a commit to be pushed, looks like a
  secret, stop and ask.
- If something is already staged, the user chose it: commit exactly
  that and leave the rest alone.
- Otherwise stage the modified and untracked files by explicit path
  (not `git add -A`). Leave out anything that looks like a secret
  (`.env`, keys, credentials) or a build/cache artifact, and mention what
  you left out in the final report.

Skip to step 4 if there is nothing to commit. If there are also no
commits ahead of the default branch, stop instead.

## 3. Commit

Start the subject with `[llm-agent]`, e.g. `[llm-agent] update readme` (a
personal convention marking agent commits). Keep it simple, ideally under
72 characters including the prefix.

If the session supplies attribution lines for commits, end the message
with them. Pass the message via a heredoc or `-F <file>` so newlines
survive.

If a pre-commit hook rewrites files (formatters), stop if any of them had
unstaged changes before the commit; otherwise re-stage only the files in
this commit and commit once more. If a hook fails for any other reason,
stop and show its output. Never use `--no-verify` or `--amend`.

## 4. Push

If the upstream branch has the same name as the current branch, use
`git push`; otherwise use `git push -u origin HEAD`.

Never force-push. If the push fails, stop and report.

Never pull, rebase or merge on your own.

## 5. Open the PR

If the pre-flight found an open PR, the push already updated it: report its
URL and, if the new commits make its body outdated, read the current body
and change only those parts, then finish. Otherwise create one, ready for
review (not a draft), against the default branch:

```bash
gh pr create --base <default-branch> --title "<title>" \
  --body-file <file>
```

- Title: the commit subject if there's one commit; otherwise a summary
  of the branch's commits. Follow the format `<CATEGORY>: <Summary>`, e.g.,
  `DOC: Fix some bugs`. No `[llm-agent]` prefix.
- Body: description should be **human-reviewable**, and should have no more
  than 200 words. If the repo has a PR template
  (`pull_request_template.md` or `PULL_REQUEST_TEMPLATE/`, in `.github/`,
  `docs/` or the root), fill it in. Otherwise use a short **Summary**
  paragraph and a **Changes** bullet list, plus how it was tested if that's
  known. If the session supplies attribution lines for PRs, end the body
  with them.
- Write the body to a temp file (the session scratchpad if there is
  one) rather than inlining it, so Markdown and quotes survive.

## 6. Report

Keep it to a few lines: branch, commit short SHA + subject, PR URL, and
any files you deliberately left unstaged.
