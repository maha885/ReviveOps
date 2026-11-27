# How Kiro was used in ReviveOps

ReviveOps (Resurrection category) was built spec-first with Kiro. Kiro wrote most of the backend, the hosted-demo mode and the public GitHub scan. Specs, steering documents, an agent hook and property-based tests shaped how it worked. Some parts were written with other AI assistance; they are listed under "Division of work" so judges can see exactly what is what.

## Kiro apps used
- **Kiro IDE** was the main environment: spec mode with supervised edits, the integrated terminal, and diff review before accepting every change.
- **Kiro CLI** was also used during development. The IDE was better for reviewing diffs and running specs task by task; the CLI suited quick terminal-side work.
- Kiro Web and Kiro Crew were not used.

## Spec-driven development
Three specs live in `.kiro/specs/`, each with `requirements.md`, `design.md` and `tasks.md`:
- `reviveops/`: the core product (scanner, scoring, checklist, persistence, report).
- `hosted-demo/`: a restricted demo mode (HTTP 403 for any path except the bundled demo, `/api/config`, cleanup, SPA serving, Docker packaging). `tasks.meta.json` records Kiro's execution history for it.
- `public-scan/`: scan any public GitHub repository by URL. It has a threat model (nothing executed, only GitHub's archive host contacted, size, time and rate bounded). The design chooses a zip download over `git clone` and lists a property-based testing strategy. Kiro implemented it in four reviewed groups, with a commit after each.

What spec-driven development gave me compared with prompting freehand:
- Every requirement had acceptance criteria, so "done" meant tests passing against them, not "it looks right".
- Kiro asked for clarification when my task wording was inconsistent. For example, I said "first five tasks" but listed four items, and it asked whether to include `download.py`. A freehand prompt would have silently guessed.
- Working in small task groups made each diff reviewable, and the git history shows the steps.

## Steering documents
- `product.md`: product principles. Local-first, explainable, safe by default (inspect and recommend, never run repository commands), honest about heuristics.
- `tech.md`: stack conventions.
- `deployment.md`: hosted-demo rules. Demo mode must refuse server filesystem paths, storage is ephemeral, and nothing from a scanned repository is executed.
- The strongest effect was the "safe by default" principle. It shows up in the code as a scanner that never executes scanned content, a Revive action that writes only to a copy, and a public scan that only contacts `codeload.github.com`.

## Agent hooks
- `.kiro/hooks/pytest-on-save.json` runs the backend test suite whenever a backend Python file is saved. Scanner, scoring, revive and public-scan changes get immediate feedback instead of failing later in review.

## Custom agents
- I also used a custom agent in Kiro during development. It was set up for this project's conventions so repeated tasks, such as implementing a spec task group and then running the tests, started from the same context.

## Property-based testing (Hypothesis)
- `backend/tests/test_github_url.py`: for generated valid owner/repo names the parser round-trips. For generated strings containing any forbidden element (other host, `http`, userinfo, port, `..`, extra segments) it always rejects. Accepted output only ever contains `[A-Za-z0-9._-]`.
- `backend/tests/test_archive.py`: for generated zip member names (including `../`, absolute paths, backslashes and drive letters) nothing is ever written outside the destination.
- `backend/tests/test_revive.py::test_plan_properties`: the revival planner is deterministic, never overwrites an existing file, and never emits words that would create new TODO-style findings.
- Why it fits: these are input-validation and security properties, where hand-written unit tests only cover the cases I thought of. The properties stay in the suite as a regression guard for the public-facing scan.

## Not used
- MCP servers and Kiro powers were not used in this project.

## Division of work
- **Kiro:** the foundation, scanner, scoring, checklist, persistence and report; hosted-demo mode (backend, frontend, Docker); the public GitHub scan (parser, safe zip extraction, capped download, rate limiting, API, UI) and their tests.
- **Other AI assistance plus the Kiro editor:** the Revive action and its tests, the score-transparency fix, the Resurrection theme and Overview redesign, the README, the hook file, and the first drafts of the hosted-demo and public-scan specs that Kiro then implemented.
- **Me:** product direction, reviewing and accepting every diff, testing, deployment and submission.

## Links
- Repository: https://github.com/maha885/ReviveOps
- Live demo: https://reviveops-0ig9.onrender.com
