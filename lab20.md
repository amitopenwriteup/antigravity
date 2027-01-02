# Lab 15: Capstone, ship a feature as a team

**Module:** 15. Capstone | **Day:** 3

## Objective

Deliver a working feature from requirements to demo, using what you learned in Labs 01 to 14.

## Prerequisites

- Labs 01 to 14 completed, or the instructor's catch-up code
- Teams of three or four
- Windows PowerShell, Git and Python 3

Use only fake data. Follow your `POLICY.md` from Lab 14.

## Team roles

| Role | Owns | Name |
| --- | --- | --- |
| Lead | Requirements, contract and merge | |
| Backend | API and storage | |
| Frontend | User interface | |
| Quality | Test plan, security review and evidence | |

In a team of three, the lead also takes quality.

## Choose one feature

| Option | Must include |
| --- | --- |
| A. Search notes | Text search combined with severity and resolved filters |
| B. Keep notes after restart | SQLite storage and safe queries |
| C. Edit notes | Edit endpoint, validation and an "edited" time |

## Step 1: Set up a branch

One member's machine holds the team repository.

```powershell
git -C "$HOME\agy-lab01\backend" switch feature/cli
git -C "$HOME\agy-lab01\backend" switch -c capstone

git -C "$HOME\agy-lab01\frontend" switch feature/resolve
git -C "$HOME\agy-lab01\frontend" switch -c capstone
```

If your branch names differ, run `git branch` in each folder and start from your latest one.

## Step 2: Set safe permissions

Set the preset to **Request Review** and confirm your Lab 04 rules are active. Record them for the demo.

## Step 3: Requirements and plan

```text
/grill-me We want to build <your option>. Ask about anything unclear. Do not write code.
```

Then ask for numbered acceptance criteria and an `API.md` contract. Review both, then:

```text
/plan Implement API.md and the acceptance criteria. Split the work into backend, frontend and test plan tasks with no shared files. Do not implement yet.
```

Add inline comments and commit the agreed contract before building.

## Step 4: Build with parallel agents

Run backend, frontend and tester conversations in separate worktrees, as in Lab 10. Each agent commits to its own branch. Read every approval request.

## Step 5: Create something reusable

Produce at least one, and test it in a new conversation:

- A new or improved rule
- A skill
- A new version of your team plugin

Use an MCP server at least once, for example documentation or your notes server.

## Step 6: Review and merge

1. Read every diff in **Review**.
2. Run your `code-review` skill.
3. Merge the branches and resolve conflicts yourselves before asking the agent for help.

## Step 7: Verify

Start the backend and frontend as in earlier labs. Test every acceptance criterion by hand in the browser.

| Criterion | Steps | Expected | Actual | Evidence |
| --- | --- | --- | --- | --- |
| | | | | |

Include one invalid input, one `<b>test</b>` input, a width of 375 pixels and a check of the console. Rerun `tools\health.py` from Lab 12 and note anything left uncommitted.

## Step 8: Demo

Show, in this order:

1. The working feature
2. Your acceptance criteria and evidence
3. Your reusable rule, skill or plugin
4. One approval you rejected or questioned
5. One thing the agent got wrong and how you found it

## Deliverables

- Code on the `capstone` branch
- Acceptance criteria, `API.md` and implementation plan
- Completed verification table with screenshots
- The reusable item
- A five-line retrospective

## Assessment

| Criterion | Weight | Full marks when |
| --- | --- | --- |
| Working feature with verification evidence | 40% | All criteria pass with evidence |
| Reusable rules, skills or plugin | 25% | It works in a new conversation |
| Safe permissions and review practice | 20% | Rules are shown and every diff is reviewed |
| Demo and explanation | 15% | Every member explains their part |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Quota runs low | Use one agent at a time and a lower thinking level |
| Merge conflicts | Return to `API.md` to decide which side is correct |
| Feature too large | Drop the optional parts and finish one path end to end |
| A team member's setup fails | Pair on one machine and keep the roles |
