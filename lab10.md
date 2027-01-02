# Lab 05: Find and fix UI bugs with evidence

**Module:** 5. Verification with the browser | **Day:** 1

## Objective

Find UI bugs in your own browser, give Antigravity clear evidence, and prove that each fix works.

By the end you will be able to:

- Use browser developer tools to check the console and network requests
- Test a mobile screen size
- Report a bug to the agent with evidence
- Compare before and after screenshots

## Prerequisites

- Lab 03 completed, with the status notes and severity filter working
- Microsoft Edge or Google Chrome
- Windows PowerShell and Python 3
- Permission preset set to **Request Review**

## Step 1: Create a practice branch

```powershell
git -C "$HOME\agy-lab01\frontend" switch -c practice/ui-bugs
```

## Step 2: Generate a buggy page

Start a new conversation and send:

```text
This is a debugging exercise. In the frontend folder, change index.html to introduce exactly three bugs:
1. The page scrolls sideways at a width of 375 pixels.
2. One JavaScript error appears in the console when a filter is changed.
3. The input box is not cleared after a note is added successfully.
Do not add comments that point to the bugs, and do not tell me how you did it. Change no other files.
```

Approve the change without reading the diff. Then commit it:

```powershell
git -C "$HOME\agy-lab01\frontend" add .
git -C "$HOME\agy-lab01\frontend" commit -m "Practice bugs"
```

## Step 3: Start the app

In one PowerShell window:

```powershell
cd "$HOME\agy-lab01\backend"
python app.py
```

In a second window:

```powershell
cd "$HOME\agy-lab01\frontend"
python -m http.server 5500 --bind localhost
```

## Step 4: Reproduce the bugs

Open `http://localhost:5500`, then:

1. Press **F12** and open the **Console** tab.
2. Add a note and change the filter.
3. Open the **Network** tab and check each request and status code.
4. Press **Ctrl+Shift+M** while developer tools are open, and set the width to **375**.
5. Take a screenshot of each bug with **Windows+Shift+S**.

| Bug | Steps to reproduce | Expected | Actual | Screenshot |
| --- | --- | --- | --- | --- |
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

## Step 5: Fix one bug at a time

Start a **new** conversation, so the agent does not remember how it created the bugs. Attach the screenshot and send:

```text
Bug in index.html.
Steps: <your steps>
Expected: <what should happen>
Actual: <what happens>
Console message: <paste it, or "none">
Find the root cause and explain it. Then make the smallest fix for this bug only.
```

For each bug:

1. Read the explanation and the diff.
2. Refresh the page and repeat your steps.
3. Take an "after" screenshot.
4. Commit the fix:

```powershell
git -C "$HOME\agy-lab01\frontend" commit -am "Fix UI bug"
```

## Step 6: Check nothing else broke

| Check | Pass or fail |
| --- | --- |
| Status and version are shown | |
| Notes can be added, newest first | |
| Severity filter works | |
| `<b>test</b>` shows as plain text | |
| No console errors | |
| No sideways scroll at 375 pixels | |

## Step 7: Return to your working branch

```powershell
git -C "$HOME\agy-lab01\frontend" switch feature/severity
```

## Deliverables

- The completed bug table
- Before and after screenshots
- The root cause of each bug in your own words
- The completed check table

## Assessment

| Criterion | Marks |
| --- | --- |
| Bugs reproduced with clear steps | 3 |
| Root causes explained correctly | 3 |
| Fixes are small and verified | 2 |
| Before and after evidence | 2 |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| A bug does not appear | Ask the agent in the Step 2 conversation to correct that symptom |
| Old page still shows | Press **Ctrl+F5** |
| Requests fail | Check the backend is running and the page is opened at `localhost:5500` |
| Agent changes too much | Undo the change and repeat "smallest fix for this bug only" |
