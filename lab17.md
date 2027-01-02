# Lab 12: Remote work and a repository health report

**Module:** 12. Remote work | **Day:** 3

## Objective

Build a health report that you run by hand, then steer agents from a phone and run one in the cloud.

By the end you will be able to:

- Generate and run a repository health report
- Monitor and approve work on your computer from a phone
- Explain the difference between Remote Control and Remote Agents
- Choose safe settings for remote work

## Prerequisites

- Lab 11 completed
- Windows PowerShell, Git and Python 3
- A personal Google Account, or a work account that your administrator has enabled for remote use
- For the phone exercise: Android 14 or later, or iOS 26 or later

## Step 1: Generate the health report

Start a conversation in the `agy-lab01` Project and send:

```text
Create backend/tools/health.py using only the standard library. It takes folder paths as arguments and prints a Markdown report for each Git repository: current branch, uncommitted files, last five commits, TODO count in tracked files and files over 200 lines. It must be read-only. Never read .env files or anything in a secrets folder.
```

Read the script before you accept it.

## Step 2: Run it

```powershell
cd "$HOME\agy-lab01\backend"
python tools\health.py "$HOME\agy-lab01\backend" "$HOME\agy-lab01\frontend" | Set-Content "$HOME\agy-lab01\health.md"
notepad "$HOME\agy-lab01\health.md"
```

Check two of the reported values yourself with `git status` and `git log`.

Then ask the agent:

```text
Read health.md in the parent of the backend folder and suggest the three most useful actions, with reasons. Do not change any files.
```

## Step 3: Control your computer from a phone

1. Install **Google Antigravity** from Google Play or the App Store and sign in with the same account.
2. On the computer, open **Settings > Environments > Remote Control** and turn it on.
3. In the phone app, scan the QR code shown on the computer.
4. Set the permission preset to **Request Review**.
5. From the phone, send:

```text
Run tools/health.py on the backend folder and summarise the result. Do not change any files.
```

6. Read the exact command on the approval request before you approve it.

The computer must stay awake and online.

## Step 4: Run a Remote Agent

A Remote Agent runs in a Google cloud environment, not on your computer. Upload only lab code with no secrets.

1. In the App, switch the runtime from **This Computer** to **Remote**. You can also use `antigravity.google.com`.
2. Change the preset from **Turbo**, which is the default for remote runs, to **Request Review**.
3. Upload `app.py` as a project file.
4. Send:

```text
Review app.py for bugs and security problems. Report findings only.
```

## Step 5: Compare

| Question | Remote Control | Remote Agent |
| --- | --- | --- |
| Where does the code run? | | |
| Must your computer be on? | | |
| Which files can it reach? | | |
| Default permissions | | |
| Suitable for which tasks? | | |

## Step 6: Turn access off

1. Turn off **Remote Control** on the computer.
2. Delete the uploaded lab file from the remote project.

## Step 7: Commit

```powershell
git -C "$HOME\agy-lab01\backend" add tools\health.py
git -C "$HOME\agy-lab01\backend" commit -m "Add repository health report"
```

## Deliverables

- The script and one health report
- The completed comparison table
- Three team rules for remote approvals

## Assessment

| Criterion | Marks |
| --- | --- |
| Report is accurate and read-only | 3 |
| Remote approval handled carefully | 2 |
| Comparison is correct | 3 |
| Access turned off and cleanup done | 2 |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Computer not listed on the phone | Use the same account, check both are online and update the app |
| Phone not supported | Pair up with another trainee and observe |
| No **Remote** option | Check your account type with your administrator |
| Company policy blocks remote access | Do Steps 1 and 2, and watch the instructor demonstrate the rest |
