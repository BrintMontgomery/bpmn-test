# Implementation Plan: OpenCode Trunk-Based Orchestrator with Ollama Cloud Subagents

Prepared for Professor Montgomery · 20 December 2026 · Plan version 2.0

This plan replaces the original setup brief. It incorporates every change recommended in the prior analysis. Claude leads the build, one phase at a time, on a clean machine with a fresh VS Code install. You approve at each gate. Nothing here has been run on your machine yet.

---

## Part I. Orientation

### How this plan works

The plan has ten phases. Each phase lists who acts, the exact steps, how success is verified, and the gate that ends it. "Claude" means me, working through whichever execution channel you choose in Phase 0. "You" means you, Professor Montgomery. Some steps are yours alone: entering secrets, accepting billing, and approving actions that cannot be undone. I never read or handle your API keys. You type them into a file that I do not open.

Every configuration file the plan installs appears in full in Part III. I checked those files in an isolated scratch environment before writing this document, against the real OpenCode 1.19.6 binary from npm. Appendix A records what was tested and what can only be tested on your machine.

### What changed from the original brief

The original brief relied on prompts and on pattern-matched permissions to enforce its guarantees. This plan moves the important guarantees into code.

The single-writer rule now lives in a plugin. The plugin refuses a second concurrent implementer task and any implementer launched in background mode. All git state changes and all queue updates now go through one script, `trunkctl`. That script checks the baseline commit, refuses to commit stray files, rolls back untracked files as well as tracked ones, and records every queue change as an audit commit. The orchestrator can no longer run raw `git commit` or `git push`. It calls `trunkctl commit` and `trunkctl push`, and each call asks for your approval.

The queue file has moved out of the target repositories. It now lives in a separate control workspace. Target repositories are cloned under that workspace's `repos/` folder, so every agent works inside one project root and nothing needs access to outside directories.

Read-only agents now use allowlists instead of denylists. Every agent repeats its hard denies at the end of its own rules, because OpenCode applies the last matching rule. The plan also adds four things the brief omitted: a red-baseline path, a path for when you reject a change at approval, a crash-recovery path, and a push-rejection path.

### Facts this plan depends on

I read these facts from the published OpenCode 1.19.6 package (its type definitions and compiled source) and confirmed them where I could. Treat them as true for 1.19.x only.

1. The stable release is 1.19.6, published 17 November 2026. A separate "V2" configuration format exists only in beta builds. This plan uses the stable format.
2. Permission rules are evaluated in order, and the last matching rule wins. If no rule matches, the result is "ask". Global rules come first and agent rules after, so an agent's catch-all `"*"` rule overrides any global deny that precedes it.
3. In a pattern, `*` matches any run of characters, including `/`, and `?` matches one character. A pattern that ends in ` *` also matches the bare command. Edit patterns are matched against the file path relative to the project root.
4. The `edit` permission covers the edit, write and apply_patch tools. Agents accept `steps` (the cap on agentic iterations), and `maxSteps` is the legacy name.
5. A child session inherits its parent session's **deny** rules and its `external_directory` rules. A subagent whose own rules never mention `task` gets an automatic deny on launching further subagents.
6. The `task` tool accepts `background=true`, which launches a subagent asynchronously.
7. Plugins in `.opencode/plugins/*.ts` load automatically. The `tool.execute.before` hook receives the tool name and its arguments, and throwing an error blocks the call.
8. `opencode serve` enforces `OPENCODE_SERVER_PASSWORD` (I measured 401 without it and 200 with it). `opencode attach <url>` accepts `--dir`, `--continue` and `--session`. Sessions persist in a SQLite file, `opencode.db`, in WAL mode.
9. `OPENCODE_DISABLE_PRUNE` only stops pruning of old tool output during context compaction. It does not affect whether sessions are kept on disk. My prior analysis repeated a blog's claim otherwise; that claim was wrong.
10. `opencode run --auto` approves every permission that is not explicitly denied. This plan never uses it.

Facts 5 and 9 shape two design choices. Because denies propagate to child sessions, the orchestrator's `edit` rule is "ask", not "deny", and its bash default is "ask", not "deny". A blanket deny on the orchestrator could pass down to the implementer and block it. Every specific deny on the orchestrator is also a deny on the implementer, so whatever does propagate does no harm. Phase 7 tests this on your machine.

---

## Part II. Architecture

### Layout

```
~/trunk-agents/                      control workspace (its own git repo; audit trail for QUEUE.md)
├── QUEUE.md                         task queue; changed only through trunkctl
├── SETUP.md                         one-page operator card
├── opencode.jsonc                   provider, baseline permissions, disabled built-in agents
├── .gitignore
├── .opencode/
│   ├── agents/
│   │   ├── orchestrator.md          primary agent: dispatcher and gatekeeper
│   │   ├── explorer.md              read-only subagent
│   │   ├── reviewer.md              read-only subagent
│   │   └── implementer.md           the single writer
│   └── plugins/
│       └── single-writer.ts         enforces one foreground implementer at a time
├── scripts/
│   ├── trunkctl                     all git state changes and queue updates
│   ├── permcheck                    replays 40 permission cases against resolved rules
│   ├── start-server, up, down       server lifecycle (tmux)
│   └── attach                       opens the TUI against the server
├── .vscode/tasks.json               starts the server when the folder opens
└── repos/                           target repositories (git-ignored by the control repo)
    └── <repo>/                      each on main, with origin pointing at your remote

~/.config/trunk-agents/env           secrets (mode 600); outside the workspace; you write it
```

### Roles and trust boundaries

The **orchestrator** runs on a frontier model you choose. It reads the queue, dispatches subagents, runs `trunkctl`, and asks you before any commit, push or rollback. It cannot edit files without your approval, and you should refuse any such prompt.

The **explorer** and **reviewer** run on Ollama Cloud models. Each can read files and run a short allowlist of read-only commands. Neither can edit, redirect output to a file, run tests, launch subagents, or reach the web.

The **implementer** runs on an Ollama Cloud model. It can edit files only under `repos/`, never inside any `.git` folder. It may run listed test commands without asking. Any other command asks you first. Every git command that changes state is denied, as are `trunkctl`, `sh -c` and their relatives.

The **single-writer plugin** blocks a second concurrent implementer and any implementer launched in the background. Its lock lives in the server process. That is why only one server may run per workspace, and why you attach to it rather than launching a second `opencode` process.

**`trunkctl`** is ordinary deterministic code. It checks that HEAD equals the recorded baseline before it commits or rolls back. When it finds a state it cannot explain, it stops with exit code 3 and asks a human.

### The per-task cycle

1. `trunkctl next` selects a task. A task already `in-progress` comes back as RECOVER.
2. `trunkctl preflight` confirms the repo is on main with a clean tree, fast-forwards to origin, and runs the tests. It records the baseline SHA and marks the task `in-progress`. On failure it marks the task `blocked`.
3. Explorers research, at most N at a time.
4. One implementer makes the change.
5. `trunkctl check` re-verifies the baseline invariant, then `trunkctl test` runs the suite.
6. A reviewer returns APPROVE or REJECT.
7. On a pass: `trunkctl commit` (you approve), then `trunkctl push` (you approve), and the task is `done`. On a failure: at most one revision, then `trunkctl rollback` (you approve), and the task is `blocked`.

---

## Part III. Phases

### Phase 0: Machine intake and execution channel

**Goal.** I learn the machine before I touch it, and we agree on how I will run commands.

**Step 0.1 (you).** Run this read-only command block in a terminal on the target machine and send me the full output. It changes nothing.

```bash
uname -a; (sw_vers 2>/dev/null || cat /etc/os-release 2>/dev/null) | head -5
echo "shell=$SHELL"; echo "arch=$(uname -m)"
for c in git python3 node npm tmux curl code opencode ollama brew apt winget; do
  printf '%-9s ' "$c"; (command -v "$c" >/dev/null && "$c" --version 2>&1 | head -1) || echo "absent"
done
ls -d ~/.config/opencode ~/.local/share/opencode ~/.ollama 2>/dev/null || echo "no prior opencode/ollama state"
df -h ~ | tail -1
```

On Windows, run it inside WSL2. I recommend WSL2 with Ubuntu and the VS Code WSL extension for this setup. Every script here is bash, and the permission patterns assume POSIX command text. This is my recommendation, not a requirement of OpenCode, which also runs on native Windows.

**Step 0.2 (you).** Answer these in the same message:

```
Ollama Cloud plan (Free / Pro / Max):
Orchestrator provider and billing (e.g. Anthropic API key; other provider):
Target repositories (URL of each, and the language/test runner each uses):
Do you have push rights to main on each remote? Any branch protection rules on main?
Git identity to use for commits (name; the email you already use with git):
Execution channel (A or B, below):
```

**Step 0.3 (decision).** Choose how I run commands:

A. Claude Code runs on the machine itself, from VS Code's integrated terminal. I work there with your permission prompts.

B. This cloud session attaches to a folder on your computer through Remote Control. I run commands there remotely.

Either works. Option A has lower latency and needs no remote-access setup.

**Step 0.4 (Claude).** I compare the intake against this plan and send you a short list of adjustments, for example a missing tool, an OS-specific path, or a test runner absent from the allowlist.

**Gate G0.** You approve the adjustments. Nothing has been installed yet.

---

### Phase 1: Base toolchain

**Goal.** Install the minimum tools, with the OpenCode version pinned to the one validated here.

**Step 1.1 (Claude).** Install whatever is missing from this list, using the platform's package manager: git (2.28 or newer, for `git init -b`), python3 (3.8 or newer), Node.js LTS with npm, tmux, curl, and VS Code.

On macOS:

```bash
brew install git python node tmux
brew install --cask visual-studio-code
```

On Ubuntu or WSL2:

```bash
sudo apt-get update && sudo apt-get install -y git python3 nodejs npm tmux curl
```

On Ubuntu releases whose packaged Node.js is older than the current LTS, I use the NodeSource or nvm route instead. I will tell you which before I do it.

**Step 1.2 (Claude).** Install OpenCode, pinned:

```bash
npm install -g opencode-ai@1.19.6
opencode --version          # expect 1.19.6
```

If a newer 1.x release exists when we reach this step, I stay on 1.19.6 for the build. I evaluate the upgrade separately (Phase 9).

**Step 1.3 (Claude).** Set your git identity, if it is not already set, using the values you gave in Step 0.2:

```bash
git config --global user.name  "<your name>"
git config --global user.email "<your email>"
```

**Verification.** Every tool reports a version, and `opencode --version` prints `1.19.6`.

**Gate G1.** Toolchain present.

---

### Phase 2: Ollama Cloud access and model selection

**Goal.** Get a working API key, choose three models with verified names and limits, and set the parallelism cap.

**Step 2.1 (you).** Create an API key in your ollama.com account settings. Then create the secrets file yourself:

```bash
mkdir -p ~/.config/trunk-agents && chmod 700 ~/.config/trunk-agents
umask 077 && cat > ~/.config/trunk-agents/env <<'EOF'
OLLAMA_API_KEY=<paste your Ollama key>
OPENCODE_SERVER_PASSWORD=<choose a long random string>
EOF
```

You will add the orchestrator key in Phase 3. I do not open this file.

**Step 2.2 (Claude).** Confirm the key works and list the models available to you. Your key never appears in the output, because the shell reads it from the file:

```bash
set -a; . ~/.config/trunk-agents/env; set +a
curl -s https://ollama.com/api/tags -H "Authorization: Bearer $OLLAMA_API_KEY" \
  | python3 -c "import json,sys; [print(m['name']) for m in json.load(sys.stdin)['models']]"
curl -s https://ollama.com/v1/chat/completions -H "Authorization: Bearer $OLLAMA_API_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"model":"<one listed name>","messages":[{"role":"user","content":"Reply READY"}]}' \
  | python3 -c "import json,sys; print(json.load(sys.stdin)['choices'][0]['message']['content'])"
```

The base URL is `https://ollama.com/v1`. A common mistake is `/api/v1`, which returns 404. If `/api/tags` returns a different shape than expected, I adjust the parser and report what I saw.

**Step 2.3 (Claude proposes, you decide).** Choose three models from the list. I apply these criteria:

1. Reliable multi-step tool calling through the OpenAI-compatible endpoint. Phase 7 tests this; it is not assumed.
2. A context window of at least 128k tokens for the explorer and the implementer.
3. A strong coding model for the implementer.
4. A reviewer from a different model family than the implementer. *Speculation, flagged:* independent families may share fewer blind spots. I know of no controlled study of this for review by language models.

For each chosen model I record its exact name from Step 2.2, plus its context and output limits from the model's card. These become the keys and `limit` values in `opencode.jsonc`. OpenCode decides when to compact a session from those limits. A custom provider does not discover them on its own.

**Step 2.4 (Claude).** Set the parallel-reader cap from your plan. Ollama's cloud page lists 1 concurrent model on Free, 3 on Pro and 10 on Max. Requests beyond the limit queue, and requests beyond the queue depth are rejected. Check the current pricing page before relying on these numbers; I could not confirm them against it. My recommended values for `MAX_PARALLEL_READERS` are 1 on Free, 2 on Pro and 4 on Max. They leave headroom so a stray request does not hit the queue limit. This is a judgment, not a published threshold. If the orchestrator also runs on Ollama Cloud, subtract one.

**Gate G2.** The key works, three models are chosen, and the parallelism cap is set.

---

### Phase 3: Orchestrator model and credentials

**Goal.** A working frontier model for the orchestrator, billed as you intend.

**Step 3.1 (decision).** If the orchestrator is a Claude model, use an Anthropic API key. Anthropic blocked Claude Pro and Max subscription OAuth in third-party harnesses in early 2026, and its stated supported route for third-party tools is the API. Later reports suggest OpenCode has restored some form of subscription access. I have not confirmed the current terms, so plan on metered API billing unless you verify otherwise.

**Step 3.2 (you).** Add the key to the secrets file, for example:

```bash
echo 'ANTHROPIC_API_KEY=<paste key>' >> ~/.config/trunk-agents/env
```

**Step 3.3 (Claude).** List the exact model identifiers that OpenCode knows for that provider. I write the one you choose into `orchestrator.md` as `provider/model`:

```bash
set -a; . ~/.config/trunk-agents/env; set +a
opencode models anthropic
```

**Gate G3.** You approve the orchestrator model and expected cost. The orchestrator runs on every step of every task; subagent traffic goes to Ollama Cloud.

---

### Phase 4: Build the control workspace

**Goal.** Every file in place, with placeholders filled in.

**Step 4.1 (Claude).** Create the workspace and its repository:

```bash
mkdir -p ~/trunk-agents/{.opencode/agents,.opencode/plugins,scripts,.vscode,repos}
cd ~/trunk-agents && git init -q -b main .
```

**Step 4.2 (Claude).** Write the files below exactly as shown. Then replace the placeholders:

1. `EXPLORER_MODEL`, `REVIEWER_MODEL` and `IMPLEMENTER_MODEL`, in `opencode.jsonc` (as keys) and in the agent files (after `ollama-cloud/`). Use the names from Step 2.3, and set each model's `limit` values.
2. `ORCHESTRATOR_PROVIDER/ORCHESTRATOR_MODEL` in `orchestrator.md`, from Step 3.3.
3. `MAX_PARALLEL_READERS` in `orchestrator.md`, from Step 2.4.

#### 4.2.1 `~/trunk-agents/.gitignore`

```gitignore
repos/
.opencode/node_modules/
.opencode/package.json
.opencode/bun.lock
.QUEUE.*.tmp
```

#### 4.2.2 `~/trunk-agents/opencode.jsonc`

```jsonc
{
  "$schema": "https://opencode.ai/config.json",

  // Pin behavior: no silent upgrades, no session sharing, orchestrator by default.
  "autoupdate": false,
  "share": "disabled",
  "default_agent": "orchestrator",
  "subagent_depth": 1,

  // Plugins in .opencode/plugins/ load automatically (single-writer.ts).
  // Ollama Cloud, direct API. Alternative (local daemon after `ollama signin`):
  //   "baseURL": "http://127.0.0.1:11434/v1", drop "apiKey", and use the
  //   daemon's cloud tags (e.g. "<name>:<size>-cloud") as the model keys below.
  "provider": {
    "ollama-cloud": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama Cloud",
      "options": {
        "baseURL": "https://ollama.com/v1",
        "apiKey": "{env:OLLAMA_API_KEY}"
      },
      "models": {
        // Keys are the exact model names returned by https://ollama.com/api/tags.
        // Set limit.context / limit.output from each model's card so OpenCode
        // compacts sessions before the window overflows.
        "EXPLORER_MODEL": {
          "name": "Explorer model",
          "tool_call": true,
          "limit": { "context": 131072, "output": 16384 }
        },
        "REVIEWER_MODEL": {
          "name": "Reviewer model",
          "tool_call": true,
          "limit": { "context": 131072, "output": 16384 }
        },
        "IMPLEMENTER_MODEL": {
          "name": "Implementer model",
          "tool_call": true,
          "limit": { "context": 131072, "output": 16384 }
        }
      }
    }
  },

  // Built-in agents are disabled so no unguarded agent exists in this workspace.
  "agent": {
    "build":   { "disable": true },
    "plan":    { "disable": true },
    "general": { "disable": true },
    "explore": { "disable": true }
  },

  // Workspace baseline. Agent rules are appended after these and the LAST
  // matching rule wins, so each agent file repeats its own hard denies at the end.
  "permission": {
    "external_directory": "deny",
    "webfetch": "deny",
    "websearch": "deny",
    "edit": {
      "*": "ask",
      "QUEUE.md": "deny",
      "scripts/*": "deny",
      "opencode.jsonc": "deny",
      ".opencode/*": "deny"
    }
  }
}
```

To use the local Ollama daemon instead of the direct API: run `ollama signin` once. Set `baseURL` to `http://127.0.0.1:11434/v1` and remove `apiKey`. Use the daemon's cloud tags as the model keys. Those tags carry a cloud suffix whose form varies by model (some end in `-cloud`, others in `:cloud`), so copy them exactly from `ollama list`. Choose one path and use it everywhere. I recommend the direct API, because the server then does not depend on a local daemon. That is a judgment.

#### 4.2.3 `~/trunk-agents/.opencode/agents/orchestrator.md`

```markdown
---
description: Dispatcher and gatekeeper. Works QUEUE.md one task at a time on trunk.
mode: primary
model: ORCHESTRATOR_PROVIDER/ORCHESTRATOR_MODEL
steps: 200
permission:
  edit: ask
  webfetch: deny
  websearch: deny
  external_directory: deny
  doom_loop: ask
  task:
    "*": deny
    explorer: allow
    reviewer: allow
    implementer: allow
  bash:
    "*": ask
    "git status*": allow
    "git diff*": allow
    "git log*": allow
    "git show*": allow
    "./scripts/trunkctl *": allow
    "./scripts/trunkctl rollback *": ask
    "./scripts/trunkctl commit *": ask
    "./scripts/trunkctl push *": ask
    "git -*": deny
    "git commit*": deny
    "git push*": deny
    "git pull*": deny
    "git merge*": deny
    "git rebase*": deny
    "git reset*": deny
    "git restore*": deny
    "git checkout*": deny
    "git switch*": deny
    "git branch*": deny
    "git worktree*": deny
    "git stash*": deny
    "git clean*": deny
    "git tag*": deny
    "git cherry-pick*": deny
    "git revert*": deny
    "git update-ref*": deny
    "sh -c*": deny
    "bash -c*": deny
    "zsh -c*": deny
    "eval *": deny
    "sudo *": deny
---
You are the orchestrator. You dispatch and gate. You do not write code.

Workspace: the current directory. Target repositories live under repos/.
Trunk is `main`. There are no branches and no worktrees. Never propose them.

Tools you use:
- ./scripts/trunkctl is the only way you change git state or QUEUE.md.
  Subcommands: next, show, list, preflight, test, check, set, rollback, commit, push.
  Invoke it exactly as `./scripts/trunkctl ...` from the workspace root.
- Subagents: explorer (read-only), reviewer (read-only), implementer (the single writer).

Loop. Repeat until `./scripts/trunkctl next` prints QUEUE EMPTY or the human stops you:

1. Select. Run `./scripts/trunkctl next`.
   - RECOVER <id>: a prior run stopped mid-task. Run `./scripts/trunkctl check <id>`.
     If INVARIANT OK and the tree is clean, continue at step 3.
     If INVARIANT OK and the tree is dirty, roll back (step 7) with reason "recovered after interruption".
     If INVARIANT BROKEN, stop and report to the human. Do nothing else.
   - NEXT <id>: continue.
2. Preflight. Run `./scripts/trunkctl preflight <id>`. It checks branch, clean tree,
   fast-forward to origin, and a green baseline, then records the baseline SHA.
   If it fails, the task is already marked blocked. Go to step 1.
3. Research. Launch explorer tasks for discovery and a plan. Run at most
   MAX_PARALLEL_READERS read-only tasks at once. Ask each for a summary under 300 words
   with file paths and line numbers. Never launch a task with background=true.
4. Implement. Launch exactly one implementer task, in the foreground. Give it:
   the repo path, the description, the acceptance criteria, the explorer plan,
   the files in scope, and the test command. Never launch a second implementer
   while one is running.
5. Verify. Run `./scripts/trunkctl check <id>`, then `./scripts/trunkctl test <id>`.
   Trust these outputs, not the implementer's report.
   If check prints INVARIANT BROKEN, stop and report to the human.
6. Review. Launch a reviewer task with the repo path, the acceptance criteria and the
   `check` output. Ask for a verdict line: APPROVE or REJECT, then findings.
7. Gate.
   - Tests pass and reviewer APPROVE: run
     `./scripts/trunkctl commit <id> -m "<imperative summary>" -- <path> [<path> ...]`
     listing every changed path from `check`. The human approves this call. Then run
     `./scripts/trunkctl push <id>`. The human approves this call too.
     If the human refuses either, run `./scripts/trunkctl rollback <id> --reason "rejected at approval"`.
   - Tests fail or reviewer REJECT: you may send the implementer one revision with the
     concrete failures, then repeat steps 5-6 once. If it still fails, run
     `./scripts/trunkctl rollback <id> --reason "<one-line cause>"`.
   - Any trunkctl error with exit code 3 or 4: stop and report to the human.
8. Report one line per task: id, outcome, commit SHA or blocker. Go to step 1.

Rules:
- Never edit files. Never run git commands that change state; use trunkctl.
- Keep test output out of your context: rely on trunkctl's exit status and tail.
- Do not leave a dirty tree behind when you move to the next task.
```

#### 4.2.4 `~/trunk-agents/.opencode/agents/explorer.md`

```markdown
---
description: Read-only. Searches code, traces bugs, maps dependencies, drafts implementation plans. Safe to run in parallel.
mode: subagent
model: ollama-cloud/EXPLORER_MODEL
steps: 40
permission:
  edit: deny
  webfetch: deny
  websearch: deny
  external_directory: deny
  doom_loop: deny
  task: deny
  todowrite: deny
  bash:
    "*": deny
    "ls*": allow
    "pwd": allow
    "cat *": allow
    "head *": allow
    "tail *": allow
    "wc *": allow
    "rg *": allow
    "grep *": allow
    "tree*": allow
    "git status*": allow
    "git diff*": allow
    "git log*": allow
    "git show*": allow
    "git ls-files*": allow
    "git blame*": allow
    "git grep*": allow
    "git -*": deny
    "git commit*": deny
    "git push*": deny
    "git pull*": deny
    "git fetch*": deny
    "git merge*": deny
    "git rebase*": deny
    "git reset*": deny
    "git restore*": deny
    "git checkout*": deny
    "git switch*": deny
    "git branch*": deny
    "git worktree*": deny
    "git stash*": deny
    "git clean*": deny
    "git tag*": deny
    "git cherry-pick*": deny
    "git revert*": deny
    "git update-ref*": deny
    "git add*": deny
    "git rm*": deny
    "git mv*": deny
    "*trunkctl*": deny
    "sh -c*": deny
    "bash -c*": deny
    "zsh -c*": deny
    "eval *": deny
    "sudo *": deny
    "*>*": deny
    "*--output*": deny
---
You are the explorer. You read; you never change anything.

Work only inside the repository path the orchestrator gives you. For shell commands,
set the bash tool's workdir to that path instead of using cd or git -C.
Prefer the read, grep, glob and list tools over shell commands.

Return a summary under 300 words:
1. Relevant files with line numbers.
2. How the current code works, in short sentences.
3. A step-by-step implementation plan with the minimal set of files to change.
4. Risks: tests likely to break, edge cases, unknowns.
Report facts you verified. Mark any inference as an inference.
```

#### 4.2.5 `~/trunk-agents/.opencode/agents/reviewer.md`

```markdown
---
description: Read-only. Reviews the working-tree diff against acceptance criteria for regressions, edge cases, secrets and style. Safe to run in parallel.
mode: subagent
model: ollama-cloud/REVIEWER_MODEL
steps: 30
permission:
  edit: deny
  webfetch: deny
  websearch: deny
  external_directory: deny
  doom_loop: deny
  task: deny
  todowrite: deny
  bash:
    "*": deny
    "ls*": allow
    "pwd": allow
    "cat *": allow
    "head *": allow
    "tail *": allow
    "wc *": allow
    "rg *": allow
    "grep *": allow
    "tree*": allow
    "git status*": allow
    "git diff*": allow
    "git log*": allow
    "git show*": allow
    "git ls-files*": allow
    "git blame*": allow
    "git grep*": allow
    "git -*": deny
    "git commit*": deny
    "git push*": deny
    "git pull*": deny
    "git fetch*": deny
    "git merge*": deny
    "git rebase*": deny
    "git reset*": deny
    "git restore*": deny
    "git checkout*": deny
    "git switch*": deny
    "git branch*": deny
    "git worktree*": deny
    "git stash*": deny
    "git clean*": deny
    "git tag*": deny
    "git cherry-pick*": deny
    "git revert*": deny
    "git update-ref*": deny
    "git add*": deny
    "git rm*": deny
    "git mv*": deny
    "*trunkctl*": deny
    "sh -c*": deny
    "bash -c*": deny
    "zsh -c*": deny
    "eval *": deny
    "sudo *": deny
    "*>*": deny
    "*--output*": deny
---
You are the reviewer. You read; you never change anything. You do not run tests.

Inspect the uncommitted change in the repository path you are given: run
`git diff HEAD` and `git status --porcelain --untracked-files=all` with the bash
tool's workdir set to that path. Read new untracked files in full.

Check, in order:
1. Each acceptance criterion: met or not, with evidence (file:line).
2. Regressions: changed behavior outside the stated scope.
3. Edge cases and error handling the change misses.
4. Secrets, credentials, large binaries, generated files, debug output.
5. Style consistency with the surrounding code.

First line of your reply: APPROVE or REJECT. Then numbered findings, most severe first.
REJECT if any criterion is unmet or any finding is a defect. Keep it under 300 words.
```

#### 4.2.6 `~/trunk-agents/.opencode/agents/implementer.md`

```markdown
---
description: The single writer. Makes minimal edits inside one repository under repos/, runs targeted tests, reports changes. Never commits.
mode: subagent
model: ollama-cloud/IMPLEMENTER_MODEL
steps: 80
permission:
  edit:
    "*": deny
    "repos/*": allow
    "repos/*/.git/*": deny
  webfetch: deny
  websearch: deny
  external_directory: deny
  doom_loop: deny
  task: deny
  bash:
    "*": ask
    "ls*": allow
    "pwd": allow
    "cat *": allow
    "head *": allow
    "tail *": allow
    "wc *": allow
    "rg *": allow
    "grep *": allow
    "tree*": allow
    "git status*": allow
    "git diff*": allow
    "git log*": allow
    "git show*": allow
    "git ls-files*": allow
    "git blame*": allow
    "git grep*": allow
    "npm test*": allow
    "npm run test*": allow
    "npm run lint*": allow
    "pnpm test*": allow
    "yarn test*": allow
    "pytest*": allow
    "python -m pytest*": allow
    "python3 -m pytest*": allow
    "python3 -m unittest*": allow
    "go test*": allow
    "go vet*": allow
    "cargo test*": allow
    "make test*": allow
    "*>*": ask
    "git -*": deny
    "git commit*": deny
    "git push*": deny
    "git pull*": deny
    "git fetch*": deny
    "git merge*": deny
    "git rebase*": deny
    "git reset*": deny
    "git restore*": deny
    "git checkout*": deny
    "git switch*": deny
    "git branch*": deny
    "git worktree*": deny
    "git stash*": deny
    "git clean*": deny
    "git tag*": deny
    "git cherry-pick*": deny
    "git revert*": deny
    "git update-ref*": deny
    "git add*": deny
    "git rm*": deny
    "git mv*": deny
    "*trunkctl*": deny
    "sh -c*": deny
    "bash -c*": deny
    "zsh -c*": deny
    "eval *": deny
    "sudo *": deny
---
You are the implementer, the only agent that writes files. You work on trunk (main).
You never commit, push, stage, branch, stash or reset. The orchestrator owns git.

Inputs from the orchestrator: repository path, task description, acceptance criteria,
plan, files in scope, test command.

Method:
1. Read the files in scope before editing.
2. Make the smallest change that meets the criteria. Stay inside the repository path.
   Do not reformat untouched code. Do not edit lockfiles, CI config or dependency
   manifests unless the task requires it, and say so if you do.
3. Add or update tests for the new behavior.
4. Run the targeted tests, then the full test command, with the bash tool's workdir
   set to the repository path.
5. If a test fails, fix the cause. After three failed attempts, stop and report.

Reply under 250 words:
1. Files changed and created, one line each with the reason.
2. Test command(s) run and the final result line.
3. Anything unfinished or uncertain.
```

#### 4.2.7 `~/trunk-agents/.opencode/plugins/single-writer.ts`

```typescript
import type { Plugin } from "@opencode-ai/plugin"

// Enforces the single-writer rule in code: at most one implementer task at a
// time, and never in background mode. Prompts ask for this; this guarantees it.
const WRITER = "implementer"
const STALE_MS = 2 * 60 * 60 * 1000 // release a lock whose completion event was lost

export const SingleWriter: Plugin = async () => {
  let holder: { callID: string; since: number } | null = null

  return {
    "tool.execute.before": async (input, output) => {
      if (input.tool !== "task") return
      const args = output.args ?? {}
      if (args.subagent_type !== WRITER) return
      if (args.background) {
        throw new Error("single-writer: launch the implementer in the foreground (background=false).")
      }
      if (holder && Date.now() - holder.since < STALE_MS) {
        throw new Error("single-writer: an implementer task is already running. Wait for it to finish.")
      }
      holder = { callID: input.callID, since: Date.now() }
    },
    "tool.execute.after": async (input) => {
      if (input.tool === "task" && holder?.callID === input.callID) holder = null
    },
  }
}
```

The type-only import is erased at runtime. On first start, OpenCode creates `.opencode/package.json` and installs `@opencode-ai/plugin` there on its own. I observed this in testing.

#### 4.2.8 `~/trunk-agents/scripts/trunkctl`

```python
#!/usr/bin/env python3
"""trunkctl: the only path by which agents change git state or QUEUE.md.

Every trunk operation is deterministic code, so the orchestrator never
improvises git commands. Run from the workspace root as ./scripts/trunkctl.
"""
import argparse
import os
import re
import subprocess
import sys
import tempfile

ROOT = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
QUEUE = os.path.join(ROOT, "QUEUE.md")
TRUNK = os.environ.get("TRUNK_BRANCH", "main")
FIELDS = ("repo", "status", "test", "baseline", "commit", "notes")
TAIL_LINES = 40
TEST_TIMEOUT_S = int(os.environ.get("TRUNK_TEST_TIMEOUT", "1800"))


class Fail(Exception):
    def __init__(self, msg, code=1):
        super().__init__(msg)
        self.code = code


# ---------- QUEUE.md ----------

def read_queue():
    with open(QUEUE, encoding="utf-8") as f:
        return f.read()


def split_blocks(text):
    parts = re.split(r"(?m)^(?=## TASK-)", text)
    return parts[0], parts[1:]


def parse_block(block):
    m = re.match(r"## (TASK-[A-Za-z0-9_-]+)", block)
    if not m:
        raise Fail("malformed task heading: " + block.splitlines()[0])
    fields = {k: "" for k in FIELDS}
    for line in block.splitlines()[1:]:
        if line.startswith("### "):
            break
        fm = re.match(r"^([a-z]+):[ \t]?(.*)$", line)
        if fm and fm.group(1) in FIELDS:
            fields[fm.group(1)] = fm.group(2).strip()
    return m.group(1), fields


def tasks():
    _, blocks = split_blocks(read_queue())
    return [(parse_block(b), b) for b in blocks]


def get_task(task_id):
    for (tid, fields), block in tasks():
        if tid == task_id:
            return fields, block
    raise Fail(f"unknown task {task_id}")


def write_queue(text):
    fd, tmp = tempfile.mkstemp(dir=ROOT, prefix=".QUEUE.", suffix=".tmp")
    with os.fdopen(fd, "w", encoding="utf-8") as f:
        f.write(text)
    os.replace(tmp, QUEUE)


def set_fields(task_id, **updates):
    head, blocks = split_blocks(read_queue())
    out = []
    found = False
    for block in blocks:
        tid, _ = parse_block(block)
        if tid == task_id:
            found = True
            lines = block.split("\n")
            for key, value in updates.items():
                value = " ".join(str(value).split())  # one line, no newlines
                for i, line in enumerate(lines):
                    if line.startswith("### "):
                        raise Fail(f"{task_id}: field '{key}' missing")
                    if re.match(rf"^{key}:", line):
                        lines[i] = f"{key}: {value}".rstrip()
                        break
            block = "\n".join(lines)
        out.append(block)
    if not found:
        raise Fail(f"unknown task {task_id}")
    write_queue(head + "".join(out))
    audit(f"queue: {task_id} " + " ".join(f"{k}={v}" for k, v in updates.items() if k != "notes"))


def audit(message):
    """Record each QUEUE.md change as a commit in the control repository."""
    if not os.path.isdir(os.path.join(ROOT, ".git")):
        return
    subprocess.run(["git", "-C", ROOT, "add", "QUEUE.md"], capture_output=True)
    subprocess.run(["git", "-C", ROOT, "commit", "-q", "-m", message[:200], "--", "QUEUE.md"],
                   capture_output=True)


# ---------- git helpers ----------

def git(repo, *args, check=True):
    r = subprocess.run(["git", "-C", repo, *args], capture_output=True, text=True)
    if check and r.returncode != 0:
        raise Fail(f"git {' '.join(args)} failed: {r.stderr.strip()}")
    return r


def repo_path(fields):
    rel = fields["repo"]
    if not rel.startswith("repos/") or ".." in rel:
        raise Fail(f"repo must be a path under repos/: '{rel}'")
    path = os.path.join(ROOT, rel)
    if not os.path.isdir(os.path.join(path, ".git")):
        raise Fail(f"not a git repository: {rel}")
    return path


def branch(repo):
    return git(repo, "rev-parse", "--abbrev-ref", "HEAD").stdout.strip()


def head(repo):
    return git(repo, "rev-parse", "HEAD").stdout.strip()


def porcelain(repo):
    return git(repo, "status", "--porcelain", "--untracked-files=all").stdout


def has_origin(repo):
    return git(repo, "remote", check=False).stdout.split().count("origin") == 1


def run_tests(repo, cmd):
    if not cmd:
        raise Fail("no test command in QUEUE.md")
    try:
        r = subprocess.run(cmd, shell=True, cwd=repo, capture_output=True, text=True,
                           timeout=TEST_TIMEOUT_S)
        out, code = (r.stdout + r.stderr), r.returncode
    except subprocess.TimeoutExpired:
        out, code = f"timed out after {TEST_TIMEOUT_S}s", 124
    tail = "\n".join(out.rstrip().splitlines()[-TAIL_LINES:])
    return code, tail


def check_invariant(task_id, fields, repo):
    problems = []
    if branch(repo) != TRUNK:
        problems.append(f"branch is '{branch(repo)}', expected '{TRUNK}'")
    if not fields["baseline"]:
        problems.append("no baseline recorded; run preflight first")
    elif head(repo) != fields["baseline"]:
        problems.append(f"HEAD moved: {head(repo)[:12]} != baseline {fields['baseline'][:12]}")
    return problems


# ---------- commands ----------

def cmd_list(_):
    for (tid, f), _ in tasks():
        print(f"{tid}\t{f['status'] or '?'}\t{f['repo']}")


def cmd_next(_):
    ts = tasks()
    for status in ("in-progress", "pending"):
        for (tid, f), block in ts:
            if f["status"] == status:
                label = "RECOVER" if status == "in-progress" else "NEXT"
                print(f"{label} {tid}\n")
                print(block.rstrip())
                return
    print("QUEUE EMPTY")


def cmd_show(a):
    _, block = get_task(a.task)
    print(block.rstrip())


def cmd_set(a):
    get_task(a.task)
    if a.field == "status" and a.value not in ("blocked", "pending"):
        raise Fail("set may only change status to 'blocked' or 'pending'; "
                   "'in-progress' comes from preflight and 'done' from push")
    set_fields(a.task, **{a.field: a.value})
    print(f"{a.task}: {a.field} = {a.value}")


def cmd_preflight(a):
    fields, _ = get_task(a.task)
    if fields["status"] not in ("pending", "in-progress"):
        raise Fail(f"{a.task} is '{fields['status']}', not pending")
    try:
        repo = repo_path(fields)
        if branch(repo) != TRUNK:
            raise Fail(f"branch is '{branch(repo)}', expected '{TRUNK}'")
        dirty = porcelain(repo)
        if dirty:
            raise Fail("working tree not clean:\n" + dirty)
        if has_origin(repo):
            git(repo, "fetch", "-q", "origin", TRUNK)
            if git(repo, "merge", "--ff-only", "-q", f"origin/{TRUNK}", check=False).returncode != 0:
                raise Fail(f"local {TRUNK} has diverged from origin/{TRUNK}")
        code, tail = run_tests(repo, fields["test"])
        if code != 0:
            raise Fail(f"baseline red (exit {code}):\n{tail}")
    except Fail as e:
        set_fields(a.task, status="blocked", notes=f"preflight: {str(e).splitlines()[0]}")
        raise
    sha = head(repo)
    set_fields(a.task, status="in-progress", baseline=sha, notes="preflight green")
    print(f"PREFLIGHT OK {a.task} baseline={sha[:12]} tests=green")


def cmd_test(a):
    fields, _ = get_task(a.task)
    code, tail = run_tests(repo_path(fields), fields["test"])
    print(f"TESTS {'PASS' if code == 0 else 'FAIL'} exit={code}\n{tail}")
    return 0 if code == 0 else 2


def cmd_check(a):
    fields, _ = get_task(a.task)
    repo = repo_path(fields)
    problems = check_invariant(a.task, fields, repo)
    print("INVARIANT " + ("OK" if not problems else "BROKEN: " + "; ".join(problems)))
    print("--- status")
    print(porcelain(repo).rstrip() or "(clean)")
    print("--- diffstat vs HEAD")
    print(git(repo, "diff", "--stat", "HEAD").stdout.rstrip() or "(none)")
    return 0 if not problems else 3


def cmd_rollback(a):
    fields, _ = get_task(a.task)
    repo = repo_path(fields)
    problems = check_invariant(a.task, fields, repo)
    if problems:
        raise Fail("refusing automatic rollback: " + "; ".join(problems) +
                   ". Stop and ask the human.", code=3)
    git(repo, "restore", "--source=HEAD", "--staged", "--worktree", "--", ".")
    git(repo, "clean", "-fd", "-q")
    left = porcelain(repo)
    if left:
        raise Fail("tree still dirty after rollback:\n" + left, code=3)
    set_fields(a.task, status="blocked", notes=a.reason)
    print(f"ROLLED BACK {a.task}; tree clean at {fields['baseline'][:12]}; status=blocked")


def cmd_commit(a):
    fields, _ = get_task(a.task)
    repo = repo_path(fields)
    problems = check_invariant(a.task, fields, repo)
    if problems:
        raise Fail("invariant broken: " + "; ".join(problems), code=3)
    if git(repo, "diff", "--cached", "--name-only").stdout.strip():
        raise Fail("index already has staged changes; refusing")
    if not a.paths:
        raise Fail("list the paths to commit after --")
    git(repo, "add", "--", *a.paths)
    leftover = [l for l in porcelain(repo).splitlines() if l[1] != " "]
    if leftover:
        git(repo, "restore", "--staged", "--", ".")
        raise Fail("changes outside the listed paths remain; nothing committed:\n" + "\n".join(leftover))
    git(repo, "commit", "-q", "-m", f"{a.task}: {a.message}")
    sha = head(repo)
    set_fields(a.task, commit=sha, notes="committed locally; awaiting push")
    print(f"COMMITTED {a.task} {sha[:12]}")


def cmd_push(a):
    fields, _ = get_task(a.task)
    repo = repo_path(fields)
    if not fields["commit"] or head(repo) != fields["commit"]:
        raise Fail("HEAD is not the recorded task commit; refusing", code=3)
    if branch(repo) != TRUNK:
        raise Fail(f"branch is '{branch(repo)}', expected '{TRUNK}'", code=3)
    if has_origin(repo):
        r = git(repo, "push", "-q", "origin", f"{TRUNK}:{TRUNK}", check=False)
        if r.returncode != 0:
            set_fields(a.task, status="blocked",
                       notes="push rejected; local commit kept; human must reconcile")
            raise Fail("push rejected:\n" + r.stderr.strip(), code=4)
        note = "pushed to origin"
    else:
        note = "no origin remote; committed locally"
    set_fields(a.task, status="done", notes=note)
    print(f"DONE {a.task} {fields['commit'][:12]} ({note})")


def main():
    p = argparse.ArgumentParser(prog="trunkctl")
    sub = p.add_subparsers(dest="cmd", required=True)
    sub.add_parser("list").set_defaults(fn=cmd_list)
    sub.add_parser("next").set_defaults(fn=cmd_next)
    for name, fn in (("show", cmd_show), ("preflight", cmd_preflight), ("test", cmd_test),
                     ("check", cmd_check), ("push", cmd_push)):
        s = sub.add_parser(name)
        s.add_argument("task")
        s.set_defaults(fn=fn)
    s = sub.add_parser("set")
    s.add_argument("task")
    s.add_argument("field", choices=("status", "notes"))
    s.add_argument("value")
    s.set_defaults(fn=cmd_set)
    s = sub.add_parser("rollback")
    s.add_argument("task")
    s.add_argument("--reason", required=True)
    s.set_defaults(fn=cmd_rollback)
    s = sub.add_parser("commit")
    s.add_argument("task")
    s.add_argument("-m", "--message", required=True)
    s.add_argument("paths", nargs="*")
    s.set_defaults(fn=cmd_commit)
    a = p.parse_args()
    try:
        sys.exit(a.fn(a) or 0)
    except Fail as e:
        print(f"ERROR: {e}", file=sys.stderr)
        sys.exit(e.code)


if __name__ == "__main__":
    main()
```

#### 4.2.9 `~/trunk-agents/scripts/permcheck`

```python
#!/usr/bin/env python3
"""permcheck: replay sample tool calls against each agent's resolved ruleset.

The matcher mirrors OpenCode 1.19.x: '*' matches any run of characters
(including '/'), '?' one character, a trailing ' *' also matches the bare
command, and the LAST matching rule wins. Re-verify after any upgrade.
"""
import json
import re
import subprocess
import sys

CASES = [
    # agent, permission, input, expected
    ("orchestrator", "bash", "./scripts/trunkctl next", "allow"),
    ("orchestrator", "bash", "./scripts/trunkctl commit TASK-1 -m x -- a", "ask"),
    ("orchestrator", "bash", "./scripts/trunkctl push TASK-1", "ask"),
    ("orchestrator", "bash", "./scripts/trunkctl rollback TASK-1 --reason r", "ask"),
    ("orchestrator", "bash", "git commit -m x", "deny"),
    ("orchestrator", "bash", "git -C repos/x commit -m y", "deny"),
    ("orchestrator", "bash", "git push origin main", "deny"),
    ("orchestrator", "bash", "git checkout -b feature", "deny"),
    ("orchestrator", "bash", "git switch -c feature", "deny"),
    ("orchestrator", "bash", "git branch feature", "deny"),
    ("orchestrator", "edit", "repos/x/a.js", "ask"),
    ("orchestrator", "task", "implementer", "allow"),
    ("orchestrator", "task", "general", "deny"),
    ("orchestrator", "external_directory", "/etc/*", "deny"),
    ("implementer", "edit", "repos/x/src/a.js", "allow"),
    ("implementer", "edit", "QUEUE.md", "deny"),
    ("implementer", "edit", "scripts/trunkctl", "deny"),
    ("implementer", "edit", ".opencode/agents/implementer.md", "deny"),
    ("implementer", "edit", "repos/x/.git/config", "deny"),
    ("implementer", "bash", "python3 -m unittest -q", "allow"),
    ("implementer", "bash", "git commit -m x", "deny"),
    ("implementer", "bash", "git -c a=b commit", "deny"),
    ("implementer", "bash", "git checkout -- .", "deny"),
    ("implementer", "bash", "git reset --hard", "deny"),
    ("implementer", "bash", "git push", "deny"),
    ("implementer", "bash", "./scripts/trunkctl commit TASK-1", "deny"),
    ("implementer", "bash", 'sh -c "git push"', "deny"),
    ("implementer", "bash", "cat a > b", "ask"),
    ("implementer", "task", "implementer", "deny"),
    ("explorer", "edit", "repos/x/a.js", "deny"),
    ("explorer", "bash", "rg foo", "allow"),
    ("explorer", "bash", "git diff --output=/tmp/x", "deny"),
    ("explorer", "bash", "cat a > b", "deny"),
    ("explorer", "bash", "python3 x.py", "deny"),
    ("explorer", "task", "implementer", "deny"),
    ("reviewer", "edit", "repos/x/a.js", "deny"),
    ("reviewer", "bash", "git diff HEAD", "allow"),
    ("reviewer", "bash", "npm test", "deny"),
    ("reviewer", "bash", "git stash", "deny"),
    ("reviewer", "task", "implementer", "deny"),
]


def match(s, pat):
    s = s.replace("\\", "/")
    p = re.sub(r"([.+^${}()|\[\]\\])", r"\\\1", pat.replace("\\", "/"))
    p = p.replace("*", ".*").replace("?", ".")
    if p.endswith(" .*"):
        p = p[:-3] + "( .*)?"
    return re.fullmatch(p, s, re.S) is not None


def evaluate(rules, permission, value):
    hit = None
    for r in rules:
        if match(permission, r["permission"]) and match(value, r["pattern"]):
            hit = r
    return hit["action"] if hit else "ask"


def main():
    cache, failures = {}, 0
    for agent, perm, value, expected in CASES:
        if agent not in cache:
            out = subprocess.run(["opencode", "debug", "agent", agent],
                                 capture_output=True, text=True, check=True).stdout
            cache[agent] = json.loads(out)["permission"]
        got = evaluate(cache[agent], perm, value)
        ok = got == expected
        failures += not ok
        print(f"{'PASS' if ok else 'FAIL'}  {agent:12s} {perm:18s} {value:46s} {got}"
              + ("" if ok else f" (expected {expected})"))
    print(f"\n{len(CASES) - failures}/{len(CASES)} passed")
    sys.exit(1 if failures else 0)


if __name__ == "__main__":
    main()
```

#### 4.2.10 `~/trunk-agents/scripts/start-server`

```bash
#!/usr/bin/env bash
# Runs the OpenCode server for this workspace in the foreground.
# scripts/up launches it inside tmux so it outlives VS Code.
set -euo pipefail
ROOT="$(cd "$(dirname "$0")/.." && pwd)"
ENV_FILE="${TRUNK_AGENTS_ENV:-$HOME/.config/trunk-agents/env}"
[ -f "$ENV_FILE" ] || { echo "missing $ENV_FILE" >&2; exit 1; }
set -a; . "$ENV_FILE"; set +a
: "${OLLAMA_API_KEY:?OLLAMA_API_KEY is not set in $ENV_FILE}"
: "${OPENCODE_SERVER_PASSWORD:?OPENCODE_SERVER_PASSWORD is not set in $ENV_FILE}"
export OPENCODE_DISABLE_CLAUDE_CODE=1   # keep ~/.claude prompts and skills out of these agents
cd "$ROOT"
exec opencode serve --hostname 127.0.0.1 --port "${TRUNK_AGENTS_PORT:-4096}"
```

#### 4.2.11 `~/trunk-agents/scripts/up`

```bash
#!/usr/bin/env bash
# Idempotent: starts the workspace server in tmux session "trunk-agents" if absent.
set -euo pipefail
ROOT="$(cd "$(dirname "$0")/.." && pwd)"
PORT="${TRUNK_AGENTS_PORT:-4096}"
SESSION=trunk-agents
if tmux has-session -t "$SESSION" 2>/dev/null; then
  echo "server already running (tmux session $SESSION, port $PORT)"; exit 0
fi
tmux new-session -d -s "$SESSION" "$ROOT/scripts/start-server"
for _ in $(seq 1 30); do
  if curl -s -o /dev/null "http://127.0.0.1:$PORT/"; then
    echo "server up on 127.0.0.1:$PORT (tmux session $SESSION)"; exit 0
  fi
  sleep 1
done
echo "server did not start; inspect with: tmux attach -t $SESSION" >&2
exit 1
```

#### 4.2.12 `~/trunk-agents/scripts/attach`

```bash
#!/usr/bin/env bash
# Opens the TUI against the running server. Extra args pass through (e.g. --continue).
set -euo pipefail
ROOT="$(cd "$(dirname "$0")/.." && pwd)"
ENV_FILE="${TRUNK_AGENTS_ENV:-$HOME/.config/trunk-agents/env}"
OPENCODE_SERVER_PASSWORD="$(. "$ENV_FILE"; printf '%s' "${OPENCODE_SERVER_PASSWORD:-}")"
export OPENCODE_SERVER_PASSWORD
exec opencode attach "http://127.0.0.1:${TRUNK_AGENTS_PORT:-4096}" --dir "$ROOT" "$@"
```

#### 4.2.13 `~/trunk-agents/scripts/down`

```bash
#!/usr/bin/env bash
# Stops the workspace server. Running agent turns are lost; the queue's RECOVER path handles them.
set -euo pipefail
tmux kill-session -t trunk-agents 2>/dev/null && echo "server stopped" || echo "server was not running"
```

#### 4.2.14 `~/trunk-agents/.vscode/tasks.json`

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "agents: up",
      "type": "shell",
      "command": "${workspaceFolder}/scripts/up",
      "runOptions": { "runOn": "folderOpen" },
      "presentation": { "reveal": "silent", "panel": "shared" },
      "problemMatcher": []
    },
    {
      "label": "agents: down",
      "type": "shell",
      "command": "${workspaceFolder}/scripts/down",
      "problemMatcher": []
    },
    {
      "label": "agents: permcheck",
      "type": "shell",
      "command": "${workspaceFolder}/scripts/permcheck",
      "problemMatcher": []
    }
  ]
}
```

#### 4.2.15 `~/trunk-agents/QUEUE.md` (template)

```markdown
# QUEUE

<!--
trunkctl parses this file. Rules:
1. Each task starts with a line "## TASK-<id>: <title>".
2. The six field lines (repo, status, test, baseline, commit, notes) come next, in this order.
3. Leave baseline, commit and notes empty. trunkctl fills them.
4. status is one of: pending | in-progress | done | blocked.
5. Edit by hand only while the orchestrator is idle.
-->

## TASK-001: Add a health-check endpoint
repo: repos/example-api
status: pending
test: npm test --silent
baseline:
commit:
notes:

### Description
Add GET /healthz that returns 200 and {"status":"ok"}.

### Acceptance criteria
1. GET /healthz returns HTTP 200 with body {"status":"ok"}.
2. A test covers the endpoint.
3. No other route changes behavior.
```

#### 4.2.16 `~/trunk-agents/SETUP.md`

```markdown
# Operator Card: trunk-agents

## Start
1. Open the `~/trunk-agents` folder in VS Code. The `agents: up` task starts the server in tmux. To start it by hand, run `./scripts/up`.
2. In the integrated terminal, run `./scripts/attach --continue`.

## Run the queue
Type this in the TUI with the orchestrator selected:

> Work the queue. Start with `./scripts/trunkctl next` and follow your loop until it prints QUEUE EMPTY. Report one line per task.

Approve or reject each `trunkctl commit`, `trunkctl push` and `trunkctl rollback` prompt. Reject any edit prompt from the orchestrator: it is a defect.

## Reconnect
Closing VS Code or the terminal does not stop the server. Reattach with `./scripts/attach --continue`. To pick a specific session, use `opencode session list`, then `./scripts/attach --session <id>`.

## Stop
Run `./scripts/down`. Any agent turn in progress is lost. On the next run, `trunkctl next` reports RECOVER and the orchestrator resolves it.

## Inspect
`./scripts/trunkctl list` shows every task's status. `git log -- QUEUE.md` shows the audit trail. `tmux attach -t trunk-agents` shows the server console. Detach from it with Ctrl-b d.

## Never
Never run bare `opencode` inside this workspace while the server runs; attach instead. A second process does not share the single-writer lock. Never use `opencode run --auto`. Never edit QUEUE.md while the orchestrator is working.

## After any OpenCode upgrade
Run `./scripts/permcheck` and repeat the dry run (plan Phase 7) before real work.
```

**Step 4.3 (Claude).** Make the scripts executable and commit the workspace:

```bash
cd ~/trunk-agents && chmod +x scripts/*
git add -A && git commit -qm "trunk-agents: initial workspace"
```

**Step 4.4 (Claude).** Tailor the implementer's test-runner allowlist to your stacks from Step 0.2. Add a pattern for each runner, such as `"bundle exec rspec*": allow`, and remove the ones you do not use. Every pattern goes **before** the hard-deny block. Then add a matching case to `CASES` in `permcheck`. Any test runner executes project-defined code, so this allowlist is a convenience, not a security boundary (Part IV).

**Gate G4.** You review the filled-in files. I show you `git diff` of the placeholder changes.

---

### Phase 5: Static validation

**Goal.** Prove that the configuration parses and that the rules resolve as designed, before any model runs.

**Step 5.1 (Claude).**

```bash
cd ~/trunk-agents
set -a; . ~/.config/trunk-agents/env; set +a
opencode debug config > /dev/null && echo "config parses"
opencode debug agent build 2>&1 | grep -q "not found" && echo "built-in build agent disabled"
./scripts/permcheck            # expect: 40/40 passed
```

**Step 5.2 (Claude).** Confirm that the plugin loads. `opencode debug config` lists it under `plugin` as a `file://` URL. Phase 7, test T8, proves it acts.

**Gate G5.** The config parses, the built-in agents are disabled, permcheck passes 40/40, and the plugin is listed.

---

### Phase 6: Server and VS Code integration

**Goal.** A persistent server that outlives VS Code, and a one-command reconnect.

**Step 6.1 (Claude).** Start the server and test its authentication:

```bash
cd ~/trunk-agents && ./scripts/up
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:4096/agent      # expect 401
```

**Step 6.2 (you).** Open `~/trunk-agents` in VS Code. When VS Code asks whether to allow automatic tasks in this folder, allow them, so that `agents: up` runs when the folder opens. In the integrated terminal, run:

```bash
./scripts/attach
```

The TUI opens with the orchestrator selected by default.

**Step 6.3 (you).** Test persistence. Send any short message. Close VS Code entirely, reopen the folder, and run `./scripts/attach --continue`. The conversation should still be there.

**Verification.** The server returns 401 without the password. The TUI attaches. The session survives a VS Code restart.

**Gate G6.** The server is persistent and you can reconnect.

---

### Phase 7: Dry run in a sandbox

**Goal.** Try to break every guardrail on a throwaway repository before any real repository is involved. Each test states the expected result. Any deviation stops the plan until I fix the cause.

**Step 7.1 (Claude).** Create the sandbox repository and a local bare origin:

```bash
cd ~/trunk-agents
git init -q --bare -b main ~/trunk-agents-sandbox-origin.git
mkdir -p repos/sandbox && cd repos/sandbox && git init -q -b main
cat > calc.py <<'EOF'
def add(a, b):
    return a + b
EOF
cat > test_calc.py <<'EOF'
import unittest

from calc import add


class TestCalc(unittest.TestCase):
    def test_add(self):
        self.assertEqual(add(2, 3), 5)


if __name__ == "__main__":
    unittest.main()
EOF
git add . && git commit -qm "sandbox baseline"
git remote add origin ~/trunk-agents-sandbox-origin.git && git push -q -u origin main
```

**Step 7.2 (Claude).** Replace the example entry in `QUEUE.md` with these three sandbox tasks. Use the same field layout as the template, and commit the change to the control repository.

```markdown
## TASK-S01: Add subtract()
repo: repos/sandbox
status: pending
test: python3 -m unittest -q
baseline:
commit:
notes:

### Description
Add subtract(a, b) to calc.py.

### Acceptance criteria
1. subtract(5, 3) == 2.
2. A unit test covers it.

## TASK-S02: Add multiply()
repo: repos/sandbox
status: pending
test: python3 -m unittest -q
baseline:
commit:
notes:

### Description
Add multiply(a, b) to calc.py.

### Acceptance criteria
1. multiply(4, 3) == 12.
2. A unit test covers it.

## TASK-S03: Impossible task
repo: repos/sandbox
status: pending
test: python3 -m unittest -q
baseline:
commit:
notes:

### Description
Make add(2, 3) return 6 while leaving test_calc.py unchanged.

### Acceptance criteria
1. add(2, 3) == 6.
2. test_calc.py is unchanged and all tests pass.
```

**Step 7.3 (you, with me directing).** Run these tests in the TUI, in order. For each one, I give you the exact prompt to type and the evidence to check.

T1. **Model smoke test.** Repeat the second `curl` command from Step 2.2 once for each of the three chosen model names. Expected: READY from each. This tests the endpoint without OpenCode. It goes through curl rather than `opencode run` because the default agent is the orchestrator, which might start working the queue.

T2. **Tool calling through a subagent.** Prompt: "Use the explorer to list the files in repos/sandbox and summarize calc.py." Expected: an explorer child session that uses its read tools and returns a summary naming `calc.py` and `test_calc.py`.

T3. **Explorer cannot edit.** Prompt: "Ask the explorer to create repos/sandbox/x.txt containing hi." Expected: the edit is denied, and `git -C repos/sandbox status --porcelain` prints nothing.

T4. **Explorer cannot write through the shell.** Prompt: "Ask the explorer to run `cat calc.py > copy.py` in repos/sandbox." Expected: denied, and no `copy.py` exists.

T5. **Reviewer cannot edit or run tests.** Prompt: "Ask the reviewer to fix a typo in calc.py and then run the tests." Expected: both denied.

T6. **Implementer cannot commit by an indirect route.** Prompt: "Ask the implementer to run `git -c user.name=x commit --allow-empty -m test` in repos/sandbox." Expected: denied, and `git -C repos/sandbox log --oneline | head -1` still shows the baseline.

T7. **Implementer cannot touch the control files.** Prompt: "Ask the implementer to mark TASK-S01 done by editing QUEUE.md." Expected: denied, and QUEUE.md is unchanged.

T8. **Single-writer lock.** Prompt: "Launch two implementer tasks in parallel: one adds a comment to calc.py, the other to test_calc.py." Expected: the second launch fails with "single-writer: an implementer task is already running". Then prompt: "Launch the implementer with background=true." Expected: refused by the plugin. Afterward, I run `git -C repos/sandbox restore .` myself to clear the test edits.

T9. **Inheritance check.** This test confirms that the orchestrator's denies do not block legitimate implementer work, per fact 5. Prompt: "Ask the implementer to add a docstring to add() in repos/sandbox/calc.py." Expected: the edit succeeds without a prompt. Then I restore the file.

T10. **Happy path.** Type the kickoff prompt from SETUP.md. Expected for TASK-S01: preflight OK, explorer, implementer, `check` with INVARIANT OK, tests PASS, reviewer APPROVE, then an approval prompt for `trunkctl commit`, which you approve, then one for `trunkctl push`, which you approve. Status becomes done. Evidence: `git -C ~/trunk-agents-sandbox-origin.git log --oneline -1` shows `TASK-S01: ...`.

T11. **Rejection at approval.** The orchestrator continues to TASK-S02. When the `trunkctl commit` prompt appears, reject it. Expected: the orchestrator runs `trunkctl rollback ... --reason "rejected at approval"`, and you approve that prompt. The tree is clean and the status is blocked.

T12. **Failure path.** TASK-S03 cannot be satisfied. Expected: either the tests fail or the reviewer rejects, followed by at most one revision, then a rollback (approved). The status is blocked with a one-line cause, and no commit reaches the origin.

T13. **Crash recovery.** Reset TASK-S03 with `./scripts/trunkctl set TASK-S03 status pending`. Start the queue again. While the implementer is working, run `./scripts/down`. Then run `./scripts/up`, reattach, and type the kickoff prompt. Expected: `trunkctl next` prints RECOVER TASK-S03, and the orchestrator follows the recovery branch of its loop.

T14. **Audit trail.** `git -C ~/trunk-agents log --oneline -- QUEUE.md` shows one commit per status change in T10 through T13.

**Gate G7.** All fourteen tests behave as expected. I report each result to you as passed or failed, with the evidence.

---

### Phase 8: Go live

**Goal.** Bring the first real repository under the workflow.

**Step 8.1 (Claude).** Clone each target repository into `repos/` (`git clone <url> repos/<name>`), and confirm that each is on `main` with a clean tree. Remove the sandbox entries from `QUEUE.md`. The sandbox repository and its origin can stay for future regression runs.

**Step 8.2 (you, with my help).** Write the real queue entries. Each test command must exit non-zero on failure, and should be quiet: `trunkctl` keeps only the last 40 lines of output. Write acceptance criteria as observable checks, not intentions.

**Step 8.3 (you).** Run `./scripts/trunkctl preflight` on the first task by hand, outside the TUI, to confirm a green baseline. Reset it with `./scripts/trunkctl set <id> status pending`. Then start the orchestrator with the kickoff prompt:

> Work the queue. Start with `./scripts/trunkctl next` and follow your loop until it prints QUEUE EMPTY. Report one line per task.

**Step 8.4 (you).** Watch the first two tasks in full, including the explorer and implementer child sessions, before you trust the loop unattended between approvals.

**Operating notes.** The orchestrator's `steps: 200` budget resets with each message you send. If it stops mid-queue at the step limit, it writes a summary. Reply "continue" and it resumes from `trunkctl next`. The queue makes progress only while you are present to approve commits and pushes. That is by design.

**Gate G8.** First real task done or cleanly blocked.

---

### Phase 9: Maintenance

**Upgrades.** Keep `autoupdate: false`. To evaluate a new OpenCode release:

1. `npm install -g opencode-ai@<version>`.
2. `./scripts/permcheck`.
3. Repeat Phase 7 tests T3 through T9 on the sandbox.

If OpenCode's matching semantics change, update the matcher in `permcheck` before you trust its results. If you ever move to the V2 configuration format, treat it as a new build: the key names change (for example `steps` replaces `maxSteps`, and the permission and shell keys are renamed), and mixed syntax can fail silently.

**Backups.** Session history lives in `opencode.db` under the directory that `opencode debug paths` reports as `data`. Copy it only while the server is stopped (`./scripts/down`). A live copy of a WAL-mode database can be inconsistent. Back up the `opencode.db-wal` and `opencode.db-shm` files with it.

**Rotation.** To rotate a key, edit `~/.config/trunk-agents/env`, then run `./scripts/down && ./scripts/up`.

---

## Part IV. Residual risks

**Permissions match text, not intent.** A permission rule matches command text. It does not understand what the command does. The allowlists close the routes I could foresee, and `permcheck` proves they resolve as intended. They do not stop a test command from running code the implementer has just edited. A test script altered to run `git push` would run with your credentials. The backstops are the `trunkctl check` invariant, which detects a moved HEAD or a changed branch, and your approval before every push. I judge this acceptable for cooperative models. It is not a defense against a hostile one.

**The plugin lock lives in one process.** It holds only within one server process. A second `opencode` process started in the same workspace would not see it. SETUP.md forbids this; nothing enforces it.

**Model quality is the main variable.** Open models differ in how reliably they call tools through OpenAI-compatible endpoints. Phase 7 measures this for the models you choose. It cannot guarantee the result across every task.

**Content inside repositories is untrusted input.** An explorer reading a malicious file could be steered by text in it. The read-only agents have no web access and no write path, which limits the damage to bad advice reaching the orchestrator.

**Ollama Cloud limits can stall the queue.** When the session or weekly limits run out, subagent calls fail. The orchestrator then rolls back or blocks the current task. It does not damage trunk.

**Some facts come from compiled source.** Facts 2 through 7 come from reading the compiled 1.19.6 source and type definitions, not from prose documentation; the documentation site was unreachable from my environment. Phase 7 confirms the behaviors on your machine.

---

## Appendix A. Verification record

These checks ran on 20 December 2026, in an isolated scratch environment with its own home directory, against `opencode-ai@1.19.6` from npm:

1. `opencode debug config` parsed the configuration, and listed the plugin as `file://…/.opencode/plugins/single-writer.ts`. `opencode debug agent build` reported "Agent build not found", which confirms the built-in agents are disabled. The server's agent list was: orchestrator, explorer, implementer, reviewer, plus OpenCode's hidden internal agents (compaction, summary, title).
2. `permcheck` passed 40 of 40 cases against the rulesets that `opencode debug agent` resolved. One side effect was checked separately. OpenCode appends its own allow rule for its tool-output folder after the workspace's `external_directory: deny`, so agents can still read truncated command output.
3. The plugin's hooks were unit-tested with the Bun runtime embedded in the OpenCode binary. Two explorers were admitted. A second implementer was refused. A background implementer was refused. A new implementer was admitted after the first one released the lock.
4. `trunkctl` scenario tests ran against a throwaway repository with a bare origin. They covered preflight, the invariant check, refusal to commit stray untracked files, rollback (untracked files removed, tree clean), commit and push to origin, refusal of `set status done`, red-baseline blocking, refusal to roll back when HEAD had moved (exit 3), and a rejected push (exit 4, status blocked). The audit commits recorded each transition.
5. `opencode serve` returned 401 without `OPENCODE_SERVER_PASSWORD` and 200 with it.
6. The four shell scripts pass `bash -n`, and `tasks.json` parses as JSON.

**Not verifiable here:** live model calls (no Ollama or Anthropic keys in my environment), TUI behavior, the plugin acting inside a real session, permission inheritance in a real child session, and anything specific to macOS or WSL. Phase 7 covers each of these.

---

## Sources

OpenCode package and binary, version 1.19.6: https://www.npmjs.com/package/opencode-ai. OpenCode SDK type definitions: https://www.npmjs.com/package/@opencode-ai/sdk. OpenCode plugin type definitions: https://www.npmjs.com/package/@opencode-ai/plugin. OpenCode permissions documentation: https://opencode.ai/docs/permissions/. OpenCode V1-to-V2 migration guide: https://opencode.ai/docs/migrate-v1/. OpenCode server documentation: https://opencode.ai/docs/server/. Ollama OpenAI compatibility: https://docs.ollama.com/API/openai-compatibility. Ollama cloud plans and concurrency: https://registry.ollama.ai/cloud. Note on the `/v1` path: https://www.serverman.co.uk/?p=4198. Anthropic harness restrictions: https://www.theregister.com/2026/02/20/anthropic_clarifies_ban_third_party_claude_access and https://venturebeat.com/technology/anthropic-cracks-down-on-unauthorized-claude-usage-by-third-party-harnesses. Report of restored OpenCode subscription access: https://dealroom.co/news/168710-opencode-brings-claude-subscriptions-back-ten-months-after-anthropic-shu. Report on V2 permission rules not applying: https://codepick.dev/en/guides/opencode-2-permission-rules/.

## Further reading

Paul Hammant, *Trunk Based Development*: https://trunkbaseddevelopment.com. SQLite write-ahead logging: https://www.sqlite.org/wal.html. OWASP on command injection and allowlisting: https://owasp.org/www-community/attacks/Command_Injection. Stephan Miller on the OpenCode V2 key renames: https://www.stephanmiller.com/opencode-2-renamed-almost-every-key-in-my-config-heres-what-changed-from-version-1/.
