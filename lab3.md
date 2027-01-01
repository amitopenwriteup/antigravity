# Lab: Antigravity Core Agent Workflows (VS Code Extension)

**Duration:** 60 minutes  
**Workspace:** `C:\Users\john2\Desktop\agy`  
**Focus:** Antigravity-native features (Model Selector, Approval Shield, `@` Mentions, `/` Actions, Plan-First Artifacts, and Multi-Turn Context Hygiene)

---

## Learning Objectives
By the end of this lab, learners will be able to:
1. Navigate the Antigravity sidebar controls (model picker, approval shield, workspace selector, and thread switcher).
2. Compare **read-only**, **plan-first**, and **edit/execute** prompts inside Antigravity.
3. Use `@` mentions and `/` actions to tightly scope what the agent reads and modifies.
4. Catch and correct an over-eager agent change using Antigravity's review/approval gates.

---

## Part 1: Tour the Antigravity Control Bar (10 min)

Open the **Antigravity** panel on the left activity bar inside VS Code and locate the four controls around the `"Ask anything, @ to mention, / for act..."` input box:

1. **Workspace & Checkout Picker (`agy ▾ | Local Checkout ▾`)**
   - Verify it points to `agy` (not a stale repo).
   - *Trainer Note:* Explain that if a conversation stays pinned to an old folder, starting a fresh thread (`+` at the top of the panel) resets the binding cleanly.
2. **Model Selector (e.g., `Gemini Heliu... ▾`)**
   - Inspect available models in the dropdown.
   - *Rule of thumb for learners:* Use faster/lighter models for quick docstrings or single-line fixes; use stronger reasoning models for multi-file refactors or planning.
3. **Approval Shield (🛡️)**
   - Click the shield icon and verify terminal/command execution is set to **Request Review** (ask before running).
   - *Classroom rule:* Never leave live demos on auto-run.
4. **New Thread (`+`) & History**
   - Starting a new thread clears context bloat—crucial when switching from one task to another.

**Verification:** Confirm the workspace reads `agy`, the shield is set to **Request Review**, and you can open a fresh thread cleanly.

---

## Part 2: `@` Mentions & `/` Actions Drill (15 min)

Instead of pasting code into chat, use Antigravity's native context syntax inside the input box:

1. Type `@` and observe the autocomplete list (files like `@calculator.py`, symbols, or terminal output depending on extension version).
2. Type `/` and inspect the built-in slash actions available in your installed version of the extension.
3. Run a **scoped read-only prompt** using `@calculator.py`:
   > `Inspect @calculator.py and list any missing input validation or edge cases. Do NOT edit any files yet.`
4. Next, run a **single-line edit prompt** referencing the exact function:
   > `In @calculator.py, add type hints to divide() and raise ValueError if b == 0. Keep all other functions untouched.`

**Verification:** Antigravity only proposes edits to `divide()` and does not rewrite the rest of `calculator.py`.

---

## Part 3: The Plan-First Artifact Workflow (20 min)

Train learners to **never** let an agent refactor multiple files blindly.

1. Start a **new thread (`+`)** inside Antigravity.
2. Send this **plan-only** prompt:
   > `Create a step-by-step plan to add a simple CLI menu to @calculator.py and create unit tests in test_calculator.py using unittest. Wait for my approval before modifying any files or running commands.`
3. **Review the Plan Artifact** before approving:
   - Check which files will be created/edited.
   - Push back on anything unnecessary:
     > `Revise the plan: keep the CLI inside an if __name__ == "__main__": block and do not install any external packages.`
4. Once satisfied, approve execution:
   > `Approved. Execute step 1 and step 2, then pause at Request Review before running the tests.`
5. When Antigravity proposes running `python -m unittest discover -v`, **inspect the exact command** in the `Request Review` prompt before clicking **Approve**.

**Verification:**
- Tests execute inside `C:\Users\john2\Desktop\agy` and pass (`OK`).
- You explicitly reviewed both the **plan** and the **shell command** before anything ran.

---

## Part 4: Context Hygiene & Thread Reset Drill (10 min)

1. Notice how long the current thread is after planning, editing, and testing.
2. Open a **new thread (`+`)** and ask for an independent review:
   > `Review @calculator.py and @test_calculator.py as a strict code reviewer. Identify the top 2 edge cases not yet tested. Do not edit files.`
3. Compare the quality of the fresh-thread review to a long-thread follow-up.

*Trainer Takeaway:* One task = one Antigravity thread. Fresh threads stay accurate, faster, and burn less quota.

---

## Troubleshooting & Trainer Gotchas

| Issue | Likely Cause | Fix |
| :--- | :--- | :--- |
| Agent runs a command without asking | Approval shield (🛡️) is set to auto-run | Switch back to **Request Review** before continuing |
| Workspace warning banner appears | Thread is bound to an older folder | Click `+` to start a new thread inside `agy` |
| `@` or `/` menu doesn't show expected options | Extension version or focus outside input box | Click inside the `"Ask anything..."` box and check extension version |
| Slow or rate-limited responses (`429`) | Classroom sharing same cloud quota | Switch to a lighter model in the dropdown or pause with a pre-recorded diff |

---

## Wrap-Up Check (5 min)
Ask learners to answer:
1. When should you start a **new Antigravity thread (`+`)**?
2. What is the difference between **inline `Generate code`** and the **Antigravity sidebar panel**?
3. Why do we keep the **Approval Shield** on **Request Review** during multi-file tasks?
