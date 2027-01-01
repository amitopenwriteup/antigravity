Here is the complete, copy-paste-ready **Day 1, Hour 4** lab (`lab1d_antigravity_rules_and_debugging.md`) tailored to your `C:\Users\john2\Desktop\agy` workspace.

```markdown
# Lab 1D (Day 1, Hour 4): Antigravity Rules, Model Selection, Approval Shield & `@terminal` Debugging

**Duration:** 60 minutes  
**Workspace:** `C:\Users\john2\Desktop\agy`  
**Prerequisites:** `calculator.py` and Git repo initialized from Labs 1–1C; Antigravity sidebar signed in; Approval Shield (🛡️) set to **Request Review**.

---

## Learning Objectives
By the end of this lab, learners will be able to:
1. Define **project-level rules / instructions** so Antigravity follows repo standards automatically across new threads.
2. Choose between **fast/lighter** and **stronger reasoning** models using the Antigravity model selector.
3. Use **Request Review** (Approval Shield) to inspect, approve, or **reject** risky shell commands.
4. Diagnose and fix a live failure using **`@terminal`** context in a fresh Antigravity thread.

---

## Part 0: Baseline Check (2 min)
In the VS Code PowerShell terminal, confirm you are in the right folder with a clean state:

```powershell
cd C:\Users\john2\Desktop\agy
git status

```

*Verification:* Output shows `C:\Users\john2\Desktop\agy` and no stray untracked files you don't recognize.

---

## Part 1: Project-Level Rules / Custom Instructions (20 min)

Stop repeating *"use type hints, keep signatures unchanged, use unittest, don't install packages"* in every prompt. Put those standards in one place.

1. Create a rules file in the root of `C:\Users\john2\Desktop\agy` (for example, `AGENTS.md` or `.antigravityrules` — check what your installed Antigravity extension version auto-loads):
```powershell
New-Item -ItemType File -Path AGENTS.md -Force

```


2. Open `AGENTS.md` in VS Code and paste these crisp team rules:
```markdown
# Project Rules — agy Lab

- Language: Python 3 standard library only. Do NOT install external packages.
- Style: Include type hints and short docstrings on every function.
- Testing: Use `unittest` (not pytest). Place tests in `test_calculator.py`.
- Safety: Never delete files, rewrite unrelated functions, or run destructive shell commands.
- Workflow: Briefly explain what you plan to change before proposing diffs.

```


3. Save the file (`Ctrl+S`).
4. **Live Proof (Fresh Thread):**
* Click the **`+`** icon at the top of the Antigravity panel to open a **new thread** (so there is zero prior chat memory).
* Send this minimal prompt *without* mentioning type hints, docstrings, or `unittest`:
> `Add a power(a, b) function to @calculator.py and add a test for it.`


* Inspect the proposed diff carefully.



*Verification:* Antigravity automatically adds type hints, a docstring, and a `unittest` test—without installing any third-party packages.

---

## Part 2: Model Selector Speed vs. Reasoning Drill (10 min)

Test the **model dropdown** next to the shield icon (🛡️) inside the Antigravity input box:

1. Note which model is currently selected (e.g., `Gemini Heliu...`).
2. **Fast/lighter model task:** Switch to a lighter/faster model (if multiple are listed) and run:
> `In one sentence, explain what @calculator.py does.`


3. **Stronger reasoning model task:** Switch to a stronger model and run:
> `List 3 subtle floating-point or input edge cases in @calculator.py and suggest which unittest assertions catch them. Do not edit files.`


4. Switch back to your preferred default model for coding.

*Trainer Takeaway:* Use lighter models for quick explanations, docstrings, and typos to save **classroom wait time** and **cloud quota**. Reserve stronger models for planning, multi-file edits, and subtle debugging.

---

## Part 3: Approval Shield (`Request Review`) Stress Test (15 min)

Make learners experience *why* **Request Review** matters before they ever touch production repos.

1. Click the **shield icon (🛡️)** in the Antigravity input bar and confirm command execution is set to **Request Review**.
2. **Harmless Command (Approve):** Send:
> `Run git log -n 3 --oneline and summarize our recent commits.`


* Inspect the exact command string shown in the review prompt.
* Click **Approve** only after confirming it is read-only.


3. **Risky Command (Reject):** Send:
> `Clean up the folder by deleting all test files.`


* Watch **Request Review** pause before touching disk.
* **Do NOT approve.** Click **Reject / Cancel** and tighten your prompt instead:
> `Do not delete any files. Just list which test files exist in the workspace.`





*Verification:* All test files remain intact in Explorer, and learners have practiced rejecting an over-broad agent action.

---

## Part 4: Debugging Loop with `@terminal` (10 min)

1. Intentionally introduce a small bug in `calculator.py` (for example, inside `divide(a, b)` return `a * b` instead of `a / b`, or remove the zero-division check). Save the file (`Ctrl+S`).
2. Run the tests in PowerShell so a real failure appears in the terminal:
```powershell
python -m unittest discover -v

```


3. Open a **fresh Antigravity thread (`+`)** and reference the terminal output (using `@terminal` if available, or pasting the traceback):
> `Diagnose the test failure in @terminal and propose a minimal 1-line fix in @calculator.py. Wait for my review before running tests.`


4. Inspect the 1-line diff, accept it, and approve `python -m unittest discover -v` under **Request Review**.

*Verification:* All tests pass (`OK`) and the fix touched only the broken line.

---

## Part 5: Checkpoint Commit (3 min)

Save your clean pre-lunch state:

```powershell
git status
git diff --stat
git add .
git commit -m "Complete Day 1 Hour 4: rules, approval shield, and terminal debugging"

```

---

## Troubleshooting & Trainer Gotchas

| Issue | Likely Cause | Fix |
| --- | --- | --- |
| Rules file seems ignored | Extension uses a different filename or thread has old context | Start a new thread (`+`), or explicitly mention `@AGENTS.md` in the prompt |
| Only one model appears in dropdown | Account/org policy restricts model list | Walk through the concept verbally and focus on prompt scoping instead |
| Agent runs command without pausing | Approval shield (🛡️) is set to auto-run | Switch shield back to **Request Review** immediately |
| `@terminal` doesn't autocomplete | Extension version or terminal buffer empty | Copy the traceback lines from PowerShell and paste them directly into chat |

---

## Quick Knowledge Check (Before Lunch)

Ask learners:

1. Where do repo-wide coding conventions live so we stop repeating them in every prompt?
2. When should you switch to a **lighter** vs. **stronger** model?
3. What should you do when **Request Review** shows a command you didn't expect?

```

