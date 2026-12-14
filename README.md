# WhatsMyJob — Career Guidance Web Application

> **Portfolio project by Arjun Shukla | Junior AI Application Developer**
>
> **Live demo:** [Open WhatsMyJob](https://whats-my-job-manu8baqberxgfhq6nqkeu.streamlit.app/) · **Source code:** [GitHub repository](https://github.com/Arjunshukla007/Whats-My-Job)

A Python and Streamlit career-guidance application for fresh graduates. It helps users explore career paths, follow a learning roadmap, practise interviews, build a resume and ask questions about PDF documents with page-level references.

## Project highlights

- Career recommendations across eight career paths using a user's degree, skills and interests.
- Four-phase learning roadmaps, adaptive daily tasks and free learning resources.
- Mock-interview practice with feedback.
- Resume builder that avoids inventing missing user details.
- PDF question answering that returns matching text with page numbers.\n- Job-description skill matching with matched skills, skill gaps, an explainable coverage score and a downloadable report.
- Job tracking and export/restore of progress.

## Important implementation note

The career-matching, job-description analysis and guidance engine is rule-based rather than generative AI. Career matching uses keyword scoring, job matching uses a maintained skill taxonomy, task plans use per-career task pools, and PDF search uses TF-IDF-style ranking over document sentences. The project does not claim LLM-powered generation.

## Features

- **Career matching:** recommends one of 8 career paths from degree, skills and interests.
- **Roadmap:** four phases (foundations, core skills, projects, job-ready) scaled to your timeline, with free resources.
- **Adaptive daily tasks:** sized to your study hours; unfinished work carries into the next 7-day plan.
- **Mentor and mock interview:** answers common fresher questions; a 5-question interview with feedback on length, results and reasoning.
- **Resume builder:** never invents facts; missing details appear as `[ADD: ...]`.
- **PDF Q&A with citations:** reads PDFs (pypdf) and returns the exact matching sentences with page numbers.
- **Job-description match:** compares profile skills with a pasted job description, surfaces matched and missing skills, and exports a report. The coverage score is keyword-based—not an ATS score or hiring prediction.\n- **Job tracker**, a downloadable **daily calendar reminder** (.ics), and **save/restore progress** (.json).
- **Animated 3D visuals** (Three.js/WebGL): a slowly rotating roadmap staircase with a bobbing orb and waving flag, and a rotating globe of career paths with pulsing nodes. Drag either one to spin it yourself.

## Run it

```bash
python -m venv .venv
.venv\\Scripts\\activate          # Windows   (macOS/Linux: source .venv/bin/activate)
pip install -r requirements.txt
streamlit run app.py
```

Or run it from anywhere by giving the file path:

```bash
streamlit run C:\\path\\to\\whatsmyjob_streamlit\\app.py
```

## Deploy for free (Streamlit Community Cloud)

1. Push this folder to a public GitHub repo (`app.py` and `requirements.txt` at the top level).
2. Go to share.streamlit.io, sign in with GitHub, click **Create app**, pick the repo, branch `main`, main file `app.py`.
3. Click **Deploy**. You get a public `*.streamlit.app` link for your resume.

## How it works

| File | Role |
|---|---|
| `engine.py` | All logic: career matching, roadmap, task planning, mentor, mock interview, resume, PDF search. Pure Python, no Streamlit. |
| `app.py` | Streamlit UI: tabs, state, callbacks, file upload/download. |
| `visuals.py` | Animated Three.js scenes (staircase and globe) embedded with `st.components.v1.html`. Needs internet for the three.js CDN. |
| `test_engine.py` | Unit tests for the engine, including job-description matching. |

The engine is **rule-based, not generative AI**: career matching is keyword scoring, task plans come from per-career task pools, and PDF search is TF-IDF-style ranking over sentences. Because search only returns sentences that exist in the PDF, every quote is verbatim and the page number is where it was found.

State lives in `st.session_state` (per visitor, so deployed users never see each other's data).
Use **More > Download my progress** to keep it between sessions.

## Tests

```bash
python -m unittest -v
```

Covers roadmap generation, task sizing, career matching, re-planning, the mock interview, resume honesty, PDF citation accuracy, job-description skill matching, every career path, and far-future day planning.

## Limitations and next steps

Career and job-description matching use a transparent keyword taxonomy rather than an LLM or ATS model; text-based PDFs only (no OCR); progress is per session unless exported. Next: optional LLM mode via an API key, user accounts with a database, more careers.

## License

MIT.
