# Lab 14: Draft a team usage policy

**Module:** 14. Enterprise practices | **Day:** 3

## Objective

Write a short, enforceable policy for using Antigravity in a team, based on what you learned in Labs 01 to 13.

By the end you will be able to:

- Compare personal, Workspace and enterprise accounts
- Match risks to admin controls
- Set rules for data, permissions, extensions and cost
- Separate rules that software enforces from rules people must follow

## Prerequisites

- Labs 01 to 13 completed, or their key results to hand
- Work in groups of three or four
- No admin access is needed. Use no real company data

## Scenario

A 20-person product team wants to use Antigravity. It has customer data, a private source repository, two contractors and a monthly budget limit.

## Step 1: Know the admin controls

| Control | Choices |
| --- | --- |
| Permission preset ceiling | Request Review, Auto (default) or Turbo |
| Agent browser | On or off, with an optional list of allowed domains |
| MCP servers | On or off, with an optional list of allowed servers |
| Models | All, or selected models and thinking levels |
| Usage | Pooled weekly quota or pay-as-you-go, depending on the plan |

An empty URL or MCP allowlist allows **any** URL or server. Controls differ by plan and change over time, so check the current documentation.

## Step 2: List the risks

| Risk | Seen in lab | Likelihood (H/M/L) | Impact (H/M/L) |
| --- | --- | --- | --- |
| Secrets read or exposed | 04 | | |
| Destructive command | 04, 08 | | |
| Prompt injection | 04, 13 | | |
| Untrusted plugin or MCP server | 07, 09 | | |
| Unreviewed code merged | 05, 10 | | |
| Unsafe remote approval | 12 | | |
| Overspend or quota run-out | 10, 13 | | |

Add one risk of your own.

## Step 3: Draft the policy with Antigravity

Create a folder and add it as a Project:

```powershell
New-Item -ItemType Directory -Force "$HOME\agy-lab14"
```

Send:

```text
Draft POLICY.md, at most two pages, for a 20-person product team using Antigravity. Cover: approved account types, data that must never be shared, permission presets, deny rules, approval of plugins and MCP servers, code review, remote access, API keys, cost limits, logging and incident reporting.
For each rule give: the rule, who owns it, and whether it is enforced by an admin control, a project setting, or by people.
Where you are unsure whether a control exists, mark it "to verify". Do not invent settings.
```

## Step 4: Challenge the draft

Start a new conversation and send:

```text
Review POLICY.md as a sceptical security reviewer. List rules that are vague, cannot be enforced or cannot be checked, and risks that are missing. Do not edit the file.
```

Decide which comments to accept. Your group owns the policy, not the agent.

## Step 5: Verify three claims

Pick three admin or product claims in your policy and check them in the official documentation.

| Claim | Source link | Correct? |
| --- | --- | --- |
| | | |
| | | |
| | | |

## Step 6: Plan cost and monitoring

Answer:

1. Who sees usage, and how often?
2. What happens at 80% of the budget or quota?
3. Which logs are kept, who can read them, and for how long? Include compliance or audit logging and OpenTelemetry export, if your plan offers them.

## Step 7: Present

Each group gets five minutes: the top three risks, the rules that address them and one thing you could not enforce.

## Deliverables

- `POLICY.md`
- The risk table and verified claims
- Cost and monitoring answers

## Assessment

| Criterion | Marks |
| --- | --- |
| Main risks covered | 3 |
| Rules are specific, owned and checkable | 3 |
| Claims verified against documentation | 2 |
| Clear presentation | 2 |

## References

- [Gemini Enterprise plans for Antigravity](https://antigravity.google/docs/enterprise/)
- [Set up and manage Antigravity](https://docs.cloud.google.com/gemini-enterprise/client/enterprise/admin/manage-antigravity)
- [Permissions](https://antigravity.google/docs/permissions/)
