---
name: rex-worker-dispatch
description: >-
  Orchestrate parallel, long-running, or remote-host tasks from Antigravity
  using either the native orchestrator (invoke_subagent / run_workflow) or
  external CLI workers (pi default, traecli optional) in Rex terminal panes.
  Use when routing tasks across local subagents, multi-stage workflows,
  isolated worktrees, or visible Rex panes with reactive watchdogs.
---

# Rex Worker Dispatch

Orchestrate parallel, long-running, or remote-host tasks using either **Antigravity Native Orchestrator** (subagents and workflows) or **Rex CLI Workers** (`pi` by default, `traecli` optionally) in dedicated Rex panes.

## When to Use & Backend Selection

Choose the execution backend based on task shape:

| Task Shape | Recommended Backend | Primary Tools |
| :--- | :--- | :--- |
| 1–4 parallel local coding, research, review, or test-fix tasks (no visible terminal needed) | **Backend A — Native Subagent** | `define_subagent`, `invoke_subagent`, `send_message` |
| >4 fan-out tasks or staged multi-step pipelines where orchestration logic is code | **Backend A — Native Workflow** | `run_workflow` |
| Tasks needing visible Rex panes for live observation/intervention, remote SSH/host ops, existing interactive Rex tabs, or external CLI tooling/quotas | **Backend B — Rex CLI Worker** | `rex` + `pi` / `traecli` |

### Routing Rules

1. **Honor explicit user preference**: If the user specifies native subagents/workflows or Rex/`pi`/`traecli`, follow that choice.
2. **Default local tasks to Native Orchestrator**: Pure local coding, refactoring, research, and code review default to Backend A.
3. **Default terminal/remote tasks to Rex CLI Worker**: Visible-pane monitoring, remote-host/SSH operations, or external-CLI tasks default to Backend B.
4. **Hybrid orchestration**: You may combine both in one task (e.g., native subagents for local code changes + a Rex worker for remote verification) and aggregate results in the main session.

## Shared Prompt Contract & Red Lines

Every dispatched worker (native or Rex) must receive:

- **Scope**: Exact repository/worktree, branch, target files, and acceptance checks.
- **Red lines**:
  - Never self-approve or merge MRs/PRs.
  - Never print secrets, tokens, passwords, or private IPs in prompts, terminal output, or reports.
  - Never bypass MFA, authentication prompts, or access controls.
  - Stay strictly within the assigned scope.
- **Deliverable**: Structured summary returned directly (Backend A) or written to an explicit report path (Backend B, e.g., `<appDataDir>/brain/<conversation-id>/scratch/`).

## Backend A: Native Orchestrator (Subagent / Workflow)

- **Dispatch & reuse**:
  - Use `invoke_subagent` for ad-hoc tasks; use `define_subagent` for reusable specialized roles.
  - Follow up on an existing task via `send_message` with its `conversationId` rather than spawning a duplicate subagent.
- **Large fan-out / pipelines**: Use `run_workflow` (read the `run-workflow` skill before writing a workflow script).
- **Workspace isolation**: Always set `Workspace: "share"` or `"branch"` when concurrent subagents edit the same repository; keep `"inherit"` for read-only research or review.
- **Reactive completion**: Native subagents notify automatically when done or blocked — **NEVER** set a `schedule` watchdog for them.
- **Model tiering**: Use `Model: "flash_lite"` or `"flash"` for simple search/summaries/checks, `"inherit"` for standard coding, and `"pro"` for complex design or debugging.
- **Cleanup**: Integrate or merge edits first, then call `manage_subagents` (`kill`) to release isolated workspaces.

## Backend B: Rex CLI Worker (`pi` / `traecli`)

### Rex CLI Prerequisites & Pitfalls

Always pass `BypassSandbox: true` in `run_command` when invoking `rex` on macOS so it can reach the Rex daemon.

1. **Inspect session windows and blocks** (run `rex whoami --json` first if `<session_id>` is unknown):
   ```sh
   rex window list --session <session_id> --json
   ```
2. **Create a dedicated `workers` tab** for the first worker (`workers` is a positional label argument—NEVER pass `--label`):
   ```sh
   rex window new -s <session_id> workers --cwd <cwd> --keep-open --focus=false --json -- sh -c '...'
   ```
3. **Split parallel workers** inside the same `workers` tab using the first worker's `<anchor_block_id>`:
   ```sh
   rex split -b <anchor_block_id> --cwd <cwd> --keep-open --focus=false --json -- sh -c '...'
   ```
4. **Capture worker output** (NEVER pass `--lines` or `--tail` to `rex capture`):
   ```sh
   rex capture -b <block_id> | tail -n 60
   ```
5. **Close finished worker panes immediately** once output/reports are verified:
   ```sh
   rex block close <block_id>
   ```
6. **Follow up in existing interactive tabs** (NEVER close the user's own interactive tabs):
   ```sh
   rex send -b <block_id> '<prompt>' && rex send-key -b <block_id> enter
   ```

### Prompt File Pattern

Before launching each Rex worker `w<N>`, write a structured prompt file to:

```text
<appDataDir>/brain/<conversation-id>/scratch/w<N>-prompt.txt
```

Include **Scope**, **Red lines**, and **Report path** (for `pi`, explicitly instruct writing external reports via `bash` or writing inside `<cwd>` and copying to the destination).

### Worker CLI Templates

#### `pi` (Preferred Default)

Always invoke `"$HOME/.local/bin/pi"` because non-login `sh -c` lacks `~/.local/bin` in `PATH`:

```sh
"$HOME/.local/bin/pi" --mode json -p "Read and execute <scratch_prompt_file>" 2>&1
```

- `--mode json` streams live JSON events; completion is signaled by `{"type":"agent_settled"}`.
- `pi`'s `write` tool is scoped to its `cwd`. Instruct `pi` in the prompt to save external reports via `bash` or write inside the workspace and copy to the archive/report path.

#### `traecli` (Optional)

Omit `-m` to use the default model:

```sh
traecli exec --skip-git-repo-check --dangerously-bypass-approvals-and-sandbox -C <cwd> - < <scratch_prompt_file>
```

### Reactive Watchdog & Dual-Model Cost Control

- **Never poll in a `sleep` loop.** After launching Rex workers, schedule a one-shot watchdog with `schedule` (`DurationSeconds: 180–480`, tuned to expected task duration) and end the turn so execution resumes reactively.
- On each watchdog wakeup: run `rex capture -b <block_id> | tail -n 60` for active workers, verify settled workers (`{"type":"agent_settled"}` + report file), close finished panes immediately, and re-schedule if any worker is still running.
- **Dual-model cost control**: When operating in Antigravity plan/execute mode, hand off routine watchdog monitoring loops to the execution model via `exit_plan_mode`. Only escalate back via `enter_plan_mode` on blockers, repeated failures, or design decisions.

### Concurrency, Isolation & Hygiene

- **Remote hosts**: Enforce a single SSH writer per remote SSH block/host; never run concurrent writers against the same remote target.
- **Local coding**: Parallel Rex workers are allowed only in isolated local git worktrees (e.g., `git worktree add /tmp/<wt> -b <branch>`).
- **Pane hygiene**: ALWAYS close finished worker panes immediately with `rex block close <block_id>` after capturing their result. Never close the user's interactive tabs.
