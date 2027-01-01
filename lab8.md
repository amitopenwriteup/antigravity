# Lab 03: Context engineering

**Module:** 3. Context engineering | **Day:** 1

## Objective

Give Antigravity lasting project context with rules, point it at the right files, and compare two designs using forked conversations.

By the end you will be able to:

- Write project rules in `AGENTS.md` and `.agents/rules`
- Use `@` mentions to give the agent focused context
- Fork a conversation to compare two approaches
- Watch context and quota usage

## Prerequisites

- Lab 02 completed, with the status notes feature committed
- Windows PowerShell, Git and Python 3
- Permission preset set to **Request Review**

## Step 1: Create a feature branch

```powershell
git -C "$HOME\agy-lab01\backend" switch -c feature/severity
git -C "$HOME\agy-lab01\frontend" switch -c feature/severity
```

## Step 2: See how the agent behaves without rules

Start a new conversation in the `agy-lab01` Project and send:

```text
Describe the coding conventions you would follow if you changed this project. Do not change any files.
```

Save the answer. You will compare it later.

## Step 3: Generate project rules

Send:

```text
Read both folders, then create:
1. AGENTS.md in each folder: purpose, how to run it, and its main conventions. Keep it under 30 lines.
2. .agents/rules/safety.md in each folder with these rules:
   - No third-party dependencies
   - Validate all input on the server and return clear JSON errors
   - Display user text with textContent, never innerHTML
   - Show the plan and wait for approval before editing files
Do not change any application code.
```

Open every new file in **Review**. Remove anything vague or incorrect. A good rule is short, specific and checkable.

## Step 4: Test the rules

Start a **new** conversation and send the Step 2 prompt again.

Compare the two answers. Then check the **Customizations** section in **Project Settings** to see which rules are loaded.

**Checkpoint:** the new answer mentions your rules without being told about them.

## Step 5: Give focused context with @ mentions

Type `@` to select the backend `app.py` and the frontend `index.html`, then send:

```text
Using only @app.py and @index.html, explain how a note travels from the input box to the list on the page. Do not change any files.
```

Note the context or quota indicator, if your plan shows it.

## Step 6: Compare two approaches with forks

In the same conversation, send:

```text
We will add a severity to each note (info, warning or critical) and let users filter by it. Summarise the current design first. Do not write code.
```

Use **Fork Conversation** below that answer twice. Rename the forks and send one prompt in each.

**Fork A: server-side filtering**

```text
/plan Add severity to notes. Filter on the server with GET /api/notes?severity=warning. Do not implement yet.
```

**Fork B: client-side filtering**

```text
/plan Add severity to notes. Fetch all notes and filter in the browser. Do not implement yet.
```

Compare the two plans:

| Question | Fork A | Fork B |
| --- | --- | --- |
| Files changed | | |
| Requests sent when the filter changes | | |
| Behaviour with 10,000 notes | | |
| Handling of an invalid severity | | |
| Ease of testing by hand | | |
| Rules from Step 3 followed | | |

## Step 7: Build the chosen approach

Pick one plan and write one sentence explaining why. In that fork, add any comments and click **Proceed**. Approve each command only after reading it.

## Step 8: Verify and commit

Start the backend in one PowerShell window:

```powershell
cd "$HOME\agy-lab01\backend"
python app.py
```

Start the frontend in a second window:

```powershell
cd "$HOME\agy-lab01\frontend"
python -m http.server 5500 --bind localhost
```

Open `http://localhost:5500` and check by hand:

| Action | Expected result |
| --- | --- |
| Add one note of each severity | All three appear with their severity |
| Filter by **warning** | Only warning notes appear |
| Clear the filter | All notes appear |

Review the diff, then commit:

```powershell
git -C "$HOME\agy-lab01\backend" add .
git -C "$HOME\agy-lab01\backend" commit -m "Add note severity and project rules"

git -C "$HOME\agy-lab01\frontend" add .
git -C "$HOME\agy-lab01\frontend" commit -m "Add note severity and project rules"
```

A "nothing to commit" message is fine for a folder that did not change.

## Deliverables

- `AGENTS.md` and `safety.md` from both folders
- The two answers from Steps 2 and 4
- The completed comparison table and your reason for the choice
- The final diff

## Assessment

| Criterion | Marks |
| --- | --- |
| Rules are short, specific and checkable | 3 |
| Agent follows the rules in a new conversation | 2 |
| Fair comparison and justified choice | 3 |
| Feature works and diff is reviewed | 2 |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Rules not picked up | Check the file location inside each folder and start a new conversation |
| A fork starts editing files | Click **Stop** and repeat "Do not implement yet" |
| Cannot find **Fork Conversation** | Use the conversation's three-dot menu, or update the app |
| Old page still shows | Restart the backend and refresh the browser |
