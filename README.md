#  Resume Analyzer

An AI-powered resume analyzer that matches your resume against any job description and gives you actionable feedback — completely free.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)
![Gradio](https://img.shields.io/badge/UI-Gradio-orange?logo=gradio)
![Gemini](https://img.shields.io/badge/AI-Gemini%202.5%20Flash%20Lite%20(Free)-brightgreen?logo=google)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

##  Features

- **Match Scores** — Overall, ATS, Experience, and Skills match (0–100%)
- **Skill Gap Analysis** — Matched skills  and missing skills 
- **Strengths & Improvements** — Specific, actionable feedback
- **ATS-Optimized Rewrite** — Rewrites your professional summary for the job
- **Keyword Density Table** — Shows how often key terms appear in your resume vs. the JD
- **Beautiful Gradio UI** — Works in browser, shareable via public link
- **JSON Export** — Full structured report downloadable as `.json`

---

##  Interface Preview

```
┌─────────────────────────────────────────────────────┐
│  📄 Resume Analyzer                                 │
│  🔑 Gemini API Key: [••••••••••••••••••••]          │
├────────────────────┬────────────────────────────────┤
│  📝 Your Resume    │  💼 Job Description            │
│                    │                                │
│  [Paste here...]   │  [Paste here...]               │
│                    │                                │
├────────────────────┴────────────────────────────────┤
│           🚀 Analyze Resume                         │
├─────────────────────────────────────────────────────┤
│  📊 Full Report  │  📋 Raw JSON                     │
│                                                     │
│  Overall  ATS   Experience  Skills                  │
│   85%     78%     82%        90%                    │
│                                                     │
│  ✅ Matched Skills   ❌ Missing Skills               │
│  💪 Strengths        🎯 Improvements                │
│  ✨ Rewritten Summary                               │
│  🔑 Keyword Density Table                           │
└─────────────────────────────────────────────────────┘
```

---

##  Quick Start

### Option 1 — Google Colab (Recommended, zero setup)

1. Open `Resume_Analyzer_Gradio.ipynb` in [Google Colab](https://colab.research.google.com)
2. Click **Runtime → Run all**
3. Enter your free Gemini API key in the UI
4. Paste resume + job description → **Analyze Resume**

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

---

### Option 2 — Run Locally

**1. Clone the repo**
```bash
git clone https://github.com/your-username/resume-analyzer.git
cd resume-analyzer
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Set your API key**
```bash
export GEMINI_API_KEY=AIza_your_key_here
```

**4. Run the Gradio app**
```bash
python resume_analyzer_gradio.py
```

Then open `http://localhost:7860` in your browser.

---

##  Getting a Free API Key

This project uses **Google Gemini 2.5 Flash Lite** — free with no credit card required.

| Step | Action |
|---|---|
| 1 | Go to [aistudio.google.com](https://aistudio.google.com) |
| 2 | Sign in with your Google account |
| 3 | Click **Get API Key** → **Create API Key** |
| 4 | Copy the key — starts with `AIza...` |

**Free Gemini 2.5 Flash Lite limits:**

| Limit | Amount |
|---|---|
| Requests per minute | 15 RPM |
| Requests per day | 1,000 RPD |
| Tokens per minute | 250,000 TPM |
| Credit card required |  No |

>  **Region note:** Free tier availability varies by region. If you see `429` with `limit: 0`, create a **new Google Cloud project** at [console.cloud.google.com](https://console.cloud.google.com), generate a fresh API key linked to it in AI Studio, and try again.

---

##  Project Structure

```
resume-analyzer/
│
├── Resume_Analyzer_Gradio.ipynb   # Main app — Gradio UI (Colab or local)
├── requirements.txt               # Python dependencies
└── README.md                      # This file
```

---

##  AI Model

| Detail | Value |
|---|---|
| Provider | Google AI (Gemini API) |
| Model | `gemini-2.5-flash-lite` |
| Free tier |  Yes |
| JSON mode |  `response_mime_type="application/json"` |
| Context window | 1,000,000 tokens |
| Best for | Fast, cost-efficient structured output |

---

##  Output Example

```json
{
  "overallScore": 82,
  "atsScore": 78,
  "experienceMatch": 85,
  "skillsMatch": 90,
  "summary": "Strong match for the role with most required skills present...",
  "matchedSkills": ["Python", "Django", "AWS", "Docker"],
  "missingSkills": ["Kubernetes", "CI/CD"],
  "strengths": [
    "5+ years of relevant backend experience",
    "Quantifiable achievements (40% latency reduction)",
    "Team leadership and mentoring demonstrated"
  ],
  "improvements": [
    "Add Kubernetes or container orchestration experience",
    "Include CI/CD pipeline examples"
  ],
  "tips": [
    "Mirror exact language from the job description",
    "Quantify all achievements with metrics"
  ],
  "rewrittenSummary": "Results-driven Backend Engineer with 5+ years...",
  "rewriteReasons": [
    "Uses keywords directly from the job description",
    "Leads with a quantifiable achievement"
  ],
  "keywords": [
    { "word": "Python",     "jdCount": 3, "resumeCount": 2 },
    { "word": "Kubernetes", "jdCount": 2, "resumeCount": 0 }
  ]
}
```

---

##  Environment Variables

| Variable | Description |
|---|---|
| `GEMINI_API_KEY` | Your Google Gemini API key (starts with `AIza...`) |

**Terminal:**
```bash
export GEMINI_API_KEY=AIza_your_key_here
```

**Colab Secrets** (click 🔑 in left sidebar):
- Name: `GEMINI_API_KEY`
- Value: your key
- Toggle ON "Notebook access"

---

##  How It Works

```
User pastes Resume + Job Description
            ↓
  Gemini 2.5 Flash Lite API called
  (JSON mode — guaranteed structured output)
            ↓
  Response parsed & validated
            ↓
  Gradio renders HTML report:
  • Score cards with progress bars
  • Matched / missing skill tags
  • Strengths & improvement bullets
  • ATS-optimized summary rewrite
  • Keyword density table
```

---

##  Tech Stack

| Tool | Purpose |
|---|---|
| [Gemini 2.5 Flash Lite](https://ai.google.dev) | Free AI model for analysis |
| [Gradio](https://gradio.app) | Python web UI framework |
| [google-generativeai](https://pypi.org/project/google-generativeai/) | Official Gemini Python SDK |

---

##  Troubleshooting

**`429 TooManyRequests` / `limit: 0`**
> Free tier not available on your Google Cloud project. Create a new project at [console.cloud.google.com](https://console.cloud.google.com), then generate a new API key in [AI Studio](https://aistudio.google.com) linked to that project.

**`Invalid API Key`**
> Make sure your key starts with `AIza` and was copied in full without extra spaces.

**`JSON parse error`**
> Rare edge case — click Analyze again. The model occasionally adds preamble text despite JSON mode being enabled.

**`ModuleNotFoundError`**
> Run `pip install -r requirements.txt` to install all dependencies.

---

##  Contributing

Pull requests are welcome!

1. Fork the repo
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m 'Add my feature'`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a Pull Request

---

##  License

MIT License — free to use, modify, and distribute.

---

## ⭐ If this helped you land a job, give it a star!
