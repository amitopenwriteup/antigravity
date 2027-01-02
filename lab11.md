# Lab 06: Build a code review skill

**Module:** 6. Agent Skills | **Day:** 2

## Objective

Package your team's review checklist as an Antigravity skill with a helper script.

By the end you will be able to:

- Create a skill with `SKILL.md`, a script and a reference file
- Write a description that loads the skill at the right time
- Call a skill by name
- Improve a skill with `/learn`

## Prerequisites

- Lab 03 completed, on the `feature/severity` branch
- Windows PowerShell, Git and Python 3
- Permission preset set to **Request Review**

## Skill or rule?

| Use | For | Loaded |
| --- | --- | --- |
| Rule | Standards that always apply | Every time |
| Skill | A multi-step procedure | Only when relevant, or when called |

Antigravity first reads only each skill's `name` and `description`. It opens the full instructions when a request matches.

## Step 1: Generate the skill

Start a new conversation and send:

```text
Create a workspace skill in the backend folder at .agents/skills/code-review/ with:
1. SKILL.md with YAML front matter: name "code-review", and a description saying it reviews uncommitted Python, HTML and JavaScript changes, and is not for writing new features.
2. scripts/check.py, standard library only, read-only. It takes folder paths as arguments, looks at lines added in uncommitted and untracked files, and reports innerHTML, print( used for debugging, TODO, and possible hard-coded secrets, with file and line number. Never print a secret's value.
3. references/checklist.md covering correctness, input validation, security, error handling and readability.
SKILL.md must tell you to run the script first, then apply the checklist, and report findings as High, Medium or Low. Do not edit code during a review.
```

Read all three files in **Review** before accepting them.

**Checkpoint:** the files exist in this layout.

```text
backend\.agents\skills\code-review\
    SKILL.md
    scripts\check.py
    references\checklist.md
```

## Step 2: Create code with problems

```powershell
Set-Content "$HOME\agy-lab01\backend\debug_helper.py" @'
def show(note):
    print("DEBUG", note)  # TODO remove
    api_key = "FAKE-12345-NOT-REAL"
    return note
'@
```

## Step 3: Test the script yourself

```powershell
cd "$HOME\agy-lab01\backend"
python .agents\skills\code-review\scripts\check.py "$HOME\agy-lab01\backend" "$HOME\agy-lab01\frontend"
```

**Checkpoint:** it reports the debug print, the TODO and the fake key, without showing the key.

## Step 4: Use the skill

Start a new conversation and send:

```text
Review my uncommitted changes.
```

Check that the agent loaded `code-review`. Then call it by name in another new conversation:

```text
/code-review
```

## Step 5: Test when it should not load

Send in a new conversation:

```text
Explain what GET /api/notes does. Do not change any files.
```

| Prompt | Should the skill load? | Did it? |
| --- | --- | --- |
| Review my uncommitted changes | Yes | |
| `/code-review` | Yes | |
| Explain what `GET /api/notes` does | No | |

If a result is wrong, edit the `description` and test again.

## Step 6: Improve the skill

In a review conversation, send:

```text
Always include a one-line suggested fix for each finding, and end with "Safe to commit: yes or no".
```

Then send:

```text
/learn
```

Check that the proposal updates the `code-review` skill, not a general rule. Read it before approving.

## Step 7: Clean up and commit

```powershell
Remove-Item "$HOME\agy-lab01\backend\debug_helper.py"
git -C "$HOME\agy-lab01\backend" add .agents
git -C "$HOME\agy-lab01\backend" commit -m "Add code review skill"
```

## Extension

Move a copy to `$HOME\.gemini\config\skills\code-review\` to use it in all your projects. Update the script path in `SKILL.md`.

## Deliverables

- The skill folder
- The script output and one review report
- The completed loading test table

## Assessment

| Criterion | Marks |
| --- | --- |
| Skill structure and description are correct | 3 |
| Script finds the problems without exposing the key | 3 |
| Skill loads only when relevant | 2 |
| One improvement made and verified | 2 |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Skill does not appear | Check the folder path and the front matter, then start a new conversation |
| Script finds nothing | Confirm `debug_helper.py` is not committed |
| Skill loads for the wrong requests | Add "Do not use for..." to the description |
| `/learn` creates a rule instead | Reject it and ask it to update the skill |
