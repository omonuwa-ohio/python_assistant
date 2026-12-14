# Python Error Helper

Beginner-friendly Python error diagnosis with progressive hints.
Stack: HTML/CSS/vanilla JS + Cloudflare Pages Functions + Gemini API (any OpenAI-compatible provider works). No database, no frameworks.

```
python-learning-assistant/
├── index.html               UI + error extraction + keyword retrieval + feedback counters
├── data/knowledge.json      Knowledge base (edit freely)
├── functions/api/diagnose.js  Secure server endpoint (holds the AI key)
├── package.json             Scripts (npm run dev / deploy)
├── .dev.vars.example        Template for your local secret
├── .gitignore
└── README.md
```

## 1. Prerequisites (Windows 10/11 and Ubuntu)

- Node.js 18+ (check: `node -v`)
- A free Gemini API key: https://aistudio.google.com/apikey
- Git + a GitHub account (for deployment)

## 2. Install (once, inside the project folder)

Windows (PowerShell or Command Prompt) and Ubuntu are the same:

```
npm install
```

## 3. Add your API key locally

Windows PowerShell:
```
Copy-Item .dev.vars.example .dev.vars
notepad .dev.vars
```
Windows Command Prompt:
```
copy .dev.vars.example .dev.vars
notepad .dev.vars
```
Ubuntu:
```
cp .dev.vars.example .dev.vars
nano .dev.vars
```
Replace `your_api_key_here` with your real key and save.
(`.dev.vars` is git-ignored. Never commit it.)

## 4. Run locally

```
npm run dev
```
Open http://localhost:8788 in your browser. Do NOT open `index.html` by double-clicking: the `/api/diagnose` function only works through this command.

If port 8788 is busy, change the number in `package.json`.

## 5. Quick test

Paste this and click **Diagnose**:
```
Traceback (most recent call last):
  File "app.py", line 3, in <module>
    print(total)
NameError: name 'total' is not defined
```
Also try: a full terminal transcript with several runs (it should pick the last error), random text like `hello` (should say no error found), and Yes/No feedback.

## 6. Deploy (GitHub + Cloudflare Pages)

1. Create a GitHub repo and push:
   ```
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/<you>/python-learning-assistant.git
   git push -u origin main
   ```
2. Cloudflare dashboard → Workers & Pages → Create → Pages → Connect to Git → select the repo.
3. Build settings: Framework preset **None**, Build command **(leave empty)**, Build output directory **/** (or `.`).
4. After the first deploy: Settings → Variables and Secrets → add **AI_API_KEY** (type: Secret) for Production (and Preview if you use branches). Optional: **AI_MODEL**.
5. Redeploy (Deployments → Retry) so the secret takes effect.
6. Every `git push` to `main` now redeploys automatically.

## 7. Before submitting (checklist from the PRD)

- [ ] Search your repo for your key: it must not appear anywhere (`.dev.vars` not committed)
- [ ] Test: common errors, multi-run transcripts, Windows and Linux paths, with and without code
- [ ] Test failures: wrong key (expect "rejected credentials"), no internet, very long input
- [ ] Yes/No counters update (browser DevTools → Application → Local Storage → `pyAssistantFeedback`)
- [ ] Nothing else is stored in LocalStorage

## Troubleshooting

| Problem | Fix |
|---|---|
| "The server is not configured yet" | `.dev.vars` missing or key empty (local), or secret not set and redeployed (Cloudflare) |
| "rejected the server's credentials" | Wrong or expired API key |
| "model is unavailable" | Set `AI_MODEL` to another model from your provider (e.g. gemini-2.5-flash-lite) |
| "rate limit reached" | Free tier limit. Wait a minute |
| `wrangler` not recognised | Run `npm install` in the project folder, then use `npm run dev` |
| Windows: scripts disabled in PowerShell | Use Command Prompt, or run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` |

## Adding knowledge

Add an object to `entries` in `data/knowledge.json`. Fields: `name`, `category` (e.g. `NameError`), `keywords` (lowercase phrases likely to appear in the error), `explanation`, `common_causes`, `correction`, `corrected_code`. Validate the JSON before pushing.
