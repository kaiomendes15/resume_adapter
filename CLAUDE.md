# Resume Generation System — Claude Code Instructions

## Overview

This workspace adapts Kaio's base resumes to specific job descriptions. Claude Code automates the tailoring, formatting, and PDF generation. These rules apply to every session in this project.

---

## Strict Constraints

- **NEVER** modify, delete, or create files inside `/job_descriptions` — this folder is managed exclusively by the user. The `README.md` inside it must not be touched.
- **NEVER** modify files inside `/base_resumes` — these are the source-of-truth originals. The `README.md` inside it must not be touched.
- **NEVER** modify or delete `adapted_resumes/README.md`.
- **NEVER** read PDF files. Base resumes are JavaScript scripts, not PDFs.
- **NEVER** invent professional skills, titles, experiences, tools, or achievements that are not present in the base resume script or explicitly mentioned in the user's documented work history.
- File write-access is limited to:
  - `/adapted_resumes/<jobname>/` — tailored generator scripts and PDF output
  - `review_log.txt` — append only, on explicit user approval

---

## Workflow

Triggered when the user says something like "process job X" or "adapt my resume to job X":

### Step 1 — Read the job description
Read the target file from `/job_descriptions` (e.g., `job_descriptions/job1.md`).

### Step 2 — Detect language
- Job description in **English** → use the English base resume from `/base_resumes`
- Job description in **Portuguese** → use the Portuguese base resume from `/base_resumes`

### Step 3 — Read the matching base resume script
Read the appropriate JS script from `/base_resumes` (e.g., `base_resumes/base_pt.js` or `base_resumes/base_en.js`).
- Understand the document structure it defines: sections, formatting helpers, layout, and all content data.
- The script is the sole source of real professional experience — do not invent anything beyond what it contains.

### Step 4 — Tailor the content
Using the base resume script as reference, adapt the following **content only** — never alter the document structure, formatting functions, or layout logic:
- **Professional summary** — reframe to align with the role's focus and seniority
- **Experience bullet points** — reorder and rephrase to foreground relevant skills
- **Keywords** — integrate ATS keywords from the job posting naturally into existing content; do not fabricate new ones

### Step 5 — Create the job folder and the adapted generator script
1. Create directory: `adapted_resumes/<jobname>/`
2. Copy the base resume script structure entirely into `adapted_resumes/<jobname>/resume_generator.js`
3. Modify **only the content data** inside the copied script (summary text, bullet points, section ordering) — the document-building structure must remain identical to the base

### Step 6 — Request review
Tell the user the draft is ready at `adapted_resumes/<jobname>/kaio-<jobname>.md` and ask them to review it. Apply any requested changes and ask for review again. Repeat until the user explicitly approves.

### Step 7 — Generate PDF and update log (on explicit approval only)
1. Run: `node adapted_resumes/<jobname>/resume_generator.js`
   - This produces `adapted_resumes/<jobname>/<jobname>resume.pdf`
2. Append to `review_log.txt`:
   ```
   YYYY-MM-DD | adapted_resumes/<jobname>/<jobname>resume.pdf
   ```

---

## `resume_generator.js`

Each job folder contains a single `resume_generator.js` that is a **direct copy of the matching base resume script**, with only content data modified. The structure — document-building functions, formatting helpers, library imports, PDF export logic — must be identical to the base.

The script builds the `.docx` in memory, converts it to PDF via LibreOffice, and deletes the intermediate `.docx`:
```
libreoffice --headless --convert-to pdf --outdir <folder> <file>.docx
```
Output: `adapted_resumes/<jobname>/<jobname>resume.pdf`

**Important:** Always require docx via the explicit CJS build path to avoid the UMD build being loaded:
```js
require(path.join(__dirname, '../../node_modules/docx/build/index.cjs'))
```

---

## Directory Reference

```
gerador_curriculo/
├── CLAUDE.md                              ← this file
├── review_log.txt                         ← approved resume log (append only)
├── package.json                           ← Node manifest (docx dependency)
├── node_modules/                          ← installed by npm install
├── job_descriptions/                      ← READ-ONLY — user-managed
│   └── job1.md
├── base_resumes/                          ← READ-ONLY — source-of-truth JS scripts (no PDFs)
│   ├── base_en.js
│   └── base_pt.js
└── adapted_resumes/                       ← WRITE — one subfolder per job
    └── job1/
        ├── resume_generator.js            ← copy of base script with adapted content
        └── job1resume.pdf                 ← final output
```
