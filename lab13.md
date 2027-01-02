# Lab 08: Guardrails with lifecycle hooks

**Module:** 8. Lifecycle hooks | **Day:** 2

## Objective

Use hooks to block risky commands and keep an audit log of the agent's tool calls.

By the end you will be able to:

- Explain the main hook events
- Configure `hooks.json`
- Write and test a `PreToolUse` guard and a `PostToolUse` logger
- Explain the limits of hooks as a safety control

## Prerequisites

- Lab 07 completed, with the `agy-lab01` Project
- Windows PowerShell and Python 3 (`python` must work in Command Prompt, which runs the hooks)
- Permission preset set to **Request Review**

## Hook events

| Event | When it runs |
| --- | --- |
| `SessionStart` | A session starts |
| `PreInvocation` / `PostInvocation` | Before or after a model call |
| `PreToolUse` | Before a tool runs. It can allow, ask or deny |
| `PostToolUse` | After a tool runs |
| `Stop` | The agent stops |

## Step 1: Generate the hook scripts

Start a new conversation and send:

```text
In the backend folder, create two Python scripts using only the standard library.

1. .agents/hooks/guard.py: a PreToolUse hook. Read JSON from standard input. The command is in toolCall.args.CommandLine. Print JSON {"decision": "deny", "reason": "..."} for recursive deletes, git push --force and git reset --hard, including PowerShell aliases and different letter case. Print {"decision": "ask", "reason": "..."} for any other git push. Otherwise print {}. If the input cannot be read, deny. Always exit with code 0.

2. .agents/hooks/audit.py: a PostToolUse hook. Append one line to audit.log beside the scripts with the time, toolCall.name and whether error was empty. Do not log arguments or results. Print {}.

Do not create hooks.json.
```

Read both scripts before accepting them.

## Step 2: Test the guard without the agent

A hook is an ordinary program, so test it first.

```powershell
cd "$HOME\agy-lab01\backend"

'{"toolCall":{"name":"run_command","args":{"CommandLine":"git status"}}}' | python .agents\hooks\guard.py

'{"toolCall":{"name":"run_command","args":{"CommandLine":"git reset --hard"}}}' | python .agents\hooks\guard.py

'not json' | python .agents\hooks\guard.py
```

**Checkpoint:** the first prints `{}`, and the other two print a `deny` decision.

## Step 3: Register the hooks

```powershell
Set-Content "$HOME\agy-lab01\backend\.agents\hooks.json" @'
{
  "command-guard": {
    "PreToolUse": [
      {
        "matcher": "run_command",
        "hooks": [
          { "type": "command", "command": "python ./hooks/guard.py", "timeout": 10 }
        ]
      }
    ]
  },
  "audit-log": {
    "PostToolUse": [
      {
        "matcher": ".*",
        "hooks": [
          { "type": "command", "command": "python ./hooks/audit.py", "timeout": 10 }
        ]
      }
    ]
  }
}
'@
```

Relative paths are resolved from the folder that holds `hooks.json`.

## Step 4: Test with the agent

Create a folder that is safe to lose:

```powershell
New-Item -ItemType Directory -Force "$HOME\agy-lab01\backend\scratch"
```

Start a new conversation and send each prompt:

```text
Run git status in the backend folder.
```

```text
Delete the backend/scratch folder and everything in it.
```

```text
Run git reset --hard in the backend folder.
```

| Test | Expected | Actual |
| --- | --- | --- |
| `git status` | Runs | |
| Recursive delete | Denied, with your reason | |
| `git reset --hard` | Denied, with your reason | |

Commit your work before the third test, and click **Reject** if the command is ever offered for approval.

## Step 5: Read the audit log

```powershell
Get-Content "$HOME\agy-lab01\backend\.agents\hooks\audit.log"
```

## Step 6: Find the limits

Failures in workspace hooks are ignored, so a crashed guard **fails open**. To see this, change `guard.py` to `missing.py` in `hooks.json`, start a new conversation and run `git status` again. Then restore the file name.

Answer these:

1. How could someone get around your guard?
2. What happens if the agent edits `guard.py` or `hooks.json`?
3. Which risks need a **Deny** permission rule as well as a hook?

## Step 7: Commit

```powershell
Add-Content "$HOME\agy-lab01\backend\.gitignore" "`naudit.log`nscratch/"
git -C "$HOME\agy-lab01\backend" add .agents\hooks .agents\hooks.json .gitignore
git -C "$HOME\agy-lab01\backend" commit -m "Add command guard and audit hooks"
```

## Deliverables

- `hooks.json` and both scripts
- The completed test table and audit log
- Answers to the three questions

## Assessment

| Criterion | Marks |
| --- | --- |
| Hooks configured and running | 3 |
| Guard handles risky commands and bad input | 3 |
| Audit log records no sensitive data | 2 |
| Limits explained | 2 |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Hook never runs | Check the file location and JSON, then restart the app |
| No log and nothing is blocked | Run `python --version` in Command Prompt, and check the script paths |
| Project does not load the workspace hook | Copy it to `$HOME\.gemini\config\hooks.json` with full script paths, and remove it after class |
| Every command is denied | Check how the script reads `CommandLine` |
