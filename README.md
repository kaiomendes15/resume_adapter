# Resume Adapter Agent

An AI-powered workspace that uses **Claude Code** as an intelligent agent to automatically tailor your resume to any job description — adapting content, reordering experience, and integrating ATS keywords, all while preserving your authentic professional history.

---

## What This Agent Does

Sending a generic resume to every job application is one of the most common reasons qualified candidates get filtered out before a human ever reads their resume. Modern companies use **Applicant Tracking Systems (ATS)** — automated software that scans resumes for keywords, phrases, and relevance before a recruiter sees them. If your resume doesn't match the language of the job description closely enough, it gets discarded automatically.

This agent solves that problem. Given a job description, it:

- **Detects the language** of the posting (English or Portuguese) and selects the matching base resume
- **Tailors your professional summary** to reflect the specific role, seniority level, and focus area of the position
- **Reorders and rephrases experience bullets** to foreground the skills and achievements most relevant to that job
- **Integrates ATS keywords naturally** — pulling terms directly from the job description and weaving them into your existing experience without fabricating anything
- **Generates a formatted PDF** from a JavaScript-driven document builder, producing a clean, professional output ready to submit
- **Logs approved resumes** so you always know which versions passed your review

### What the agent will never do

- Invent skills, tools, job titles, or achievements you don't have
- Modify your original base resume scripts
- Touch the job descriptions folder
- Read PDF files

Everything it writes stays inside the `adapted_resumes/` folder.

---

## Project Structure

```
gerador_curriculo/
├── CLAUDE.md                        ← Agent instructions and workflow rules
├── README.md                        ← This file
├── review_log.txt                   ← Log of approved resumes
├── package.json                     ← Node.js dependencies (docx)
├── node_modules/
│
├── job_descriptions/                ← Drop your job postings here (read-only for the agent)
│   └── job1.md
│
├── base_resumes/                    ← Your original resume scripts (read-only for the agent)
│   ├── base_pt.js                   ← Portuguese base resume
│   └── base_en.js                   ← English base resume
│
└── adapted_resumes/                 ← Agent writes here only
    └── job1/
        ├── resume_generator.js      ← Adapted resume script (copy of base + modified content)
        └── job1resume.pdf           ← Final PDF output
```

---

## How to Use

### 1. Install dependencies

```bash
npm install
```

### 2. Add your base resumes

Place your resume builder scripts inside `base_resumes/`. These are JavaScript files that use the `docx` library to define your resume structure and content. The agent will read them, understand the structure, and copy + adapt them for each job.

- `base_resumes/base_pt.js` — your resume in Portuguese
- `base_resumes/base_en.js` — your resume in English

### 3. Add a job description

Create a Markdown file inside `job_descriptions/` with the full text of the job posting:

```
job_descriptions/company_role.md
```

The filename will be used to name the output folder and PDF.

### 4. Ask the agent to process it

Open Claude Code in this project directory and run:

```
process company_role.md
```

The agent will:
1. Read and analyze the job description
2. Select the correct base resume by language
3. Tailor the content to the role
4. Create `adapted_resumes/company_role/resume_generator.js` with the adapted content
5. Ask you to review and request any changes

### 5. Review and approve

Read the generated script or ask the agent to show you the resume content. Request any changes you want — the agent will update the file and ask again.

When you're satisfied, say **"aprovado"** (or **"approved"**). The agent will then:
- Run `node adapted_resumes/company_role/resume_generator.js` to produce the PDF
- Append the entry to `review_log.txt`

### 6. Get your PDF

Your tailored, ATS-optimized resume is ready at:

```
adapted_resumes/company_role/company_roleresumo.pdf
```

---

## Requirements

- [Node.js](https://nodejs.org/) v18+
- [LibreOffice](https://www.libreoffice.org/) (used headlessly to convert `.docx` → `.pdf`)
- [Claude Code](https://claude.ai/code) CLI

To check if LibreOffice is installed:

```bash
libreoffice --version
```

---

## How the ATS Optimization Works

ATS systems score resumes by matching the text against the job description. The agent addresses this by:

1. **Keyword extraction** — identifying required skills, tools, frameworks, and role-specific terms from the posting
2. **Natural integration** — embedding those keywords into your existing bullet points where they genuinely apply, rather than stuffing them into a keyword list
3. **Summary alignment** — rewriting your professional summary to mirror the language and priorities of the specific role
4. **Section reordering** — bringing the most relevant experience and projects to the top of each section so both ATS scanners and human readers see your strongest match first

The agent never adds something you don't have. If a job requires a skill you haven't used, it will not claim you have it — that is both an integrity constraint and a practical one, since mismatches get caught in interviews.

---

## Review Log

Every approved resume is recorded in `review_log.txt`:

```
2026-05-12 | adapted_resumes/si_estagio_dev/si_estagio_devresume.pdf
```

This gives you a history of every application version you've submitted or prepared, with the date of approval.
