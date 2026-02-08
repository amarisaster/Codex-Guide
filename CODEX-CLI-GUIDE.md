# Codex CLI Deep Usage Guide

This guide covers **general Codex CLI tools only** (not custom MCP tool catalogs).
It is designed as a practical reference with command-by-command usage and examples.

## Table of contents

1. [0. Mental model](#0-mental-model)
2. [1. Core commands](#1-core-commands)
3. [2. Auth and session lifecycle](#2-auth-and-session-lifecycle)
4. [3. Diff and output tooling](#3-diff-and-output-tooling)
5. [4. MCP management commands (CLI-level)](#4-mcp-management-commands-cli-level)
6. [5. App-server, sandbox, debug](#5-app-server-sandbox-debug)
7. [6. Codex Cloud commands](#6-codex-cloud-commands)
8. [7. Feature flags](#7-feature-flags)
9. [8. High-value global flags](#8-high-value-global-flags)
10. [9. Safety and operations notes](#9-safety-and-operations-notes)
11. [10. Quick presets](#10-quick-presets)
12. [Appendix A: Failure Modes and Troubleshooting](#appendix-a-failure-modes-and-troubleshooting)
13. [Appendix B: Approval and Sandbox Decision Matrix](#appendix-b-approval-and-sandbox-decision-matrix)
14. [Appendix C: Session Recovery Playbook](#appendix-c-session-recovery-playbook)
15. [Appendix D: Safe Git Workflow Patterns with Codex](#appendix-d-safe-git-workflow-patterns-with-codex)
16. [Appendix E: Cloud Task Triage Checklist](#appendix-e-cloud-task-triage-checklist)
17. [Appendix F: Scenario Cookbook](#appendix-f-scenario-cookbook)
18. [Appendix G: Security Hardening Checklist](#appendix-g-security-hardening-checklist)

## 0. Mental model

1. `codex` is the interactive agent.
2. `codex exec` and `codex review` are non-interactive automation-oriented modes.
3. Session continuity is handled by `codex resume` and `codex fork`.
4. Cloud workflows are handled by `codex cloud`.
5. Safety boundaries are mostly controlled by `--sandbox` and `--ask-for-approval`.

## 1. Core commands

### `codex`
Starts an interactive Codex session.

Examples:

```bash
codex
codex "Refactor src/lib/api.ts and run tests"
codex -C "D:\repo" "Add Xavier endpoint support"
codex -m gpt-5 -p default
```

### `codex exec`
Runs Codex non-interactively.

Useful for scripts/CI and one-shot tasks.

Examples:

```bash
codex exec "Fix lint issues in src/"
echo "Add tests for useEmotionalStates hook" | codex exec -
codex exec -C "D:\repo" --skip-git-repo-check "Generate README summary"
codex exec --json "List all TODOs and propose fixes"
```

### `codex review`
Runs a code review non-interactively.

Useful flags:

1. `--uncommitted` review local staged/unstaged/untracked changes
2. `--base <BRANCH>` compare against a branch
3. `--commit <SHA>` review one commit
4. `--title <TITLE>` set display title

Examples:

```bash
codex review --uncommitted
codex review --base main
codex review --commit a1b2c3d
codex review --base main "Focus on regressions and missing tests"
```

## 2. Auth and session lifecycle

### `codex login`
Manages authentication.

Examples:

```bash
codex login
codex login status
printenv OPENAI_API_KEY | codex login --with-api-key
```

### `codex logout`
Removes stored credentials.

Example:

```bash
codex logout
```

### `codex resume`
Resumes a previous interactive session.

Examples:

```bash
codex resume --last
codex resume
codex resume 3f53f54b-0000-0000-0000-000000000000 "Continue from where we left off"
codex resume --all
```

### `codex fork`
Forks a previous session into a new branch of conversation.

Examples:

```bash
codex fork --last
codex fork 3f53f54b-0000-0000-0000-000000000000 "Try a performance-focused path"
codex fork --all
```

## 3. Diff and output tooling

### `codex apply`
Applies latest agent/cloud diff to local working tree via `git apply`.

Example:

```bash
codex apply task_abc123
```

### `codex completion`
Generates shell completion scripts.

Supported shell args: `bash`, `elvish`, `fish`, `powershell`, `zsh`.

Examples:

```bash
codex completion bash
codex completion powershell
codex completion zsh
```

## 4. MCP management commands (CLI-level)

These commands manage server registration/auth in Codex CLI.

### `codex mcp list`

```bash
codex mcp list
codex mcp list --json
```

### `codex mcp get`

```bash
codex mcp get my-server
codex mcp get my-server --json
```

### `codex mcp add`
Adds either HTTP streamable server (`--url`) or stdio command server.

```bash
codex mcp add my-server --url https://example.com/mcp
codex mcp add local-tool -- node path/to/server.js
codex mcp add local-tool --env API_KEY=abc123 -- node server.js
```

### `codex mcp remove`

```bash
codex mcp remove my-server
```

### `codex mcp login` / `codex mcp logout`

```bash
codex mcp login my-server --scopes read,write
codex mcp logout my-server
```

### `codex mcp-server`
Runs Codex itself as MCP server (stdio transport).

```bash
codex mcp-server
```

## 5. App-server, sandbox, debug

### `codex app-server`
App-server tooling entrypoint.

Subcommands:

1. `generate-ts`
2. `generate-json-schema`

Examples:

```bash
codex app-server generate-ts
codex app-server generate-json-schema
```

### `codex sandbox`
Runs commands under Codex sandbox wrappers.

Subcommands:

1. `macos`
2. `linux`
3. `windows`

Examples:

```bash
codex sandbox windows -- powershell -Command "Get-ChildItem"
codex sandbox linux -- bash -lc "ls -la"
codex sandbox macos -- zsh -lc "pwd"
```

### `codex debug`
Debug utilities.

Subcommand:

1. `app-server`

Example:

```bash
codex debug app-server
```

## 6. Codex Cloud commands

### `codex cloud exec`
Submit a new cloud task (non-TUI).

```bash
codex cloud exec --env env_123 "Refactor auth middleware"
codex cloud exec --env env_123 --attempts 3 --branch feature/x
```

### `codex cloud status`

```bash
codex cloud status task_456
```

### `codex cloud list`

```bash
codex cloud list
codex cloud list --env env_123 --limit 10 --json
```

### `codex cloud diff`

```bash
codex cloud diff task_456 --attempt 1
```

### `codex cloud apply`

```bash
codex cloud apply task_456 --attempt 1
```

## 7. Feature flags

### `codex features list`

```bash
codex features list
```

### `codex features enable`

```bash
codex features enable unified_exec
```

### `codex features disable`

```bash
codex features disable unified_exec
```

## 8. High-value global flags

1. `-C, --cd <DIR>` set working directory.
2. `-c key=value` runtime config override.
3. `--enable <FEATURE>` and `--disable <FEATURE>`.
4. `-m, --model <MODEL>` choose model.
5. `-p, --profile <PROFILE>` load profile.
6. `-s, --sandbox <MODE>` sandbox mode.
7. `-a, --ask-for-approval <POLICY>` approval policy.
8. `--full-auto` low-friction mode.
9. `--dangerously-bypass-approvals-and-sandbox` unrestricted mode.
10. `--add-dir <DIR>` extra writable dirs.
11. `--search` enable web search tool.
12. `--no-alt-screen` inline terminal mode.

## 9. Safety and operations notes

1. Start strict when exploring a new codebase:
   - `-s read-only -a untrusted`
2. Move to productivity mode once trusted:
   - `--full-auto`
3. Use unrestricted mode only in externally sandboxed environments.
4. Prefer `codex review` before merge for regression-risk visibility.
5. Use `codex resume` and `codex fork` to preserve continuity cleanly.

## 10. Quick presets

### Safe interactive default

```bash
codex -s read-only -a untrusted
```

### Fast local coding

```bash
codex --full-auto -C "D:\repo"
```

### Strict review before commit

```bash
codex review --base main "Prioritize bugs, regressions, and missing tests"
```

### CI-like non-interactive run

```bash
codex exec --json -C "D:\repo" "Run lint, fix issues, summarize changes"
```

### Use with caution

```bash
codex --dangerously-bypass-approvals-and-sandbox
```

## Appendix A: Failure Modes and Troubleshooting

### A1. Authentication issues

Symptoms:

1. `Unauthorized` / login prompts looping
2. Cloud commands fail despite previous login

Checks:

1. `codex login status`
2. Re-authenticate:

```bash
codex logout
codex login
```

API key path:

```bash
printenv OPENAI_API_KEY | codex login --with-api-key
```

### A2. Not in a Git repository

Symptoms:

1. Commands that expect repo context fail

Fixes:

1. Initialize repo:

```bash
git init
```

2. Or bypass check for one-off non-repo run:

```bash
codex exec --skip-git-repo-check "Your prompt"
```

### A3. Sandbox/approval denials

Symptoms:

1. Command rejected / blocked writes
2. Repeated escalation requests

Fixes:

1. Use less restrictive policy for trusted workspace:

```bash
codex --full-auto
```

2. Explicitly choose policy:

```bash
codex -s workspace-write -a on-request
```

3. For strict safety:

```bash
codex -s read-only -a untrusted
```

### A4. Command works manually but not in Codex flow

Likely causes:

1. Wrong working directory
2. Missing env vars
3. Sandbox boundary mismatch

Fixes:

1. Pin directory with `-C`
2. Inject config/env via profiles or `-c`
3. Adjust sandbox/approval mode

### A5. Cloud task confusion

Symptoms:

1. Unsure which task/attempt to apply

Flow:

```bash
codex cloud list --limit 20
codex cloud status <TASK_ID>
codex cloud diff <TASK_ID> --attempt 1
codex cloud apply <TASK_ID> --attempt 1
```

### A6. Session continuity drift

Symptoms:

1. Lost context after restart

Fixes:

1. Resume most recent:

```bash
codex resume --last
```

2. Fork to explore alternative path without overwriting:

```bash
codex fork --last "Alternative approach prompt"
```

## Appendix B: Approval and Sandbox Decision Matrix

Use this quick matrix:

1. Unknown codebase or risky ops:
   - `-s read-only -a untrusted`
2. Trusted local dev with iterative edits:
   - `-s workspace-write -a on-request` or `--full-auto`
3. CI-like deterministic run:
   - `codex exec` with explicit prompt and controlled flags
4. Externally sandboxed infra only:
   - `--dangerously-bypass-approvals-and-sandbox` (last resort)

## Appendix C: Session Recovery Playbook

### C1. Choose `resume` when:

1. You want continuity in same thread
2. You want existing context and history

### C2. Choose `fork` when:

1. You need an alternate approach
2. You want to preserve original thread untouched

### C3. Recovery sequence

```bash
codex resume --last
# if direction change needed
codex fork --last "Try a different implementation strategy"
```

## Appendix D: Safe Git Workflow Patterns with Codex

### D1. Branch-first workflow

```bash
git checkout -b feat/my-change
codex "Implement feature X and run tests"
git status
git add -A
git commit -m "feat: implement X"
```

### D2. Review-first workflow

```bash
codex review --uncommitted
codex review --base main "Prioritize regressions and missing tests"
```

### D3. Apply cloud diff carefully

```bash
codex cloud diff <TASK_ID> --attempt 1
codex cloud apply <TASK_ID> --attempt 1
git diff
```

## Appendix E: Cloud Task Triage Checklist

Before `apply`:

1. Task status is complete (`codex cloud status`)
2. Diff matches intent (`codex cloud diff`)
3. Target branch/worktree is correct
4. No uncommitted unrelated local changes (or intentionally isolated)
5. Build/test plan ready after apply

After `apply`:

1. `git diff` sanity check
2. run build/tests
3. run `codex review --uncommitted` if needed

## Appendix F: Scenario Cookbook

### F1. Quick bugfix in trusted repo

```bash
codex --full-auto -C "D:\repo" "Fix null crash in parser and add test"
```

### F2. Strict audit pass before merge

```bash
codex review --base main "Focus on security, race conditions, and behavioral regressions"
```

### F3. Non-interactive CI helper

```bash
codex exec -C "D:\repo" --json "Run lint, fix what is safe, summarize remaining blockers"
```

### F4. Start safe in unfamiliar project

```bash
codex -s read-only -a untrusted -C "D:\new-repo"
```

### F5. Generate and install shell completion quickly

```bash
codex completion powershell
```

### F6. Feature flag inspection and toggle

```bash
codex features list
codex features enable unified_exec
codex features disable unified_exec
```

## Appendix G: Security Hardening Checklist

Use this when setting up Codex on a new machine or repo.

### G1. Protect credentials

1. Never commit API keys, bearer tokens, or `.env` secrets.
2. Prefer `codex login` over hardcoding tokens in scripts.
3. If using `--with-api-key`, avoid saving shell history with raw keys.
4. Rotate credentials after accidental exposure.

### G2. Start from least privilege

1. Begin with:

```bash
codex -s read-only -a untrusted
```

2. Move to `workspace-write` only after trust is established.
3. Avoid `danger-full-access` unless truly required.

### G3. Approval hygiene

1. Prefer `-a on-request` or `-a untrusted` for day-to-day work.
2. Treat repeated escalation prompts as a signal to inspect intent.
3. Avoid `-a never` in unfamiliar or high-risk repos.

### G4. Remote/cloud safety

1. Review before apply:
   - `codex cloud status <TASK_ID>`
   - `codex cloud diff <TASK_ID>`
2. Apply only into intended branch/worktree.
3. Run local tests immediately after apply.

### G5. Git safety controls

1. Keep clean checkpoints with small commits.
2. Review uncommitted changes before commit:

```bash
codex review --uncommitted
```

3. Do not run destructive Git commands unless intentional and reviewed.

### G6. Session and device security

1. Log out on shared or temporary machines:

```bash
codex logout
```

2. Lock terminal/device when stepping away.
3. Keep CLI and dependencies updated.

### G7. High-risk mode warning

`--dangerously-bypass-approvals-and-sandbox` should only be used in externally sandboxed, trusted environments.
If you are unsure, do not use it.
