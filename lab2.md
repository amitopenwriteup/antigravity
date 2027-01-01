Here is **Lab 2: Plans, Artifacts & Subagents** broken down step-by-step for your **Day 2** hands-on session (building directly on your `C:\Users\john2\Desktop\agy` workspace and `calculator.py` from Day 1).

---

### Step 1: Create a Clean Day 2 Branch (3 min)

Keep `main` untouched as your safe Day 1 baseline so you or learners can reset at any time.

In the VS Code Terminal (PowerShell):

```powershell
cd C:\Users\john2\Desktop\agy
git status
git add .
git commit -m "Complete Day 1 baseline"
git checkout -b day2-plans-and-refactor

```

*Verification:* `git branch` shows `* day2-plans-and-refactor`.

---

### Step 2: Generate an Implementation Plan Before Any Code Changes (10 min)

Instead of letting the agent jump straight into editing multiple files, force a **plan-first** workflow in the Antigravity sidebar.

Send this prompt:

> `Create an implementation plan to refactor @calculator.py into a clean module with input validation, add pytest unit tests in test_calculator.py, and update README.md with usage examples. Do not edit any files yet.`

*What to inspect and teach:*

* Check which files the plan proposes to touch (`calculator.py`, `test_calculator.py`, `README.md`).
* Look for scope creep (e.g., extra dependencies or unneeded classes).
* Show learners how to push back on the plan *before* execution:
> `Revise the plan to keep the existing function names and signatures unchanged, and use standard library unittest instead of pytest so there are no external dependencies.`



*Verification:* You have a clear, approved plan artifact and **zero** files modified (`git status` is still clean).

---

### Step 3: Execute the Multi-File Refactor Step-by-Step (15 min)

Now tell the agent to execute **only** the approved plan:

> `Approved. Execute the plan step-by-step and pause for Request Review before running any terminal commands.`

*What to do as files update:*

1. Open each modified/new file in the VS Code editor or Source Control view.
2. Audit the diffs like a pull request:
* `calculator.py`: Confirm docstrings, type hints, and `ValueError` handling.
* `test_calculator.py`: Confirm happy-path + edge-case tests (division by zero, negative numbers, floats, invalid types).
* `README.md`: Confirm the usage example matches the actual function names.


3. Accept/reject individual hunks as needed.

*Verification:* All three files exist and match the approved plan.

---

### Step 4: Verify with Terminal Tests Under `Request Review` (5 min)

When the agent offers to run the test suite—or by prompting it explicitly:

> `Run the unit tests and report the results.`

* Approve the command in the `Request Review` prompt, or run it manually in PowerShell:
```powershell
python -m unittest discover -v

```



*Verification:* All tests pass (`OK`).

---

### Step 5: Test Isolated Subagent / Branch Context (15 min)

To teach context hygiene (keeping your main thread clean while delegating side tasks):

1. Start a fresh conversation or subagent thread (if your Antigravity panel shows isolated context/branch options such as `inherit` / `branch` / `share`, pick an isolated thread).
2. Run a focused secondary task—for example, a read-only code review or extra edge-case audit:
> `Review @calculator.py and @test_calculator.py for missing edge cases or readability improvements. Do not edit files; list your top 3 findings with line references.`


3. Bring only the worthwhile finding(s) back to your main thread to apply.

*Verification:* Your main refactoring thread stays uncluttered, and you get an objective second pass without bloated context.

---

### Step 6: Checkpoint Commit (2 min)

Save your clean Day 2 state before moving to Day 3 (MCP & Ops):

```powershell
git diff --stat
git add .
git commit -m "Complete Day 2 plan-first refactor and unit tests"

```

---

### Quick Trainer Gotcha to Flag in Class

* **Plan drift:** If a learner approves a plan and the agent tries to edit an unrequested file, show them how to reject that hunk and remind the agent to stick to the plan.
* **Context bloat:** Explain *why* Step 5 uses a separate thread—long conversations degrade edit accuracy and burn quota faster.

If you'd like this saved as **`lab2_vscode_antigravity.md`** in the same format as Lab 1 and Lab 1B, let me know and I'll generate the Markdown file.
