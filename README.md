# TruthLayer — AI Fact-Checking Web App

> Upload any PDF. TruthLayer extracts factual claims, cross-references them against live data, and flags each as **Verified**, **Inaccurate**, or **False** — with the correct fact provided for every discrepancy.

Built as Part 2 of the CogCulture Product Management Trainee Assessment.

---

## Live Demo

🔗 **[https://your-deployment-url.vercel.app](https://your-deployment-url.vercel.app)**
*(Replace with your actual deployed URL)*

---

## What It Does

| Step | What happens |
|------|-------------|
| **1. Upload** | User uploads a PDF (marketing doc, report, article) |
| **2. Extract** | Claude identifies all checkable claims — stats, dates, figures, org facts |
| **3. Verify** | Claude cross-references each claim using current knowledge + web search |
| **4. Report** | Each claim is labelled Verified / Inaccurate / False with explanation + correct fact + confidence score |

---

## Features

- 📄 **PDF text extraction** via PDF.js (client-side, no server needed)
- 🧠 **Two-stage Claude pipeline**: extract claims → verify each one
- 🌐 **Web search integration** using Claude's `web_search` tool for live verification
- 📊 **Confidence scores** (0–100%) per claim
- ✅ **Real fact** provided for every Inaccurate or False claim
- 🎨 **Clean, dark-mode UI** — no frameworks needed, single HTML file
- 🔑 **Client-side API key** — no backend, no data stored

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Vanilla HTML/CSS/JS (single file) |
| PDF Parsing | PDF.js (CDN) |
| AI Engine | Claude `claude-sonnet-4-6` via Anthropic API |
| Web Search | Claude's built-in `web_search_20250305` tool |
| Deployment | Vercel / Netlify / GitHub Pages (static) |

---

## Deployment (Step-by-Step)

### Option A — Vercel (Recommended, 3 minutes)

1. Fork or clone this repository
2. Go to [vercel.com](https://vercel.com) → Sign up with GitHub
3. Click **"Add New Project"** → Import your repo
4. No build settings needed (static file)
5. Click **Deploy** → done ✅

Your live URL will look like: `https://truthlayer.vercel.app`

### Option B — Netlify

1. Go to [netlify.com](https://netlify.com) → Sign up
2. Drag and drop the `factcheck_app.html` file onto the Netlify dashboard
3. Rename the file to `index.html` first
4. Netlify gives you a live URL instantly ✅

### Option C — GitHub Pages

1. Create a new GitHub repo
2. Upload `factcheck_app.html`, rename to `index.html`
3. Go to repo **Settings → Pages → Deploy from main branch**
4. Your URL: `https://yourusername.github.io/repo-name` ✅

---

## Local Development

No build step needed. Just open the HTML file:

```bash
# Clone the repo
git clone https://github.com/yourusername/truthlayer.git
cd truthlayer

# Open directly in browser
open index.html
# or
python3 -m http.server 8080
# then visit http://localhost:8080
```

---

## Usage

1. Open the deployed URL
2. Enter your Anthropic API key (starts with `sk-ant-`) — stored in browser memory only, never sent anywhere except Anthropic's API
3. Upload a PDF
4. Click **Analyze Document**
5. Review the fact-check report

**Get a free API key:** [console.anthropic.com](https://console.anthropic.com) → Create account → API Keys

---

## Design Decisions

**Why single HTML file?**
Maximum portability. Works on Vercel, Netlify, GitHub Pages, or just double-clicked locally. Zero build toolchain dependencies.

**Why client-side API key?**
Avoids needing a backend server entirely. The key is held in JS memory only — not in localStorage, not sent to any third party. This is appropriate for a demo/assessment context.

**Why a two-stage Claude pipeline?**
Separating extraction from verification improves accuracy. Asking Claude to extract and verify simultaneously causes it to hallucinate claims it didn't find. Two focused prompts produce cleaner structured output.

**Why confidence scores?**
Every GEO/fact-check tool in the market gives binary verdicts. Confidence scores give users a sense of how strongly the evidence supports each verdict — a differentiated UX detail.

---

## File Structure

```
truthlayer/
├── index.html          # Complete app (single file)
├── README.md           # This file
└── requirements.txt    # Dependencies note (all CDN-based)
```

---

## Known Limitations

- Max ~12 pages of PDF text processed (to stay within token limits)
- Scanned PDFs (image-only) are not supported — text must be selectable
- API key required (free tier at Anthropic has $5 credit, sufficient for ~50 analyses)
- Web search tool availability depends on Claude API version support

---

## Author

Built by [Your Name] for the CogCulture PM Trainee Assessment, June 2026.
