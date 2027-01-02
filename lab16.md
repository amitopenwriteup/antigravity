# Lab 11: Work with the Antigravity CLI

**Module:** 11. Antigravity CLI | **Day:** 3

## Objective

Use `agy` from PowerShell to change and review the project, with the same rules, skills and plugins as the App.

By the end you will be able to:

- Install the CLI and sign in
- Use interactive sessions and slash commands
- Run a single prompt and read its JSON output
- Manage CLI permissions, which are separate from the App's

## Prerequisites

- Lab 10 completed and merged
- Windows PowerShell, Git and Python 3
- Permission to install software on your machine

## Step 1: Install and sign in

Download the installer, and read it before you run it:

```powershell
irm https://antigravity.google/cli/install.ps1 -OutFile install.ps1
notepad install.ps1
powershell -ExecutionPolicy Bypass -File .\install.ps1
Remove-Item install.ps1
```

Open a new PowerShell window, then run:

```powershell
agy login
agy login --status
agy help
```

For a remote machine over SSH, use `agy login --no-browser`, open the printed address on your own computer and paste the code back.

## Step 2: Start a session

```powershell
cd "$HOME\agy-lab01\backend"
git switch -c feature/cli
agy --add-dir "$HOME\agy-lab01\frontend"
```

Inside the session, try each command and record what it shows.

| Command | What it shows |
| --- | --- |
| `/help` | |
| `/model` | |
| `/permissions` | |
| `/skills` | |
| `/mcp` | |
| `/hooks` | |
| `/context` | |
| `/usage` | |

**Checkpoint:** find your `code-review` skill, notes server and hooks. Note anything that differs from the App.

## Step 3: Set CLI permissions

Use `/permissions` to add:

| List | Rule |
| --- | --- |
| Allow | `command(regex:git (status\|diff\|log)( .*)?)` |
| Ask | `command(regex:git commit( .*)?)` |
| Deny | `command(regex:git push( .*)?)` |

## Step 4: Make a change

In the session, send:

```text
/plan Add GET /api/notes/count that returns the number of open and resolved notes. Follow the project rules.
```

Review the plan, approve it, then use `/diff` to read the changes. Restart the backend in a second window and check the result:

```powershell
cd "$HOME\agy-lab01\backend"
python app.py
```

In a third window:

```powershell
Invoke-RestMethod http://localhost:8000/api/notes/count
```

Type `/exit` to leave the session.

## Step 5: Run a single review

The `-p` option sends one prompt, prints the answer and exits. Run it yourself when you want a second opinion before a commit.

```powershell
cd "$HOME\agy-lab01\backend"
agy -p "Review my uncommitted changes with the code-review skill. Do not edit files."
```

Then get structured output:

```powershell
$result = agy -p "Review my uncommitted changes. Do not edit files." --output-format json | ConvertFrom-Json
$result.status
$result.response
$result.usage
```

This mode cannot ask you for approval. An action that needs approval is denied, and the run can still finish successfully. Read the messages as well as the answer.

Do not use `--dangerously-skip-permissions`.

## Step 6: Continue and commit

```powershell
agy -c
```

Ask it to fix one review finding. Check `/diff`, then exit and commit:

```powershell
git add .
git commit -m "Add note count endpoint"
```

## Deliverables

- The completed command table
- Your permission rules
- One review from Step 5
- Two differences between the CLI and the App

## Assessment

| Criterion | Marks |
| --- | --- |
| CLI installed and customizations found | 2 |
| Permission rules set and explained | 3 |
| Change planned, reviewed and verified | 3 |
| Single-prompt output used correctly | 2 |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `agy` is not recognised | Open a new PowerShell window, or run `agy install` from its full path |
| Install blocked | Ask your administrator. Do not change machine-wide security settings |
| Skill or hook missing | Start `agy` from the `backend` folder |
| `ConvertFrom-Json` fails | Run the command without the pipe and read the error |
| Review cannot read changes | Check the `git` Allow rule against the command it tried |
