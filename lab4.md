**Yes—turning Lab 2 and Lab 3 into a real static blogging website** (clean article listing, category/tag filters, Markdown-to-HTML posts, and zero-cost hosting) is a great capstone idea because learners leave with a tangible artifact instead of just `calculator.py`.

Since search is off right now, I can't fetch `openwriteup.com` live to inspect its exact layout or stack, so this blueprint uses a **clean, modern editorial static blog** pattern that works great in VS Code + Antigravity and requires no paid backend.

---

### How It Maps to Lab 2 & Lab 3

| Lab | Antigravity Focus | Static Blog Deliverable |
| --- | --- | --- |
| **Lab 2 (Day 2)** | **Plans, Artifacts, Multi-File Edits & Context Hygiene** | Scaffold the static blog repo, generate a plan artifact, build HTML/CSS/JS templates + Markdown posts, and run a local verification server under `Request Review` |
| **Lab 3 (Day 3)** | **MCP, Verification, Security & Ops** | Connect a read-only MCP tool (e.g., local docs/content helper or repo inspector), add automated broken-link/HTML checks, enforce secret hygiene, and prepare a static deployment workflow (GitHub Pages / Netlify / Cloudflare Pages) |

---

### Lab 2: Build the Static Blog (Plan-First Workflow)

1. **Create a fresh blog folder & Git branch**
```powershell
mkdir C:\Users\john2\Desktop\agy-blog
cd C:\Users\john2\Desktop\agy-blog
git init
git checkout -b day2-blog-scaffold

```


Open that folder in VS Code so the Antigravity workspace picker reads `agy-blog`.
2. **Force a Plan-First Artifact (before any file is created)**
Send this prompt in the Antigravity sidebar (shield set to **Request Review**):
> `Create an implementation plan for a lightweight, zero-dependency static blogging website (clean editorial layout, home page with featured post + article cards, category filter pills, individual post pages, dark/light toggle, and responsive CSS). Keep it pure HTML/CSS/JS so it runs locally without Node build errors. Do not create files yet.`


*Trainer check:* Have learners review the proposed folder structure before approving:
```text
agy-blog/
├── index.html          # Home page (featured post + card grid + filters)
├── post.html           # Reusable article view
├── styles.css          # Editorial typography & responsive layout
├── app.js              # Loads posts, handles search/category filters & theme toggle
├── posts/
│   ├── posts.json      # Post metadata index (title, date, category, excerpt, slug)
│   └── sample-post.md  # Sample article content
└── README.md

```


3. **Execute Step-by-Step & Verify Locally**
Approve the plan and execute in stages. When Antigravity offers to launch a local server under **Request Review**, inspect the command and approve:
```powershell
python -m http.server 8000

```


Open `http://localhost:8000` in your browser and verify:
* Cards render cleanly on desktop and narrow mobile width.
* Category filter and dark/light toggle work with zero console errors.


4. **Context Hygiene Check (Fresh Thread Review)**
Open a **new Antigravity thread (`+`)** and run a read-only audit:
> `Review @index.html, @styles.css, and @app.js for accessibility issues, broken relative links, and mobile layout bugs. Do not edit files; list the top 3 fixes.`



---

### Lab 3: Add MCP, Verification & Deployment Ops

1. **Content & Link Verification Script**
Ask Antigravity to plan and add a small Python check script (`verify_site.py`) that validates every entry in `posts/posts.json` has a matching Markdown file and that internal links resolve. Run it under **Request Review**:
```powershell
python verify_site.py

```


2. **Wire a Read-Only MCP Tool (Optional Demo)**
Show how a local MCP server can inspect `posts/` metadata or run read-only content checks (e.g., flag missing excerpts, duplicate slugs, or overly long titles) without exposing credentials or giving write access to production.
3. **Deployment Readiness & Quota-Safe Fallbacks**
* Add a clean `.gitignore` and verify no API keys or local secrets exist in the repo.
* Walk through pushing to GitHub and enabling **GitHub Pages** (free static hosting) or Netlify.
* Remind learners of the Day 3 ops habit: if cloud quotas hit `429`, static HTML/CSS/JS edits can continue cleanly offline or with a local LLM setup (e.g., OpenCode + Ollama).



---

If you want to match **openwriteup.com**'s exact visual style (fonts, colors, nav links, hero layout), paste a quick screenshot of its homepage or describe the layout sections you want, and I'll tailor the **Lab 2** prompt and starter structure to match it.
