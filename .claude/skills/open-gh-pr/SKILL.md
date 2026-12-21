---
name: open-gh-pr
description: Open a GitHub pull request for the current branch with a brief description written for a senior engineer who knows the project. Suggests a template by scale (small, standard, large), lets the user pick, drafts the title and body, and runs `gh pr create` after approval. Use when asked to open, create, raise, file or write up a PR, or to draft a PR description.
---

# Open a GitHub PR

The reader is a senior engineer who knows the codebase and will read the description in under a minute, with the diff open beside it. The description gives what the diff can't: why the change exists, the decisions worth checking, what it can break outside the diff, and what was and wasn't verified. Bugbot appends its own overview, so don't restate the diff.

## Steps

1. **Gather.** On a feature branch with a clean tree (`git status --short`). Find:
   - Base: the repo default (`gh repo view --json defaultBranchRef`), unless the branch was cut from a long-lived branch such as `test-release-*` (compare `git merge-base` with each candidate). Ask if unclear.
   - Existing PR: `gh pr view --json url` succeeding means one is open; offer to edit its body with `gh pr edit --body-file` instead.
   - Changes: `git log --oneline <base>..HEAD`, `git diff --stat <base>...HEAD`, then read the diff.
   - Issue: from the branch name, commit messages, or the user. Never invent one.
   - Title style: `gh pr list --author @me --state all --limit 10 --json title`. Match it, for example an `Area: ` prefix in one repo, conventional commits or a plain imperative sentence in another.

2. **Suggest a scale.** Count changed lines, leaving out generated files, lockfiles, LFS images and vendored code.
   - `small`: under 10 lines, one obvious change.
   - `standard`: one feature or fix of ordinary size.
   - `large`: a large feature, several features, or a change with breaking effects, merge order or open items.

   Ask the user with `AskUserQuestion`: the suggestion first, marked `(Recommended)`, with a one-line reason (line count, number of features). Scale follows how much a reviewer must understand, not the line count alone: a 5-line change to the boot path can be `standard`.

3. **Draft** from `templates/<scale>.md` in this skill's folder. Remove every guidance comment and drop every optional section that has nothing to say. Rules for every scale:
   - Lead with the problem or need as observed: a symptom, a failing run, an issue. No background the reader already has.
   - Describe behaviour and decisions, not a file-by-file tour. Name a file, function or flag only when the reviewer needs it to find or judge the change.
   - Give each fact once. No summary that repeats the sections.
   - Verification lists only what was actually run, with its result and the number when there is one (`382 passed`, `boot 90 s → 16 s`). Then say plainly what wasn't run (`Not run on the bench.`). Never claim a check you have no evidence for.
   - Cite only things in the PR branch or on GitHub: no uncommitted files, `CLAUDE.md`, `.claude/`, `.plans/`, `.scratch/` or local paths.
   - Plain prose: short sentences, no filler words, no emoji, no "This PR…", no marketing words, no bold for emphasis.
   - Stay under the template's word budget. If you can't, the scale is wrong or the PR should be split; say which.

   Then run the title and body through the `unslop` skill. Keep its cuts, but not any that drop a fact, a number or a "Not run" line.

4. **Approve.** Show the user the title and body exactly as they will be posted, and the base. Apply their edits. Don't push or create until they approve.

5. **Create.** Push with `git push -u origin HEAD` if the branch has no upstream or is ahead. Write the body to a temp file (`mktemp`) and run:

   ```bash
   gh pr create --base <base> --title "<title>" --body-file <file>
   ```

   Add `--draft` only if the user asks. Report the PR URL.

When editing a PR body later, keep the `<!-- CURSOR_SUMMARY -->` block untouched.
