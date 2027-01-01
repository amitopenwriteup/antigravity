# Lab 01: Set up a multi-folder project

**Module:** 1. Platform refresher | **Day:** 1 | **Lab time:** about 40 minutes of the 1-hour module

## Objective

Create one Antigravity Project that spans a backend and a frontend folder, then use the agent to generate the code and make a change across both.

By the end you will be able to:

- Create a Project with more than one folder
- Generate an app from a written plan
- Choose a model and thinking level to suit a task
- Review a cross-folder change before accepting it
- Say when to use the App, IDE, CLI, SDK or Remote Agents

## Prerequisites

- Antigravity App installed and signed in
- Git and Python 3 installed
- Windows 10 or later with Windows PowerShell
- Optional: Antigravity IDE or IDE extension, and Antigravity CLI (`agy`)

All commands are for PowerShell. If `python` is not recognised, use `py` instead.

## Step 1: Create two empty folders (3 min)

```powershell
New-Item -ItemType Directory -Force "$HOME\agy-lab01\backend", "$HOME\agy-lab01\frontend"
git -C "$HOME\agy-lab01\backend" init -q
git -C "$HOME\agy-lab01\frontend" init -q
```

## Step 2: Create the multi-folder Project (5 min)

1. In the left sidebar, click **Create New Project**.
2. Click **Add Folder** and select `agy-lab01/backend`.
3. Click **Add Folder** again and select `agy-lab01/frontend`.
4. Click **Next**, then **Create**.
5. Open **Project Settings** and confirm both folders are listed.

If you see no Git, terminal or permission controls, go to **Settings > General > Interface Layout** and choose **Software Engineering**.

**Checkpoint:** one Project shows two folders.

## Step 3: Generate the code with Antigravity (10 min)

1. In the message box, set the permission preset to **Request Review**.
2. Open the model selector and choose a model. Note which models your plan offers.
3. Send:

```text
/plan Build a small two-part app in this project.
Backend folder: app.py using only the Python standard library. Serve GET /api/status on localhost:8000, returning {"status": "ok"}. Return 404 for other paths. Allow CORS only from http://localhost:5500.
Frontend folder: index.html in plain HTML and JavaScript. Fetch the status and show it on the page. Show "unreachable" if the request fails.
No third-party dependencies.
```

4. Read the implementation plan, comment if anything differs from the request, then click **Proceed**.
5. Check the files in **Review**.
6. Ask the agent: `Commit the generated files in each folder with the message "Starter code".`

**Checkpoint:** `backend/app.py` and `frontend/index.html` exist and are committed. Generated code differs between trainees, which is expected.

## Step 4: Ask the agent to explain the code (3 min)

Start a new conversation, pick a low thinking level if offered, and send:

```text
List the folders in this project and explain in five lines how they communicate. Do not change any files.
```

**Checkpoint:** the answer names both folders, `/api/status` and ports 8000 and 5500.

## Step 5: Make a cross-folder change (12 min)

1. Start a new conversation and select a higher thinking level.
2. Send:

```text
/plan Add a "version" field with value "1.0.0" to the /api/status response in the backend, and display it next to the status in the frontend. Keep both apps dependency-free.
```

3. Read the implementation plan. Add at least one inline comment, for example: *Show the version as "v1.0.0"*.
4. Click **Proceed**. Approve commands only after reading them.
5. Open **Review** and check that the diff touches both folders.

**Optional (paid plans):** repeat this step in a forked conversation using **Orchestrator**, and compare the plan and speed.

## Step 6: Verify (5 min)

Start each server in its own terminal:

```powershell
cd "$HOME\agy-lab01\backend"
python app.py
```

```powershell
cd "$HOME\agy-lab01\frontend"
python -m http.server 5500 --bind localhost
```

Then send:

```text
/browser Open http://localhost:5500, confirm the status and version are shown, check the console for errors, and take a screenshot.
```

**Checkpoint:** the page shows `ok` and `v1.0.0`, with no console errors.

## Step 7: Match the surface to the task (3 min)

Fill in the last column with **App, IDE, CLI, SDK** or **Remote Agents**.

| Task | Your choice |
| --- | --- |
| Run three agents in parallel across projects | |
| Edit code by hand with inline completions | |
| Run an agent over SSH or in a CI pipeline | |
| Build a custom agent in Python | |
| Run an agent in the cloud | |

## Deliverables

- Screenshot of Project Settings showing both folders
- Both implementation plans, with your comment
- The diff and the browser screenshot
- The completed table from Step 7

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Page shows `unreachable` | Check the backend is running, and open the page at `localhost:5500`, not `127.0.0.1` |
| Old response after the change | Stop and restart the backend |
| Port already in use | Run `Get-NetTCPConnection -LocalPort 8000,5500` to find the process ID, then `Stop-Process -Id <ID>` |
| `/browser` unavailable | Open the page in your own browser. Business accounts may need local Chrome setup |

## Instructor answer key (remove before sharing)

Step 7: App, IDE, CLI, SDK, Remote Agents.

## Instructor fallback code (remove before sharing)

If a trainee runs out of quota or generation fails, run this to create the starter code:

```powershell
New-Item -ItemType Directory -Force "$HOME\agy-lab01\backend", "$HOME\agy-lab01\frontend" | Out-Null

@'
import json
from http.server import BaseHTTPRequestHandler, HTTPServer


class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path != "/api/status":
            self.send_error(404)
            return
        body = json.dumps({"status": "ok"}).encode()
        self.send_response(200)
        self.send_header("Content-Type", "application/json")
        self.send_header("Access-Control-Allow-Origin", "http://localhost:5500")
        self.end_headers()
        self.wfile.write(body)


if __name__ == "__main__":
    HTTPServer(("localhost", 8000), Handler).serve_forever()
'@ | Set-Content -Encoding utf8 "$HOME\agy-lab01\backend\app.py"

@'
<!doctype html>
<html lang="en">
<head><meta charset="utf-8"><title>Lab 01</title></head>
<body>
  <h1>Service status</h1>
  <p id="status">Loading...</p>
  <script>
    fetch("http://localhost:8000/api/status")
      .then(r => r.json())
      .then(d => document.getElementById("status").textContent = d.status)
      .catch(() => document.getElementById("status").textContent = "unreachable");
  </script>
</body>
</html>
'@ | Set-Content -Encoding utf8 "$HOME\agy-lab01\frontend\index.html"

foreach ($d in "backend", "frontend") {
    $path = "$HOME\agy-lab01\$d"
    git -C $path init -q
    git -C $path add .
    git -C $path commit -qm "Starter code"
}
```

If Git asks for your identity, set `user.name` and `user.email` with `git config --global`, then run the `foreach` block again.
