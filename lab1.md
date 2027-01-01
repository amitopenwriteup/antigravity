# Lab 1: Antigravity + VS Code Workspace Setup & Guardrails

**Duration:** 45–60 minutes  
**Environment:** Windows (PowerShell), VS Code, Antigravity VS Code Extension, Git  
**Workspace:** `C:\Users\<username>\Desktop\agy` (or your dedicated lab folder)

## Learning Objectives

By the end of this lab, learners will be able to:

1. Bind a clean local Git repository to both VS Code and the Antigravity extension without stale workspace warnings.
2. Configure **Request Review** guardrails so shell commands never run silently during development.
3. Choose between inline **Generate code** (`Auto | Balance`) for quick single-file edits and the **Antigravity sidebar (`@file`)** for multi-file context and guarded terminal runs.
4. Use inline diff review and Git as a safety net to verify or roll back agent changes.

## Prerequisites

* VS Code installed with the **Antigravity** extension enabled and signed in.
* Git installed and available in PowerShell (`git --version`).
* Python installed (`python --version`) for running unit tests.
* A clean local folder for the lab (no existing production repos).

---

## Step 1: Bind a Clean Training Workspace (10 min)

1. Open the integrated Terminal in VS Code (``Ctrl + ` ``).
2. Create (or navigate to) a dedicated lab folder and initialize Git:
   ```powershell
   mkdir "$HOME\Desktop\agy"
   cd "$HOME\Desktop\agy"
   git init
   ```
3. Open this folder as your active VS Code workspace via **File > Open Folder…** (or run `code .`).
4. Open the **Antigravity** sidebar panel.
   * If you see **"This project is associated with a different workspace."**, click the **`⋮`** menu on the banner to re-associate it with the current folder, or click the **`+`** icon at the top of the panel to start a fresh chat bound to `agy`.
   * Confirm the workspace picker above the prompt box reads **`agy`** and **`Local Checkout`**.

### Verification
* Explorer shows `AGY` as the root folder.
* Terminal prompt ends with `\Desktop\agy>`.
* Antigravity panel shows no workspace mismatch banner.

---

## Step 2: Lock Safe Approval Defaults (10 min)

1. In the Antigravity input box, click the **shield icon** next to the model selector (`Gemini Heliu...`), or open VS Code Settings (`Ctrl + ,`) and search for `antigravity`.
2. Set terminal/command execution approval to **Request Review** (ask before running).
3. Test the guardrail by sending this prompt to Antigravity:
   > `Run git status and tell me what branch we are on.`

### Verification
* Antigravity pauses and asks for your approval **before** executing `git status`.
* Approve the command and confirm it runs inside `Desktop\agy`.

---

## Step 3: Create `calculator.py` & Compare Inline vs. Sidebar Workflows (15 min)

1. In the VS Code Explorer, create an empty file named `calculator.py` (it will appear as untracked with a `U` badge).

### Option A: Inline **Generate code** Widget (Single-File Edits)
Use the inline prompt inside `calculator.py` (`Auto | Balance`) for fast, scoped generation in the currently open file:
1. Open `calculator.py` and trigger the inline **Generate code** box.
2. Enter this prompt and press **Enter**:
   > `Create a simple calculator with add, subtract, multiply, and divide functions. Raise ValueError when dividing by zero, and include docstrings.`
3. Inspect the inline diff preview, click **Accept** or **Reject**, and save (`Ctrl + S`).

### Option B: **Antigravity Sidebar** with `@file` Context (Multi-File & Guardrails)
Use the sidebar panel when you need multi-file awareness, explicit `@file` mentions, or **Request Review** terminal commands:
1. Make a quick baseline commit in PowerShell so Git tracks your file:
   ```powershell
   git add calculator.py
   git commit -m "Initial starter calculator"
   ```
2. Click the **Antigravity** icon on the left activity bar to open the chat panel.
3. Type `@calculator.py` to attach the file as context, then run:
   > `@calculator.py Ensure divide(a, b) raises a ValueError on division by zero, and add matching unit tests in test_calculator.py.`
4. Inspect the proposed edits and accept or reject individual hunks cleanly.

### Verification
* `calculator.py` contains `add`, `subtract`, `multiply`, and `divide` (with `ValueError` handling on division by zero).
* `test_calculator.py` is created in `Desktop\agy`.
* Learners can explain **when to use inline Generate code** (single-file speed) vs. **the Antigravity sidebar** (multi-file context, approval shields, and `Request Review`).

---

## Step 4: Verify with Tests & Git Diff (10 min)

1. Run the test suite in PowerShell (or ask Antigravity to run it under **Request Review**):
   ```powershell
   python -m unittest test_calculator.py
   ```
2. Inspect what changed across the repository:
   ```powershell
   git status
   git diff
   ```
3. *(Optional rollback drill)* Practice discarding an unwanted change:
   ```powershell
   git checkout -- calculator.py
   ```

### Verification
* All unit tests pass.
* `git diff` matches only the edits you intentionally accepted.

---

## Troubleshooting & Trainer Notes

| Issue | Likely Cause | Quick Fix |
| :--- | :--- | :--- |
| **"This project is associated with a different workspace."** | Existing chat is pinned to an older folder. | Click `⋮` on the banner to re-associate, or press `+` to start a new chat; if stuck, run `Developer: Reload Window`. |
| **Terminal opens in `C:\Users\<name>` instead of `agy`** | VS Code opened without the folder as workspace root. | Use **File > Open Folder…** and select `Desktop\agy`. |
| **Inline Generate code vs. Sidebar confusion** | Learners don't know why two prompt boxes exist. | Explain: **Inline (`Auto \| Balance`)** = fast single-file edits; **Sidebar (`@`)** = multi-file context, shield icon, and `Request Review`. |
| **Command runs without asking** | Auto-run approval mode is enabled. | Click the shield icon in the prompt box and switch back to **Request Review**. |
| **Demo goes sideways mid-class** | Unwanted file mutations across multiple files. | Run `git status` and reset to your baseline commit (`git checkout -- .`). |
