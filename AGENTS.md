# AI instructions for project1000

<!-- Shared block. Keep this block identical across repositories. Update all copies together. -->
## Scope

Apply these rules when working on repository files. For conversation or advice, just answer the question. A request for an explanation does not authorize edits.

## Start a task

1. Read `STATE.md` and “About this project” below.
2. If the workstream has a plan in `docs/`, read it.
3. Preserve others’ unfinished edits. Consult `docs/archive/` and long histories only to answer a specific question.

## Project status (STATE.md)

Always keep a short `STATE.md` at the repository root, even when no work is active.

**At the start**, compare the commit in “As of” with recent `main` commits. Reconcile later changes before relying on the summary. Tell the user if it conflicts with files, branches or PRs.

**At session end, if anything changed**, update `STATE.md` in the same PR. Edit only your workstream’s rows to avoid conflicts with parallel PRs. Update “As of” too.

- Aim for at most 40 lines. Keep details in the workstream plan. Include only status, next step and a link for each workstream.
- Use only `in progress`, `awaiting decision`, `awaiting external input` (server, data or access) or `deferred`. Remove completed work. Git and the plan retain its history.
- Under “Unmerged work in Git”, list open PRs and branches with unmerged work. Omit merged branches.

## Preferences and constraints

Make a preference permanent only at the user’s explicit request. Keep one-off requests within their original scope. For temporary constraints, record the scope and the event that triggers review. If an old rule materially limits a choice, show it to the user at decision time and name the option it excludes. Record permanent owner decisions in the “Agreements” table under “About this project”.

## Prevent repeat mistakes

Check the intended outcome on the first example. A correct answer can still omit a step the learner needs to solve a similar problem.

If a mistake could recur, identify and change its cause, such as the method, explanation sequence, wording, diagram or code. Record the lesson where it will help next time. Refine any rule that failed. A one-off fix needs no separate rule.

## Git, checks and merging

- Branch from current `main`, commit and open a PR into `main`. Never push directly to `main`.
- Open the PR yourself without waiting for a separate request. This is a standing owner instruction.
- For code or data changes, run the checks in “About this project”. For documentation alone, check changed links and run `git diff --check`.
- Merge the PR yourself once checks pass, including CI if present.
- Merge AI instruction PRs (`AGENTS.md`, `CLAUDE.md`, `docs/prompts/`) like any other PR.
- Change owner decisions in “Agreements” only at the owner’s direction. The current agent checks and merges those PRs too.
- If merging publishes the site, say so in your report.
- Distinguish saved files, local commits and changes on GitHub (branch or `main`). If you cannot write files, provide text to copy.

## Personal data

Keep students’ names, answers and photos, as well as secrets, out of files, commits and PRs.

## Files

Treat Git history as permanent.

- Store material as Markdown. Use SVG or code for diagrams and graphs.
- Add only compressed photos up to 300 KB.
- Keep PDFs, scans, videos and other large files on the owner’s Google Drive. Add only links to the repository.
- Build generated files (such as PDFs from text) from source and leave them uncommitted. The only exceptions are pages published directly from the repository and listed in “About this project”.
- Do not move existing large files or purge them from history without an owner decision.

## Commands

These commands work with any AI assistant. If it does not read instructions automatically, ask it to open `AGENTS.md` on GitHub.

- **Review project** — run the [project review](docs/prompts/project-review.md).
- **Hand off context** — follow “Sending” in the [handoff guide](docs/prompts/handoff.md).
- **Accept context** — follow “Receiving” in the [handoff guide](docs/prompts/handoff.md).
<!-- End shared block -->

## About this project

The agent handling the task may edit, verify and merge PRs, including instruction changes.

This is the owner’s personal textbook for every subject in Russia’s Unified State Exam (EGE). Adapt the material to the owner as the reader. Add permanent preferences to “Agreements” only at the owner’s explicit request. The shared textbook for the owner’s students lives in `ddphys/textbook`.

This repository is public, including commit history and PRs. It publishes no site. The plan calls for interactive desktop HTML pages. Subjects, technology and publishing method remain open. See `STATE.md` and the [vision](docs/vision.md).

There are no code checks yet. For every change, verify changed links and run `git diff --check`.

Keep accepting the [original command phrases](https://github.com/ddphys/project1000/blob/d88b07a8116c04fa7b5686cdb9cbb9ca2310b774/AGENTS.md#L65-L67) as aliases in the same order.

### Agreements

| Rule | Scope | When to revisit |
| --- | --- | --- |
| Desktop only. There is no mobile version and there never will be. | Every page of the personal textbook. | Final owner decision. |
