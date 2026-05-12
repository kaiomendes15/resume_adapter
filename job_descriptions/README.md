# job_descriptions/

This folder contains the job postings you want your resume tailored to. It is **managed exclusively by you** — the agent will never create, modify, or delete files here.

## What to add

Create one Markdown file per job posting. Paste the full text of the job description into the file — the more complete the posting, the better the agent can extract ATS keywords and align your resume.

**Naming convention:** use a short, descriptive slug that identifies the company and/or role. This name will be used to create the output folder and PDF filename.

```
job_descriptions/
├── company_role.md
├── si_estagio_dev.md
└── google_swe_intern.md
```

## How it works

When you tell the agent to `process <filename>`, it reads this file as the first step. It analyzes:

- **Language** — determines whether to use your Portuguese or English base resume
- **Required skills and tools** — extracted as ATS keywords to integrate into your resume
- **Role focus and seniority** — used to reframe your professional summary
- **Differentials** — nice-to-have skills that the agent will highlight if you genuinely have them

## Format

Plain text or Markdown both work. If the job posting has sections (Requirements, Responsibilities, Differentials), keeping them labeled helps the agent distinguish must-haves from nice-to-haves.
