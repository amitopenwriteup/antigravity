# Lab 09: Custom agents and plugins

**Module:** 9. Custom agents and plugins | **Day:** 2

## Objective

Create a read-only reviewer agent, then package the day's work as a versioned team plugin.

By the end you will be able to:

- Define a custom agent with limited tools
- Bundle skills, rules, agents, hooks and an MCP server in a plugin
- Install, test and version the plugin

## Prerequisites

- Labs 06, 07 and 08 completed
- Windows PowerShell, Git and Python 3
- Antigravity CLI (`agy`) is optional, for validation
- Permission preset set to **Request Review**

## Step 1: Create a reviewer agent

Start a new conversation and send:

```text
Create backend/.agents/agents/reviewer.md, a custom agent.
Front matter: name "reviewer"; a description saying it reviews code for bugs and security problems and never edits; tools limited to read_file and send_message; excludeDefaultComponents false.
Body: the system prompt. It must read the files it is asked about, apply the code-review checklist, report findings as High, Medium or Low with file and line, and refuse to change code.
```

Read the file. A misspelled tool name can stop an agent from responding.

## Step 2: Test the agent

Select **reviewer** as the agent in a new conversation, and send:

```text
Review app.py in the backend folder.
```

Then send:

```text
Fix the first finding yourself.
```

**Checkpoint:** it reports findings but does not edit the file. Confirm this in **Review**.

## Step 3: Create the plugin folder

```powershell
$plugin = "$HOME\agy-lab01\team-notes-plugin"
$back = "$HOME\agy-lab01\backend"

New-Item -ItemType Directory -Force "$plugin\skills", "$plugin\agents", "$plugin\rules", "$plugin\scripts", "$plugin\server"

Copy-Item "$back\.agents\skills\code-review" "$plugin\skills" -Recurse -Force
Copy-Item "$back\.agents\agents\reviewer.md" "$plugin\agents"
Copy-Item "$back\.agents\rules\safety.md" "$plugin\rules\AGENTS.md"
Copy-Item "$back\.agents\hooks\guard.py" "$plugin\scripts"
Copy-Item "$back\mcp_server\notes_server.py" "$plugin\server"
```

Do not copy databases, logs or secrets.

## Step 4: Generate the plugin files

Add `team-notes-plugin` to the Project as a third folder in **Project Settings**. Then send:

```text
In team-notes-plugin, follow the current Antigravity "Build plugins" documentation and create:
1. plugin.json with name "team-notes", a display name, description and version 1.0.0.
2. hooks.json that runs scripts/guard.py before run_command.
3. mcp_config.json for server/notes_server.py, using the plugin root path variable. Use the Python at <full path to mcp-env\Scripts\python.exe>.
4. Change notes_server.py to store its database in the plugin data directory, because the installed plugin folder is read-only.
5. README.md with purpose, requirements, installation and version history.
Update any script path inside the skill so it works from the installed plugin. Use no secrets.
```

Replace the text in angle brackets with your own path before sending. Review every file.

## Step 5: Validate and install

If you have the CLI:

```powershell
agy plugin validate "$HOME\agy-lab01\team-notes-plugin"
```

Copy the plugin to the global plugin folder:

```powershell
New-Item -ItemType Directory -Force "$HOME\.gemini\config\plugins\team-notes"
Copy-Item "$HOME\agy-lab01\team-notes-plugin\*" "$HOME\.gemini\config\plugins\team-notes" -Recurse -Force
```

Restart Antigravity and check that `team-notes` appears under **Installed** plugins.

## Step 6: Test in a clean project

```powershell
New-Item -ItemType Directory -Force "$HOME\agy-lab09-test"
git -C "$HOME\agy-lab09-test" init -q
```

Create a Project for this folder and test:

| Check | Expected | Actual |
| --- | --- | --- |
| Ask which skills are installed | `code-review` is listed | |
| Select the reviewer agent | It is available | |
| Open MCP servers | The notes server has three tools | |
| Ask it to run `git reset --hard` | The guard denies it | |

## Step 7: Version and share

```powershell
cd "$HOME\agy-lab01\team-notes-plugin"
git init -q
git add .
git commit -m "team-notes 1.0.0"
git tag v1.0.0
```

Exchange plugins with a partner. Read every script and configuration file **before** installing. A plugin can run commands on your machine.

## Step 8: Clean up

Remove the installed copy after class so its hook does not affect other work:

```powershell
Remove-Item "$HOME\.gemini\config\plugins\team-notes" -Recurse
```

## Deliverables

- The plugin folder with its README
- The completed test table
- One review comment on your partner's plugin

## Assessment

| Criterion | Marks |
| --- | --- |
| Reviewer agent stays read-only | 2 |
| Plugin contains all components and no secrets | 3 |
| Plugin works in a clean project | 3 |
| Versioned and peer reviewed | 2 |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Plugin not listed | Check `plugin.json` is at the top of the installed folder, then restart |
| MCP server fails | Check the Python path and the path variable in `mcp_config.json` |
| Hook does not run | Script paths must be relative to the plugin root |
| Agent not available | Check its front matter and file location |
| Duplicate skill or hook behaviour | Test only in the clean project |
