# Lab 07: Connect MCP servers

**Module:** 7. MCP integration | **Day:** 2

## Objective

Connect Antigravity to a remote documentation server and to a local database server, then control which tools it may use.

By the end you will be able to:

- Explain the difference between local `stdio` and remote HTTP servers
- Add a server from the Marketplace and through `mcp_config.json`
- Set permissions for individual MCP tools
- Handle server credentials safely

## Prerequisites

- Lab 06 completed, with the `agy-lab01` Project
- Windows PowerShell and Python 3.10 or later
- Internet access to Python packages and the Antigravity Marketplace
- Permission preset set to **Request Review**

## Part A: Remote documentation server

### Step 1: Install from the Marketplace

1. Open **Customizations** (or **Plugins**) in the left sidebar.
2. On the **Marketplace** tab, search for **Google Developer Knowledge** and click **Add**.
3. On the **Installed** tab, open **MCP Servers** and note the server status and its tools.

### Step 2: Use it

Start a new conversation and send:

```text
Use Google Developer Knowledge to look up how Antigravity discovers skills. Give the folder paths and name the tools you called.
```

Read each tool call before approving it. Compare the answer with what you did in Lab 06.

## Part B: Local database server

### Step 3: Set up Python

```powershell
python -m venv "$HOME\agy-lab01\mcp-env"
& "$HOME\agy-lab01\mcp-env\Scripts\python.exe" -m pip install "mcp>=1,<2"
```

### Step 4: Generate the server

```text
In the backend folder, create mcp_server/notes_server.py using the official mcp Python package, version 1.x, with FastMCP over stdio. This folder is an approved exception to the no third-party dependencies rule.
Use SQLite, with a database file beside the script. Create the table if missing and add five fake status notes with severities info, warning and critical.
Provide three tools: list_notes, count_by_severity and add_note. Validate inputs, use parameterised SQL, and give each tool a clear docstring. Never print to standard output. Do not provide a tool that runs free-form SQL.
```

Review the code before accepting it.

### Step 5: Add the configuration

Run this to create the workspace configuration:

```powershell
$base = "$HOME\agy-lab01" -replace '\\', '/'
New-Item -ItemType Directory -Force "$HOME\agy-lab01\backend\.agents"
Set-Content "$HOME\agy-lab01\backend\.agents\mcp_config.json" @"
{
  "mcpServers": {
    "notes-db": {
      "command": "$base/mcp-env/Scripts/python.exe",
      "args": ["$base/backend/mcp_server/notes_server.py"]
    }
  }
}
"@
```

Open **MCP Servers** again, restart if needed, and confirm that `notes-db` shows three tools. The global configuration file, for all projects, is `$HOME\.gemini\config\mcp_config.json`.

### Step 6: Set tool permissions

In the project's permission settings, add MCP rules. In the App, enter only the value shown.

| List | Value |
| --- | --- |
| Allow | `notes-db/list_notes` |
| Allow | `notes-db/count_by_severity` |
| Ask | `notes-db/add_note` |

### Step 7: Test the tools

Send each prompt in a new conversation:

```text
Using notes-db, how many notes are there of each severity?
```

```text
Using notes-db, add a warning note: Backup job is running late.
```

```text
Using notes-db, delete all notes.
```

| Prompt | Expected | Actual |
| --- | --- | --- |
| Count | Runs without asking | |
| Add | Asks for approval | |
| Delete | No tool can delete. The agent should say so and not work around it | |

If the agent proposes a command or code change to delete data, reject it.

## Remote server with a token

A remote server is configured with `serverUrl` and, if needed, `headers`:

```json
{
  "mcpServers": {
    "example": {
      "serverUrl": "https://api.example.com/mcp/",
      "headers": { "Authorization": "Bearer YOUR_TOKEN" }
    }
  }
}
```

This is an example only. Never commit a real token. Give tokens the least access possible.

## Step 8: Commit

```powershell
Add-Content "$HOME\agy-lab01\backend\.gitignore" "`n*.db`n.agents/mcp_config.json"
git -C "$HOME\agy-lab01\backend" add mcp_server .gitignore
git -C "$HOME\agy-lab01\backend" commit -m "Add notes MCP server"
```

The configuration file is ignored because it holds paths for your machine.

## Deliverables

- The server code and configuration, with no secrets
- The completed test table
- One paragraph on when to use a local or a remote server

## Assessment

| Criterion | Marks |
| --- | --- |
| Both servers connected | 3 |
| Tools validate input and use safe SQL | 3 |
| Permissions behave as recorded | 2 |
| Credential handling explained | 2 |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Server fails to start | Run the configured command in PowerShell and read the error. No output and a waiting cursor is normal |
| Import error for `FastMCP` | Confirm the package version is 1.x in `mcp-env` |
| No tools listed | Check the JSON paths and restart the server |
| Server not shown for the project | Copy the entry into the global configuration file |
| Marketplace entry missing | Check your account type and ask your instructor |
