# Lab 02: Plan-driven development

**Module:** 2. Plan-driven development | **Day:** 1

## Objective

Take a feature from a rough idea to a reviewed, manually tested diff, with Antigravity generating all the code.

By the end you will be able to:

- Turn a vague request into clear requirements with `/grill-me`
- Review and correct an implementation plan with inline comments
- Build from an approved plan, approving each command yourself
- Ask side questions with `/btw` without interrupting the agent
- Check the result using the task list, walkthrough and diff

## Prerequisites

- Lab 01 completed, with the `agy-lab01` Project (backend and frontend)
- Windows PowerShell, Git and Python 3
- Permission preset set to **Request Review**

If you did not finish Lab 01, create the Project with its two folders and ask the agent to build a `/api/status` backend on port 8000 and a status page served on port 5500.

## Step 1: Create a feature branch

Stop any servers left running from Lab 01, then run:

```powershell
git -C "$HOME\agy-lab01\backend" add .
git -C "$HOME\agy-lab01\backend" commit -qm "Lab 01 complete"
git -C "$HOME\agy-lab01\backend" switch -c feature/notes

git -C "$HOME\agy-lab01\frontend" add .
git -C "$HOME\agy-lab01\frontend" commit -qm "Lab 01 complete"
git -C "$HOME\agy-lab01\frontend" switch -c feature/notes
```

A "nothing to commit" message is fine.

## Step 2: Clarify requirements with /grill-me

Start a new conversation in the Project and send:

```text
/grill-me I want users to add short notes about the service status and see them on the page. Ask me about anything unclear. Do not write code yet.
```

Answer one question at a time. Use these decisions if asked:

| Topic | Decision |
| --- | --- |
| Storage | In memory only |
| Note length | 1 to 200 characters, after trimming spaces |
| Order | Newest first |
| Login | None |
| Editing and deleting | Out of scope |

Finish with:

```text
Summarise the agreed requirements as numbered acceptance criteria.
```

**Checkpoint:** you have a numbered list that covers storage, validation, order and out-of-scope items.

## Step 3: Create and review the plan

In the same conversation, send:

```text
/plan Implement the agreed acceptance criteria. Add GET and POST /api/notes. No third-party dependencies.
```

Open the **Implementation Plan** and check:

- Invalid input returns status 400
- CORS handles the browser's `OPTIONS` request for JSON `POST`
- Note text is shown with `textContent`, not `innerHTML`

Add at least **two inline comments**. Examples:

- *Reject a request body larger than 1 KB.*
- *Keep validation in its own function so it can be tested.*

Ask for a revised plan and confirm your comments are included.

## Step 4: Build from the approved plan

Click **Proceed** on the revised plan. While the agent works, open a side question:

```text
/btw Why does a JSON POST from port 5500 to port 8000 need an OPTIONS request?
```

Approve each command only after reading it. Watch the task list update.

**Checkpoint:** the plan's tasks are complete and you have read the summary of changes.

## Step 5: Verify it yourself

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

In a third window, try an invalid note:

```powershell
try {
    Invoke-RestMethod -Method Post -Uri http://localhost:8000/api/notes -ContentType "application/json" -Body '{"text": "   "}'
} catch {
    $_.Exception.Response.StatusCode.value__
}
```

This should print `400`. If the plan uses a field name other than `text`, change it in the command.

Open `http://localhost:5500` in your browser and check by hand:

| Action | Expected result |
| --- | --- |
| Add two notes | The newest is first |
| Add `<b>test</b>` | It shows as plain text |
| Add a 201-character note | It is rejected |

Take a screenshot.

## Step 6: Review the diff

1. Read the **Walkthrough**, if one was created.
2. Open **Review** and read every changed file.
3. Leave one inline comment on something to improve and ask the agent to fix it.
4. Repeat the checks from Step 5.
5. Ask the agent to commit both folders with the message `Add status notes`.

## Deliverables

- The numbered acceptance criteria
- The implementation plan with your two comments
- Results of your manual checks and a screenshot
- The final diff

## Assessment

| Criterion | Marks |
| --- | --- |
| Clear, testable acceptance criteria | 2 |
| Useful plan comments, applied by the agent | 3 |
| Manual checks pass and invalid input is rejected | 3 |
| Diff reviewed and one improvement made | 2 |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Agent starts coding during `/grill-me` or `/plan` | Click **Stop**, undo the changes and repeat "Do not write code yet" |
| Browser shows a CORS error | Give the agent the exact console message and ask it to fix the `OPTIONS` handling |
| Old behaviour still visible | Restart the backend and refresh the page |
