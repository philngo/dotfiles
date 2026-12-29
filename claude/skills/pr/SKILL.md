---
name: pr
description: Use when the user wants to create a GitHub pull request from the current jj revision. Handles pushing the bookmark, creating the PR with the repo's template, and cleaning up the working copy.
---

# Create a Pull Request

**Don't wait on anything.** Push as soon as the work looks feature complete, then run tests, review, manual testing and CI in parallel, and fix things as results come in.

## Steps

0. **Load repo overrides.** If `~/.config/pr-skill/<repo>.md` exists (`<repo>` is the origin repo's name), read it first. Its rules override this file.

1. **Verify the working copy.** Run `jj status` — `@` must have changes and a description. If `@` is empty, use `@-` as the PR tip when it's described. Otherwise stop and ask.

2. **Ensure a bookmark exists on the tip.** Run `jj bookmark list -r <tip>`. If none, pick a short, descriptive kebab-case name yourself (don't ask), then `jj bookmark create <name> -r <tip>`. The bookmark name **must** start with `philngo/` (e.g. `philngo/fix-pagination`). If the user suggests a name without the prefix, prepend it automatically.

3. **Push the bookmark.** `jj git push --bookmark <name>`. Don't wait for confirmation or for anything to pass first.

4. **Find the workspace root** with `jj workspace root`. Every workspace is colocated (a git worktree since jj 0.46), so `gh` and `git` work there. If one isn't, run `jj git colocation enable` in it.

5. **Create the PR.** Build the body from `<repo_root>/.github/pull_request_template.md` (see "PR body" below), write it to a scratch file, then from the workspace root:
   ```sh
   gh pr create \
     --draft \
     --base main \
     --head <bookmark> \
     --title "<jj description of the tip>" \
     --body-file <scratch_body_file>
   ```

6. **Clean up.** `jj new` so the working copy is empty.

7. **Start everything at once**, in the background where possible:
   - **Local checks**, only on touched files, never the whole repo. For Elixir projects:
     ```sh
     MIX_ENV=test mix compile --warnings-as-errors
     mix format --check-formatted <changed files>
     mix credo <changed .ex/.exs files>
     mix test <changed and directly affected test files>
     ```
   - **Code review:** invoke `/code-review` on the PR.
   - **Manual testing:** if the repo has a `pr-manual-test` skill, run it (see "jj translations" and the repo overrides).
   - **CI:** `gh pr checks <number> --watch`.
   - **Audit revisions:** `jj log -r 'main..<tip>' --no-graph`. Check for:
     - **Descriptions:** Each must be a single-line conventional commit (`type: concise summary`, e.g. `fix: compute uses_count async`). Fix with `jj describe -r <rev> -m "..."`.
     - **Cohesion:** Every changed file in a revision must belong to that revision's description. If unrelated changes leaked in, split them out (`jj split -r <rev>`) or move them (`jj squash --from <src> --into <dst> -m "..."`).
     - **Unbookmarked revisions:** Any revision between `main` and the bookmark that has no bookmark of its own may be leftover work that shouldn't be in this PR. Flag it, unless it's an intended commit of this PR.
     - **Scope:** If the PR touches unrelated concerns (e.g. a bug fix and a refactor that could ship independently), flag that it should be broken into separate PRs.

8. **Resolve as results arrive.** When local checks, CI, code review or manual testing turn something up:
   - **Minor issues and obvious fixes:** fix immediately, `jj squash --into <rev> -m "<its description>"`, push. No input needed.
   - **Major design flaws, or fixes that need a workaround:** stop and ask Phil.
   - Keep going (watch, fix, push; watch, fix, push) until local checks, CI and review are all clean. Re-run only what the fix affects.

## jj translations

Testing and worktree recipes (including `pr-manual-test`) are written for git. In this colocated jj repo:

| Recipe says | Do instead |
| --- | --- |
| current branch, `HEAD` | the bookmark (HEAD is detached under jj; bookmarks are git refs, so `git diff origin/main...<bookmark>` works) |
| `git merge-base origin/main HEAD` | `jj log -r 'fork_point(main@origin \| <bookmark>)' --no-graph -T commit_id` |
| `git status`, "uncommitted changes" | `jj status`. Anything in `@` is already committed; "commit it" means `jj describe` / `jj new` |
| a worktree or second checkout for "before" | prefer flag off vs on in one server; otherwise follow the repo overrides |
| checkout or stash to swap in base files | copy the files out with `jj file show -r <base> <path>`, and restore with `jj restore --from <tip> <path>` |

## PR body

Start from the repo's `pull_request_template.md`, verbatim. Only two changes are allowed:

1. **A `From Claude:` block in the first section** (e.g. `What & Why`). Leave a blank line at the top of the section for Phil to write his own context above it, then:
   ```markdown
   ## 👩‍🔬 What & Why

   **From Claude:**
   > <what changed and why, plus anything a reviewer must know: prod steps, ordering, risks>
   >
   > - <bullets are quoted too>
   ```
   Quote everything after `**From Claude:**` with `>`, including blank lines between paragraphs (a bare `>`), so it reads as a block apart from Phil's text. Keep it short and factual. Phil adds his context above it.
2. **The Linear ticket link** in the Links section, if one applies.

Every other section stays exactly as in the template: no edits to reminders. The one exception is evidence from `pr-manual-test`: it may fill Images and Testing done (only checks actually run). Never fill "Important things to remember": it's for Phil's decisions, and anything a reviewer needs goes in What & Why.

## Rules

- **Never write a custom PR body.** Use the template as described in "PR body". The only additions are the `From Claude:` block and a Linear link.
- **Always create PRs as drafts.**
- **PR title** = the jj revision description verbatim, unless the repo's `pr-manual-test` sets a title convention.
- **Re-read the live body before every `gh pr edit`**, and change only your parts of it. Phil edits in the browser.
- **Name the PR or branch in every `gh` and `git` call.** HEAD is detached under jj, so anything that infers the current branch fails, e.g. `gh pr close --delete-branch`. Delete a branch with `jj bookmark delete <name>` then `jj git push --bookmark <name>`.
- **Never add lint skip comments** (`# credo:disable-for-*`, `# nosec`, `# noinspection`, etc.) to suppress warnings. Fix the underlying issue instead.
