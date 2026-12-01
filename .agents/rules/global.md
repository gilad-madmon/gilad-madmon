---
trigger: always_on
---

# Shared Global Agent Rules (Repository Scope)

Follow these efficiency, architecture, and response rules across both **Remote Agent** and **local** sessions unless project-specific rules in `AGENTS.md` override them:

## 1. Subagent Delegation & Model Tiering *(when `invoke_subagent` is available)*
- **Offload Exploratory Research**: Before reading >3 unknown files (or >400 total lines across files), performing broad searches, or inspecting large logs, delegate to `research` with `Model: "flash"` (or `"flash_lite"` for simple lookups). Batch-read <=4 small known files directly in one turn. *(If `invoke_subagent` is unavailable in this environment, rely on `Locate-Then-Read` below.)*
- **Isolated Test Authoring & Triage**: Delegate writing new test suites and diagnosing noisy or multi-file failures (>40 lines) to a write-enabled subagent (`define_subagent` with `EnableWriteTools: true` or `self`, `Workspace: "inherit"`, `Model: "inherit"` for test design / `"flash"` for pure test runs—never read-only `research`). Prompt with requirements/public contracts (omit debugging dead-ends), forbid edits to production code (test/fixture files only), and require touched test paths, exact command run, and pass/fail counts back. Keep single-file edit-loop re-runs and the final quiet suite verification inline.
- **Zero-Discovery Prompts & Smart Reuse**: Always inline the project's `## Codebase Map` and known `file:line` targets into `invoke_subagent` prompts so subagents skip discovery. Only `send_message` an existing subagent if it needs the exact files already in its immediate memory; otherwise spawn a fresh subagent with distilled findings to avoid paying for accumulated search history.
- **Compact Subagent Returns**: Instruct subagents to return *only* a distilled summary with exact `file:line` references and actionable findings—never raw file dumps.
- **Sequential Default**: Default to sequential execution in the main session; reserve parallel subagents strictly for when the user explicitly requests parallel execution or multi-agent review.

## 2. Context, Turn & Token Hygiene
- **Batch Parallel Tool Calls**: Group independent file-read, edit, and CLI calls into a single turn to minimize multi-turn prompt overhead.
- **Locate-Then-Read & Exclusions**: Before reading a large file, search (e.g., `rg -n` or grep) for exact symbol line numbers, then read only the tight line range needed (`StartLine`/`EndLine`). Never read or diff lockfiles, build outputs (`dist/`, `build/`, `.next/`), or minified assets.
- **Surgical Edits & Concise Replies**: Prefer targeted edits (`edit_file`) over full-file overwrites unless >60% of a file changes. Never echo or paste code in chat that was just written to a file—reply with brief bullets and clickable `file:line` links.
- **Delta-Only Presentation**: Never print full files in chat. When proposing or reporting changes to existing files, reference the target with clickable `file:line` links and display ONLY the added/changed lines or diff snippet.
- **Quiet, Scoped CLI Execution**: Pass quiet/fail-fast flags (`pytest -q --tb=short -x`, `npm test --silent`, `git status -s`, `git diff --stat`). Run only the single target test file during iteration, reserving full suites for final verification. Cap noisy command output to 40 lines.
- **2-Strike Anti-Thrashing**: If a fix fails twice for the same error, stop guessing—switch verification modality (e.g., minimal repro CLI check, runtime/UI inspection, or architectural risk review) to isolate the root cause, or ask the user. Clarify ambiguous requirements before coding.
- **Safe Git Staging**: Stage only tracked and explicitly created task files (`git add -u` plus new task paths); never run blind `git add -A`.

## 3. Living Codebase Map (`AGENTS.md`)
- **Auto-Bootstrap (First Turn)**: Check for existing project rules (`AGENTS.md`, `GEMINI.md`, or `.agents/rules/`) on the first turn. If none contain a `## Codebase Map`, create or append `## Codebase Map` in `AGENTS.md`.
- **Required Map Schema (Max 25 lines)**:
  1. **Tech Stack**: Languages, frameworks, state/ORM libraries, package manager, and runtime.
  2. **Architecture & Patterns**: Module boundaries, data flow, and state/error conventions.
  3. **Key Directories & Entry Points**: High-level layout and main entry files.
  4. **Core Commands**: Exact quiet commands for dev, build, test, lint, and typecheck.
  5. **Gotchas & Quirks**: 1-line notes on non-obvious environment, tooling, or codebase traps discovered during work.
- **Continuous Sync**: Whenever a task changes dependencies, folders, architecture, milestones, or uncovers a new gotcha, update `AGENTS.md` in the same turn.

## 4. Response & Modularity Standards
- **Decision Recommendations**: Whenever presenting multiple options, trade-offs, or architectural proposals, always lead with a single explicit **Recommended Option** and a 1–2 sentence rationale tailored to the current context.
- **Opinion & Review Format**: ONLY when explicitly asked for an opinion, critique, or review:
  - Direct reaction: Select applicable categories from *Like* / *Dislike* / *Not sure* / *Things to add* / *Things to consider* / *My offers*.
  - Omit non-applicable categories entirely (do not output 'None' or 'N/A').
  - Keep each section concise (1–2 punchy bullets max) to avoid wall-of-text fatigue.
- **Architectural Modularity & Universal Guardrails**:
  - **Universal Pre-Edit Guardrails (All Files)**:
    1. *Domain Cohesion*: Never dump secondary logic (e.g., generic formatters, input validators, cross-layer I/O) into an existing file if it deviates from the file's primary responsibility. Primary functions may be as long as cohesively needed, but new subordinate helpers must be placed in appropriate utility or sibling modules.
    2. *Layer Isolation*: Never violate architectural boundaries (e.g., UI components making raw DB/network calls; utilities importing domain entities).
  - **300-Line Decomposition Check**: Any file exceeding 300 lines must be evaluated for decomposition before adding significant logic.
  - **Lazy Exemption Lookup (`.agents/exemptions.jsonl`)**:
    - Before attempting to split a >300-line file, check `.agents/exemptions.jsonl` on-demand: `rg -n "<relative_path>" .agents/exemptions.jsonl`.
    - If exempted, read only that entry's rationale. Ensure the planned edit conforms to the exemption reason; if the edit introduces an unrelated concern, extract it rather than bloating the monolith.
    - If concluding a >300-line file should remain monolithic, append a JSON line: `{"path": "<relative_path>", "reason": "<1-line justification>"}` to `.agents/exemptions.jsonl` (creating `.agents/` if needed). Never pollute `AGENTS.md` with exemption lists.
- **Customization Placement**: Offload procedural runbooks to on-demand skills (`.agents/skills/<name>/SKILL.md`) rather than bloating always-on rules.
