# Curated ECC + `pptx` Skill + Token Budget Optimization for Antigravity

Extend your Antigravity setup with:
1. **[Everything Claude Code (ECC)](https://github.com/affaan-m/ECC)** — pruned to **58 core + Python + Web/TS/React skills**, **27 adapted subagents**, **99 slash workflows**, and a single **4.4 KB** Antigravity-harmonized `rules/AGENTS.md`.
2. **[Anthropic `pptx` Skill](https://github.com/anthropics/skills/tree/main/skills/pptx)** — full PowerPoint creation, editing, and validation skill (`~/.gemini/config/skills/pptx/`).
3. **Token Budget Hygiene** — stays well inside Antigravity's **20,000-token `Rules`** budget and **20,000-token `Other Customizations`** budget (Skills + Subagents + MCP Tools) so zero skills or MCP tools get silently excluded.

---

## Why Prune ECC for Gemini Flash / Hydrogen?

Antigravity enforces two separate **20,000-token** context budgets:
- **`Rules` (20,000 tokens):** Global + plugin rules (`GEMINI.md`, `AGENTS.md`, `plugins/*/rules/`).
  - Full ECC `rules/` is **288 KB (~72,000 tokens)** across 20 languages — **3.6× over budget**, which crowds out your Flash guardrails.
  - Consolidating only `rules/common/` into a single Antigravity-native **`plugins/ecc/rules/AGENTS.md` (4.4 KB)** keeps total global rules around **~5,800 tokens (29%)**.
- **`Other Customizations` (20,000 tokens):** Shared across **Skills + Subagents + MCP Tools**.
  - Full ECC installs **161–328 skills** + **72 subagents** (`~22k+` tokens by itself), pushing `Other Customizations` past 100% and causing Antigravity to exclude skills and MCP tools.
  - Pruning ECC to **58 active skills + 27 subagents** uses only **~7,775 tokens**, leaving plenty of room for your MCP servers (`code-review-graph`, Cloudflare, etc.) and other active plugins.

> [!TIP]
> **Toggle off unused built-in Science plugins (`genomics`, `structural-biology`, `chemistry`, `scientific-literature`, `science-overview`)** in **Settings > Customizations** whenever you aren't doing bioinformatics/chemistry work. That saves another **~6,200+ skill tokens** plus `structure_viewer_mcp` and keeps `Other Customizations` near **~70% (0 excluded items)**.

---

## Quick Paste Prompt — Setup `pptx` + Curated `ECC`

> **How to use:** Copy everything below the line and paste it into an Antigravity conversation (works alongside [PROMPT.md](PROMPT.md) or [PROMPT_HYDROGEN.md](PROMPT_HYDROGEN.md)).

---

Install Anthropic's `pptx` skill and a curated, token-budget-safe `affaan-m/ECC` Antigravity plugin globally on this machine:

### Part 1: Install the `pptx` Skill (`~/.gemini/config/skills/pptx/`)

1. Sparse-clone `skills/pptx` from `https://github.com/anthropics/skills.git` into a temporary folder and copy it to `~/.gemini/config/skills/pptx/` (preserving `SKILL.md`, `LICENSE.txt`, and `scripts/`), then delete the temporary clone.
2. Verify `~/.gemini/config/AGENTS.md` includes `- **PowerPoint / presentations (\`.pptx\`, \`.potx\`, "slides", "deck")** → read \`pptx\` skill` under `### Auto-Activation Rules`.

### Part 2: Install Curated ECC Plugin (`~/.gemini/config/plugins/ecc/`)

1. Clone `https://github.com/affaan-m/ECC.git` into a temporary folder and run `npm install --ignore-scripts --no-audit --no-fund`.
2. Run ECC's Antigravity installer with `ANTIGRAVITY_RUNTIME=cli` and `ECC_DISABLED_MCPS=ecc-memory` (keeping your existing `hooks.json` untouched):
   ```powershell
   $env:ECC_DISABLED_MCPS = "ecc-memory"
   $env:ANTIGRAVITY_RUNTIME = "cli"
   node scripts/install-apply.js --target antigravity-home --modules rules-core,agents-core,commands-core,platform-configs,workflow-quality,framework-language,database,security --no-hooks --json
   ```
   *(On macOS/Linux, run the same `node` command with `ECC_DISABLED_MCPS=ecc-memory ANTIGRAVITY_RUNTIME=cli`.)*
3. Remove the temporary ECC clone after install.

### Part 3: Prune ECC to Core Engineering + Python + Web/TS/React Stack

1. **Prune `~/.gemini/config/plugins/ecc/skills/`** to keep only these **58** skills (remove all unused language/niche/deprecated skills such as Perl, Ruby, PHP, C++, C#, F#, Rust, Go, Java/Quarkus, Godot, Swift, Vue/Angular, HIPAA/healthcare, Web3, and `continuous-learning`):
   - **Core / Workflow / Review / DB / Security (39):** `agent-introspection-debugging`, `agent-self-evaluation`, `api-design`, `architecture-decision-records`, `backend-patterns`, `browser-qa`, `codebase-onboarding`, `coding-standards`, `context-budget`, `continuous-learning-v2`, `contract-first`, `conventional-commit-review`, `council`, `database-migrations`, `delivery-gate`, `e2e-testing`, `error-handling`, `eval-harness`, `git-workflow`, `hookify-rules`, `inherit-legacy-style`, `intent-driven-development`, `iterative-retrieval`, `mcp-dependency-review`, `mcp-server-patterns`, `plan-canvas`, `plankton-code-quality`, `postgres-patterns`, `prisma-patterns`, `production-audit`, `redis-patterns`, `rules-distill`, `safety-guard`, `santa-method`, `security-review`, `security-scan`, `strategic-compact`, `tdd-workflow`, `verification-loop`
   - **Python Stack (8):** `python-patterns`, `python-testing`, `fastapi-patterns`, `django-patterns`, `django-tdd`, `django-security`, `django-verification`, `django-celery`
   - **Web / TypeScript / React Stack (11):** `typescript-patterns`, `react-patterns`, `react-performance`, `react-testing`, `nextjs-turbopack`, `vite-patterns`, `frontend-patterns`, `frontend-design-direction`, `design-system`, `make-interfaces-feel-better`, `bun-runtime`

2. **Prune `~/.gemini/config/plugins/ecc/agents/`** to keep only these **27** adapted subagents:
   `architect`, `build-error-resolver`, `code-architect`, `code-explorer`, `code-reviewer`, `code-simplifier`, `comment-analyzer`, `commit-reviewer`, `database-reviewer`, `django-build-resolver`, `django-reviewer`, `doc-updater`, `docs-lookup`, `e2e-runner`, `fastapi-reviewer`, `performance-optimizer`, `planner`, `pr-test-analyzer`, `python-reviewer`, `react-build-resolver`, `react-reviewer`, `refactor-cleaner`, `security-reviewer`, `silent-failure-hunter`, `tdd-guide`, `type-design-analyzer`, `typescript-reviewer`

### Part 4: Consolidate ECC Rules Under Budget (`~/.gemini/config/plugins/ecc/rules/AGENTS.md`)

1. Delete all individual `*.md` rule files in `~/.gemini/config/plugins/ecc/rules/` (which total ~288 KB).
2. Create `~/.gemini/config/plugins/ecc/rules/AGENTS.md` with the following concise, Antigravity-harmonized content (~4.4 KB):

```markdown
# Everything Claude Code (ECC) — Antigravity Engineering Rules

These rules complement your global guardrails (`~/.gemini/GEMINI.md` and `~/.gemini/config/AGENTS.md`). In any conflict, your global guardrails win (especially: never remove existing code, read before write, and ask before adding new dependencies).

---

## 1. Agent Orchestration (Antigravity Subagents)

ECC provides 27 specialized agent definitions in `plugins/ecc/agents/` (invocable via `invoke_subagent` or `define_subagent` when needed):

| Agent | Purpose | When to Use |
|---|---|---|
| `planner` | Implementation planning | Complex features, architectural refactors |
| `architect` | System design | Architectural decisions, trade-offs |
| `tdd-guide` | Test-driven development | New features, bug fixes |
| `code-reviewer` | Code review | Immediately after writing/modifying code |
| `security-reviewer` | Security analysis | Auth, input handling, DB queries, APIs, payments |
| `build-error-resolver` | Fix build/type errors | When build or typecheck fails |
| `e2e-runner` | End-to-end testing | Critical user flows |
| `refactor-cleaner` | Dead code audit | Safe cleanup (still ask user before deleting) |
| `doc-updater` | Documentation sync | Updating docs after changes |

### Parallelism & Delegation Completion Contract

- Run independent read/analysis/review subagents in parallel where helpful.
- **Your final message is the deliverable.** Never end a turn saying "waiting for background agents" — wait for child subagents, integrate their results, then answer.
- **Decompose only when needed.** Do not spawn subagents for simple single-file edits.

---

## 2. Development Workflow

1. **Research & Reuse First**: Check the existing codebase, standard library, native platform APIs, and already-installed dependencies before writing new code. Ask the user before introducing any new third-party package.
2. **Plan Before Coding**: Outline affected files, steps, dependencies, and risks before making changes.
3. **Test-Driven Fixes & Features**: Write/update tests first (`RED` → `GREEN` → `IMPROVE`), targeting >= 80% coverage across unit, integration, and critical E2E flows. Use the Arrange-Act-Assert (`AAA`) pattern and descriptive behavior-based test names.
4. **Verify & Review**: Run builds, linters, and tests after every edit. Review diffs for security, quality, and regressions before finishing.

---

## 3. Coding Style & Design Patterns

- **Immutability**: Prefer creating updated copies (`spread`, `map`, `filter`) over mutating existing objects/arrays in place unless local performance or framework APIs require mutation.
- **Simplicity (KISS / DRY / YAGNI)**: Prefer the simplest working solution; extract shared helpers only when repetition is real (not speculative).
- **Focused Files & Functions**: Keep functions small (<50 lines) with shallow nesting (use early returns). Keep source files cohesive (200–400 lines typical, ~800 lines soft ceiling).
- **Error Handling & Validation**: Validate external inputs at system boundaries (schema validation when available). Handle errors explicitly; never silently swallow errors or leak internal details to clients.
- **Consistent Envelopes & Abstractions**: Use repository/service boundaries where appropriate and consistent API response shapes (`status`/`data`/`error`/pagination metadata).

---

## 4. Code Review & Security Checklist

**Severity Levels**:
- `CRITICAL` (Security vulnerability or data loss) → **BLOCK**, fix immediately
- `HIGH` (Bug, missing error handling, race/N+1, missing tests) → **WARN**, resolve before completion
- `MEDIUM` (Maintainability concern) → **INFO**
- `LOW` (Minor style note) → **NOTE**

**Mandatory Security Checks before completing changes**:
- No hardcoded secrets (API keys, passwords, tokens, connection strings)
- All user/external inputs validated; SQL queries parameterized; HTML output sanitized
- AuthN/AuthZ and CSRF checks enforced on protected/state-changing paths
- No debug `console.log` statements or exposed secrets in logs
- Check callers of any buggy shared function (fix root cause, not symptom)

---

## 5. Git Workflow

- Use conventional commit messages when committing: `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`, `perf:`, `ci:`.
- For PRs, review full branch diff (`git diff [base]...HEAD`) and include a concrete test plan.
```

3. Update `~/.gemini/config/plugins/ecc/plugin.json`:
```json
{
  "name": "ecc",
  "displayName": "Everything Claude Code (ECC)",
  "description": "ECC - The Agent Harness Operating System for Antigravity (58 curated skills, 27 specialized agents, slash workflows, and engineering rules)",
  "version": "2.2.3",
  "author": {
    "name": "Affaan Mustafa",
    "url": "https://x.com/affaanmustafa"
  },
  "homepage": "https://ecc.tools",
  "repository": "https://github.com/affaan-m/ECC"
}
```

4. Verify counts (`58` ECC skills, `27` ECC agents, `1` consolidated `rules/AGENTS.md`, `0` skill collisions, and existing `GEMINI.md`/`hooks.json` intact), and give `[ecc](customization://ecc)` plus toggle links for any unused built-in plugins (`genomics`, `structural-biology`, `chemistry`, `scientific-literature`, `science-overview`).
