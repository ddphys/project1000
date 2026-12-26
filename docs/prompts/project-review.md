# Review project

Make sure the documents the next session will read reflect the actual project.

1. Read `AGENTS.md`, `CLAUDE.md`, `README.md`, `STATE.md` and the plans in `docs/`, excluding `docs/archive/`.
2. Compare `STATE.md` with open PRs, branches unmerged into `main`, recent commits, milestone status in the plans and the implementation. Identify unmerged branches missing from `STATE.md`.
3. Compare the shared block in `AGENTS.md` and the files in `docs/prompts/` with the reference on `main` in `ddphys/edu`. Report differences. Never fix them in just one repository. Change the shared block across all repositories together.
4. Check preferences and constraints. For each one affecting a current choice, establish its source, scope and rationale. Check whether the phase that required it has ended. Distinguish explicit user requirements from agent assumptions. Age alone proves nothing. For disputed rules, provide a table with four columns — rule and location, option excluded, reason to reconsider, and recommendation (keep, narrow or remove).
5. If a mistake recurred, analyze one example. What prevented success? Where could you have caught it earlier? Suggest one change to prevent a repeat.
6. You may fix a broken link if you know its target, combine duplicates with identical meaning and remove completed work from `STATE.md` and plans when files or checks confirm completion. Submit other proposals for approval.
7. End with the changes and decisions left to the owner. One line is enough if nothing is disputed. Do not create a separate review log.
