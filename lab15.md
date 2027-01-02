# Lab 10: Run parallel agents

**Module:** 10. Multi-agent orchestration | **Day:** 2

## Objective

Split a feature into independent tasks, run backend, frontend and test agents in parallel, then review and merge their work.

By the end you will be able to:

- Decompose a feature around a written contract
- Run parallel conversations in separate Git worktrees
- Delegate a review to subagents
- Merge and verify parallel work

## Prerequisites

- Lab 09 completed, with the team plugin's installed copy removed
- Windows PowerShell, Git and Python 3
- Enough model quota for several agents at once
- Permission preset set to **Request Review**

## Step 1: Start from a clean base

```powershell
git -C "$HOME\agy-lab01\backend" switch feature/severity
git -C "$HOME\agy-lab01\backend" switch -c feature/resolve
git -C "$HOME\agy-lab01\backend" status

git -C "$HOME\agy-lab01\frontend" switch feature/severity
git -C "$HOME\agy-lab01\frontend" switch -c feature/resolve
git -C "$HOME\agy-lab01\frontend" status
```

Commit or remove any leftover changes before you continue.

## Step 2: Write the contract first

The feature: users can mark a note as resolved and choose to hide resolved notes.

Start a conversation and send:

```text
Read the current notes API. Create API.md in the backend folder that defines how to mark a note as resolved: note id, the new field, the endpoint, request, response, status codes, error format and CORS needs. Keep existing behaviour compatible. Do not change code.
```

Review and correct the contract, then commit it:

```powershell
git -C "$HOME\agy-lab01\backend" add API.md
git -C "$HOME\agy-lab01\backend" commit -m "Add resolve contract"
```

## Step 3: Plan the split

| Agent | Owns | Must not touch |
| --- | --- | --- |
| Backend | Python files in `backend` | Frontend files, `API.md` |
| Frontend | Files in `frontend` | Backend files, `API.md` |
| Tester | `backend/TESTPLAN.md` | All code |

## Step 4: Start three agents

Start three new conversations in the Project. Choose **New worktree** for each, then send one prompt to each without waiting for the others to finish.

**Backend agent**

```text
Implement backend/API.md in the backend folder only. Do not change API.md or the frontend. Then create branch agent/backend and commit your changes there.
```

**Frontend agent**

```text
Implement the user interface for backend/API.md in the frontend folder only: a Resolve button and a "Hide resolved" checkbox. Do not change backend files. Then create branch agent/frontend and commit your changes there.
```

**Tester agent**

```text
From backend/API.md, write backend/TESTPLAN.md: manual test cases with steps and expected results, including invalid and unknown ids. Use PowerShell examples. Do not read or change application code. Then create branch agent/tests and commit the file there.
```

Watch all three, and handle each approval request after reading it.

| Agent | Started | Finished | Approvals | Problems |
| --- | --- | --- | --- | --- |
| Backend | | | | |
| Frontend | | | | |
| Tester | | | | |

## Step 5: Review and merge

Read each agent's diff in **Review**. Check that it stayed inside its own area. Then merge:

```powershell
git -C "$HOME\agy-lab01\backend" merge agent/backend
git -C "$HOME\agy-lab01\backend" merge agent/tests

git -C "$HOME\agy-lab01\frontend" merge agent/frontend
```

If there is a conflict, read both sides before asking the agent for help.

## Step 6: Verify the combined result

Start the backend in one window:

```powershell
cd "$HOME\agy-lab01\backend"
python app.py
```

Start the frontend in a second window:

```powershell
cd "$HOME\agy-lab01\frontend"
python -m http.server 5500 --bind localhost
```

Run every case in `TESTPLAN.md` by hand at `http://localhost:5500` and in a third PowerShell window. Record pass or fail for each. Send any failure, with evidence, to a new conversation.

## Step 7: Try subagents

Send in a new conversation:

```text
Use two subagents in parallel to review the merged changes, one for the backend and one for the frontend. They must not edit files. Combine their findings and remove duplicates.
```

Compare this with Step 4: who decided the split, and how much could you see and control?

## Deliverables

- `API.md` and `TESTPLAN.md`
- The agent tracking table
- Test results
- Three lines on when parallel agents help and when they do not

## Assessment

| Criterion | Marks |
| --- | --- |
| Clear contract and task ownership | 3 |
| Agents run in parallel without collisions | 2 |
| Careful diff review and merge | 2 |
| Combined feature passes the test plan | 3 |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| **New worktree** not offered | Use the Software Engineering layout. Otherwise run backend and frontend in parallel, then the tester |
| Worktree lacks `API.md` | Confirm Step 2 was committed, then start a new conversation |
| Merge reports no such branch | Ask that agent which repository and branch hold its commit |
| Frontend and backend disagree | Check both against `API.md` and fix the side that differs |
| Quota runs out | Run two agents, or have trainees work in pairs |
