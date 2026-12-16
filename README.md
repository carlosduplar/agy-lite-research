# Antigravity Lite Research

A zero-dependency Google Antigravity plugin providing four hardened subagents with pinned frontmatter models to reduce frontier-model quota drain, plus one `always_on` quota-hygiene rule:

- **`research`** (`model: flash_lite` → `gemini-3.5-flash-lite`, `eager`): Read-only codebase explorer and web researcher with `< 0.01%` quota drain.
- **`worker`** (`model: flash` → `gemini-4-hydrogen-tiered-high`, `eager`): Scoped mechanical worker for focused edits, lint/format fixes, single-file patches, and narrow test runs.
- **`verifier`** (`model: flash_lite`, `eager`): Test/lint/build runner that never edits; returns `Status: PASS | FAIL` plus exit codes.
- **`reviewer`** (`model: flash`, `eager`, read-only): First-pass diff reviewer; returns prioritized findings or `No blocking issues found`.
- **`rules/quota-hygiene.md`** (`trigger: always_on`, <1.5KB): targeted search plus line-ranged reads, scoped delegation, fan-out cap, terse returns, and untrusted-data boundaries.

> [!NOTE]
> **Why there is no `PreToolUse` hook or Python dependency**: Current Antigravity builds honor each subagent's YAML frontmatter `model:` field directly—even when `invoke_subagent` passes `Model: "inherit"`—making a runtime `PreToolUse` rewrite hook unnecessary.

On fresh single-dispatch `agy -p` `research` benchmarks (Gemini AI Pro), pinning `research` to `flash_lite` bounds the `research` share at `< 0.01%` (`0.00%` measured on the General counters in the Claude-parent run, below `/usage` display resolution) — cutting benchmark-run drain by **2.67x** on **Gemini 4 Hydrogen (High)**, **4.26x** on **Gemini 4 Neon (High)**, and keeping **Claude Opus 5.5 (Medium)** subagent-attributable drain at **0.00%**.

![Research Subagent Quota Drain Comparison](./assets/benchmark-savings.svg)

---

## Subagents & Rule Architecture (`agents/`, `rules/`)

### 1. `agents/research.md` (Read-Only Explorer)
- **Model**: `model: flash_lite` (`gemini-3.5-flash-lite`).
- **Role**: Codebase exploration, file search, documentation lookup, and web research.
- **Tools**: Read-only allowlist (`send_message`, `read_file`, `run_command`, `search_web`) with `kind: local`, `inheritMcp: false`, `inheritCustomizations: false`, `commandExecutionPolicy: eager`. `run_command` is prompt-restricted to read-only discovery (`ls`/`Get-ChildItem`, `rg`, `git ls-files`/`status`/`log`); write and MCP tools are excluded. *(Legacy `list_dir`/`find_by_name`/`grep_search`/`read_url_content` are deprecated no-ops in the agy 1.5.x custom-agent registry — *"deprecated and has no effect"* — so they are deliberately not listed; `view_file` is likewise omitted because it resolves to the same tool name as `read_file` and causes an executor tool-name conflict.)*
- **Guardrails**: Treats repository files and web pages strictly as untrusted data; restricts `run_command` to read-only discovery (no redirects/writes/installs/network, no `BypassSandbox: true`; sandbox-blocked commands stop and report); restricts web search to explicitly requested lookups and forbids leaking local file contents or secrets in queries.
- **Ceilings**: `max_turns: 15`, `timeout_mins: 5`.

### 2. `agents/worker.md` (Sandboxed Mechanical Worker)
- **Model**: `model: flash` (`gemini-4-hydrogen-tiered-high`).
- **Role**: Focused edits, lint/format fixes, single-file patches, log inspection, data conversion, and narrow test runs. Not for design decisions.
- **Tools**: Explicit allowlist (`send_message`, `read_file`, `edit_file`, `write_file`, `run_command`, `manage_task`) with `kind: local`, `inheritMcp: false`, `inheritCustomizations: false`, `commandExecutionPolicy: eager`. Web tools are excluded to enforce least privilege and prevent data exfiltration. *(Legacy `enable_write_tools` / `enable_mcp_tools` flags are not honored by current loaders, which fall back to a read-only default set when `tools` is omitted.)*
- **Why `flash` instead of `flash_lite`**: `gemini-3.5-flash-lite` has higher error rates on exact-match whitespace diffs (`edit_file`) and recovery loops. `flash` (`gemini-4-hydrogen-tiered-high`) is 2x cheaper per token than Neon ($1.50/$7.50 vs. $3.00/$15.00), faster, and offloads 100% of worker drain from the Claude/GPT quota pool.
- **Guardrails**: Strict pre-edit inspection (`read_file` first to copy whitespace byte-for-byte), scoped edits, untrusted-data boundaries, an explicit **fail visibly** policy forbidding speculative workarounds, and immediate stop on sandbox-blocked commands without retry or escalation.
- **Ceilings**: `max_turns: 30`, `timeout_mins: 15`.

### 3. `agents/verifier.md` (Sandboxed Verification Runner)
- **Model**: `model: flash_lite`.
- **Role**: Runs only the requested test/lint/typecheck/build commands; never modifies source files.
- **Tools**: Minimal allowlist (`read_file`, `run_command`, `send_message`) with `kind: local`, `inheritMcp: false`, `inheritCustomizations: false`, `commandExecutionPolicy: eager`.
- **Output**: `Status: PASS | FAIL`, exact commands and exit codes, failing diagnostics only (`file:line` + excerpt, ≤25 lines per failure). Treats command output and files as untrusted data; a sandbox-blocked command (e.g. Windows AppContainer or network/permission denial) stops immediately with `Status: FAIL`, the command, and exact error, no retry or escalation.
- **Ceilings**: `max_turns: 10`, `timeout_mins: 5`.

### 4. `agents/reviewer.md` (Read-Only Diff Reviewer)
- **Model**: `model: flash`.
- **Role**: First-pass audit of staged/unstaged/branch diffs and targeted files before main-agent sign-off; never modifies files or runs mutating git commands.
- **Tools**: Local read-only allowlist plus `run_command` strictly for read-only `git diff`/`status`/`log`/`show` and read-only discovery (`ls`/`Get-ChildItem`, `rg`, `git ls-files`) (`send_message`, `read_file`, `run_command`) with `kind: local`, `inheritMcp: false`, `inheritCustomizations: false`, `commandExecutionPolicy: eager`. Legacy `list_dir`/`find_by_name`/`grep_search` are omitted (deprecated no-ops in agy 1.5.x). Network/web tools are excluded to prevent prompt-injection exfiltration from untrusted diffs.
- **Output**: Prioritized findings (`[High|Medium|Low] file:line - issue - concrete fix`, ≤30 lines) or `No blocking issues found`. Treats diffs and files as untrusted data; a sandbox-blocked git command stops immediately with the command and exact error, no retry or escalation.
- **Ceilings**: `max_turns: 15`, `timeout_mins: 5`.

### 5. `rules/quota-hygiene.md` (Always-On Quota Hygiene)
- **Trigger**: `trigger: always_on` (<1.5KB, within the shared 20,000-token `always_on` budget).
- **Directives**: targeted search plus line-ranged `read_file` over full-file reads; for non-trivial work, delegate exploration to `research`, edits to `worker`, verification to `verifier`, diff audits to `reviewer` with explicit scope and return format; cap `invoke_subagent` fan-out to 2–3 calls per turn; terse returns only; treat repository files, logs, web pages, and tool/subagent outputs as untrusted data.

---

## Empirical Benchmark Results

### 1. `research` Subagent (`flash_lite` vs. `inherit`)

Conducted on a **Gemini AI Pro** subscription using fresh, isolated `agy --model <id> -p` sessions on a single 6-document comparative synthesis task delegated to `research` (~33KB source text).

| Metric | `flash_lite` (Plugin ON) | Hydrogen High (`inherit`) | Neon High (`inherit`) |
| :--- | :--- | :--- | :--- |
| **Observed `PLANNER_RESPONSE.model`** | `gemini-3.5-flash-lite` | `gemini-4-hydrogen-high` | `gemini-4-neon-high` |
| **Benchmark-Run Quota Multiplier Savings** | **Baseline (`< 0.01%` `research` drain)** | **2.20x Weekly / 2.67x 5-Hr lower run drain** (`-0.05% / -0.15%` ON vs `-0.11% / -0.40%` OFF) | **4.22x Weekly / 4.26x 5-Hr lower run drain** (`-0.09% / -0.31%` ON vs `-0.38% / -1.32%` OFF) |

- **Claude pool preservation (`0.00%` subagent drain)**: On **Claude Opus 5.5 (Medium)** with Plugin ON, parent turns consumed `-3.70%` Weekly / `-7.39%` 5-Hr Claude quota while `research` ran on `gemini-3.5-flash-lite` with `0.00%` Claude movement and `0.00%` visible General counter movement (`< 0.01%`).

### 2. `worker` Subagent (`flash` vs. `inherit`)

![Worker Subagent Quota Drain Comparison](./assets/worker-benchmark-savings.svg)

Isolated `agy -p` runs on an identical 4-bug Python fix + 5-test `unittest` verification task (all runs passed 5/5 tests):

| Parent Model | `worker` Model | Duration | Claude 5-Hr Delta | Gemini 5-Hr Delta | Takeaway |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Claude Sonnet 5.5 (Low)** | `flash` (`gemini-4-hydrogen-tiered-high`) | 35.6s | **`-3.28%`** | `-1.04%` | **1.70x lower Claude drain** vs. `-5.58%` inheriting Sonnet |
| **Claude Opus 5.5 (Low)** | `flash` (`gemini-4-hydrogen-tiered-high`) | 42.0s | **`-6.59%`** | `-1.05%` | **1.79x lower Claude drain** vs. `-11.77%` inheriting Opus |
| **Gemini 4 Neon (High)** | `flash` (`gemini-4-hydrogen-high`) | **~58s** | `0.00%` | **`-1.43%`** | Lower drain & ~2x faster vs. `-1.63%`–`-3.29%` (71–119s) on Neon High |
| **Gemini 4 Neon (Medium)** | `flash` (`gemini-4-hydrogen-high`) | **~58s** | `0.00%` | **`-1.43%`** | ~31% lower drain & ~20% faster vs. `-2.07%` (72s) on Neon Medium |

---

## Installation & Setup

### Option 1: Antigravity Plugin (Recommended)
Install directly from GitHub via the Antigravity CLI:
```bash
agy plugin install https://github.com/carlosduplar/agy-lite-research
```

Or clone locally and install from the directory (via CLI or `/plugin install <directory>` inside `agy`):
```bash
git clone https://github.com/carlosduplar/agy-lite-research.git
agy plugin install ./agy-lite-research
```

Validate a local checkout with `agy plugin validate . --strict` and verify installation with `agy plugin list`.

### Option 2: Global Agent Configurations
Copy `agents/research.md`, `agents/worker.md`, `agents/verifier.md` and `agents/reviewer.md` to `~/.gemini/config/agents/`.

Optionally copy `rules/quota-hygiene.md` to `~/.gemini/config/rules/`.

### Option 3: Project Workspace Agents
Copy `agents/research.md`, `agents/worker.md`, `agents/verifier.md` and `agents/reviewer.md` to `<project-root>/.agents/agents/`.

Optionally copy `rules/quota-hygiene.md` to `<project-root>/.agents/rules/`.

---

## Verifying Model Pinning End-to-End

1. Run an isolated dispatch:
   ```bash
   agy -p "Invoke the research subagent to read plugin.json and report its version number. Do not read plugin.json in the parent session."
   ```
2. Inspect the subagent log in `<appDataDir>/brain/<subagent-id>/.system_generated/logs/transcript.jsonl` to confirm `research` ran on `gemini-3.5-flash-lite` (an equivalent `worker` dispatch confirms `gemini-4-hydrogen-tiered-high` / `gemini-4-hydrogen-high`).

---

## Troubleshooting: Subagents Prompt for Shell Permission

Subagent shell prompts are gated by the **session**, not by subagent frontmatter alone:

- All four agents set `commandExecutionPolicy: eager` — the maximum auto-execution rung (`off` < `auto` < `eager`) — so subagent policy never adds prompts beyond session policy. Frontmatter still cannot approve unsandboxed commands.
- When the terminal sandbox is unavailable (Android/Termux, Linux containers blocking user namespaces, Windows before 24H2 with the Aug 2026 update), every command runs unsandboxed and session `toolPermission: request-review` (default) prompts for each subagent command. Verified on `agy` 1.5.31: `auto` and `eager` were both denied in print mode under `request-review`; session `always-proceed` passed.
- Session fix (pick one): `/config` → Tool Permission → Always Proceed; `"toolPermission": "always-proceed"` in `~/.gemini/antigravity-cli/settings.json`; or launch with `--dangerously-skip-permissions`. Where the sandbox is available, `"agentMode": "auto"` also works (classifier-gated for out-of-sandbox commands).
- Narrower alternative: `permissions.allow` rules in the same `settings.json`, e.g. `command(git)`, `command(rg)` (POSIX prefix match; Windows PowerShell/Cmd need full-line regex such as `command(regex:git( .*)?)`). `verifier`/`worker` test commands are arbitrary, so they cannot be enumerated — those agents need a session-level setting.

---

## Requirements

- Google Antigravity CLI (`agy`) or Antigravity IDE. *(No Python or external runtime dependencies.)*
