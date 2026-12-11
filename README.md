# 🎯 Job Application Agent

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-USERNAME/job-application-agent/blob/main/Job_Application_Agent_final.ipynb)

**A free, multi-agent AI system that tailors your resume to a specific job, without making anything up.**

Built by **Utkarsh** for **CIS 698 (Independent Study), Cleveland State University**, after completing
DeepLearning.AI's *LangChain: Chat with Your Data* and *Agentic AI* (Andrew Ng).

---

## What it does

Give it your resume (PDF) and a job description, and six AI agents work together:

| # | Agent | What it does | Agentic pattern |
|---|---|---|---|
| 1 | **Job analyzer** | Turns the job posting into structured JSON: required skills, nice-to-haves, keywords | Structured output |
| 2 | **Matcher** | Searches your resume for evidence of each skill; an agent with a `search_resume` tool double-checks the misses | Tool use |
| 3 | **Writer** | Rewrites your summary and bullets for this job, using only facts from your resume | Multi-agent |
| 4 | **Critic** | Reviews each bullet and sends it back for fixes | Reflection |
| 5 | **Career coach** | Builds a learning plan for every missing skill | Multi-agent |
| 6 | **Cover letter writer** | Drafts a short, natural cover letter | Multi-agent |

A **scorecard** then compares your original and tailored resume: keyword coverage, required-skill coverage,
and a count of possibly invented skills (which should always be 0).

## It won't lie for you

The agent **never adds a skill you don't have**, even when the job asks for it. Two code-based guards enforce this:

- Before the critic reviews a draft, plain code lists any job skill that appears in the draft but **not** in your
  original resume. The draft can't be approved until those are removed.
- When the matcher claims it found a skill, the evidence line it quotes must actually exist in your resume.

Instead of faking skills, the **career coach** tells you what you'd need to learn for jobs like this:

| Column | Example |
|---|---|
| Skill / Priority | Backend services · Must have |
| Why the job needs it | Building scalable services for keyword management |
| What to learn | Microservices, Docker, Kubernetes, REST API design |
| Free resource | Docker Docs |
| Time estimate | 3 weeks (2–3 hrs/day) |
| Mini project to prove it | Build a keyword-management microservice with Docker |

---

## How to run it

Everything runs **for free** on Google Colab, using an open-source model (Qwen 2.5) through Ollama. No paid API or API key is needed.

> **Why Google Colab?** All development, testing and the results below were run on Google Colab, because my
> personal laptop has limited GPU power. Running a 7B–14B language model needs a capable GPU, and Colab provides
> one (T4, L4 or A100) for free or with Colab Pro. The code itself isn't tied to Colab: on a computer with a
> strong enough GPU, it can run locally with Ollama.

1. Click **Open in Colab** above (or upload the notebook at [colab.research.google.com](https://colab.research.google.com)).
2. **Runtime → Change runtime type → GPU** (T4 on free Colab; L4 or A100 on Pro).
3. Run the cells **top to bottom** with **Shift + Enter**:
   - **Part 0–1:** turn on the GPU, install Ollama, download the model (about 5 minutes the first time).
   - **Part 2:** build the agent piece by piece. Upload a resume when asked (try `sample_resume.pdf`) and paste a job description.
   - **Part 3:** run all six agents and download the results as `application_kit.md`.
   - **Part 4:** launch the web app, which appears right inside the notebook.

A full run takes about 1–3 minutes with the 7B model.
See [`docs/Run_Guide.pdf`](docs/Run_Guide.pdf) for detailed steps and troubleshooting.

---

## Results

I tested it on my own resume against two real job postings (both runs on Google Colab):

| Job | Required skills | Keyword coverage (before → after) | Invented skills | Missing skills in learning plan |
|---|---|---|---|---|
| Database Engineer | 20 | 0% → 0% | **0** | 22 |
| Backend Engineer (ad tech / ML) | 10 | 11.1% → 11.1% | **0** | 10 (about 22 weeks of study) |

**What worked:** zero invented skills in both runs, truthful bullets built from real experience,
and detailed learning plans with time frames.

**What needs work:** keyword matching is too literal (e.g. "API integrations" didn't match "integrated 5+ third-party
systems through APIs"), weak evidence was sometimes accepted, and the honesty check doesn't yet cover the cover letter.
Full analysis is in [`docs/Report.pdf`](docs/Report.pdf).

---

## Repository contents

```
job-application-agent/
├── Job_Application_Agent_final.ipynb   # the notebook: run this
├── sample_resume.pdf                   # fictional resume for testing
├── README.md
└── docs/
    ├── Report.pdf                      # full independent-study report
    ├── Code_Guide.pdf                  # what each part of the code does
    └── Run_Guide.pdf                   # step-by-step run instructions
```

## Tech stack

- **Python**, written from scratch with no agent framework, so every step is visible
- **Qwen 2.5 (7B / 14B)** open-source model via **Ollama**
- **pypdf** (resume PDFs), **BeautifulSoup** (job pages), **pandas**
- **Streamlit** web app
- **Google Colab Pro** (GPU), used for all development and testing because my laptop's GPU was too limited to run the model

## Limitations

- A 7B model writes less polished text than GPT-4-class models and occasionally breaks its JSON output (the code retries).
- Keyword matching uses exact phrases plus a synonym list, so it can miss skills described in different words.
- Many job sites block scraping, so pasting the job description is more reliable than a link.
- Colab sessions are temporary: after a disconnect, run the notebook from the top again.

## Next steps

1. Smarter, meaning-based matching using embeddings (from the LangChain course).
2. Make sure every skill you have stays visible in the tailored resume, and run the honesty check on the cover letter too.
3. Evaluate on more job postings and compare the 7B and 14B models.
4. Rebuild the workflow in LangGraph and compare it with this from-scratch version.

## Courses

- [LangChain: Chat with Your Data](https://www.deeplearning.ai/courses/langchain-chat-with-your-data) (Harrison Chase)
- [Agentic AI](https://www.deeplearning.ai/courses/agentic-ai) (Andrew Ng)
