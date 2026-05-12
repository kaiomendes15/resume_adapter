# base_resumes/

This folder contains your original, canonical resume scripts. They are the **single source of truth** for your professional history — the agent reads them but will never modify them.

## What to add

Add one JavaScript file per language. Each file uses the `docx` library to define both the **document structure** (formatting helpers, layout, section order) and the **content data** (your actual experience, skills, education, projects).

```
base_resumes/
├── base_pt.js    ← Portuguese resume
└── base_en.js    ← English resume
```

## How it works

When the agent processes a job description, it reads the matching base script and:

1. **Understands the structure** — all document-building functions, formatting helpers, and layout logic
2. **Extracts your real content** — every skill, experience bullet, project, and achievement listed becomes the pool it can draw from
3. **Copies the script** into the job's output folder and modifies only the content data to fit the role — the structure is never touched

This means every adapted resume is guaranteed to have the exact same visual format and document quality as your original. Only the words change, never the layout.

## Important rules

- Keep your full, unabridged experience in these files. The agent tailors by selecting and rephrasing what exists here — it cannot highlight something that isn't in this file.
- Never remove a skill or experience from the base just because it wasn't relevant to the last job. The base is your complete history.
- The agent will never add skills or experiences you don't have, even if a job description requires them.
