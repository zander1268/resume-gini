# Resume Gini 🧞

An AI-powered resume tailoring tool that builds a personal corpus of your professional history, runs expert gap analysis against target roles, and generates keyword-optimized, perfectly formatted resumes for every job you apply to.

**Engine**: Claude (claude.ai or Claude API) — no code required to use the basic workflow.

---

## How It Works

Resume Gini has two phases:

**Phase 1 — Initialization** (run once per candidate)
1. Upload your master resume (PDF)
2. Upload or paste your STAR stories / behavioral interview prep material
3. Declare your target role(s) (e.g. "Product Manager, Series B startup", "Deployment Strategist (Palantir-style)")
4. Claude runs a Mixture-of-Experts gap analysis and asks targeted elicitation questions to fill any gaps in your corpus

**Phase 2 — Resume Generation** (run for each job application)
1. Paste a job posting URL or text
2. Choose 1-page or up-to-2-pages
3. Claude tailors your corpus to the role, generates a keyword-optimized resume, applies your exact original formatting, runs an expert review pass, and outputs a `.docx` file

---

## Quickstart

### Prerequisites
- Access to [Claude](https://claude.ai) (Pro recommended for longer context) **or** the [Claude API](https://docs.anthropic.com)
- Your master resume as a PDF
- Optional but recommended: a document with your STAR stories / behavioral interview prep

### Step 1 — Start a new Claude conversation

Paste the following prompt to initialize the session:

```
I want to use Resume Gini to tailor my resume for job applications.

Please read the tool's planning documents and memory files from my workspace, then begin the Initialization phase:
1. Ask me to upload my master resume (PDF)
2. Ask me to upload or paste my STAR stories / behavioral interview prep
3. Ask me to declare my target role(s)
4. Run gap analysis and ask elicitation questions to complete my corpus

Planning docs: GOALS.MD, AGENTS.MD, TODO.MD
Memory: memory/CLAUDE.md, memory/corpus.json
```

### Step 2 — Upload your resume

When prompted, upload your master resume PDF. Claude will:
- Extract your full work history
- Detect your exact formatting spec (font, colors, margins, bullet style)
- Begin building your story corpus

### Step 3 — Upload your STAR stories

Upload or paste any behavioral interview prep, achievement documents, or project notes. The richer your input, the better Claude can tailor future resumes.

### Step 4 — Declare target role(s)

Tell Claude the role(s) you're targeting, e.g.:
- `"Product Manager at a Series B fintech startup"`
- `"Data Scientist, Marketing — FAANG"`
- `"Deployment Strategist (Palantir-style)"`

Claude will run a 6-expert panel gap analysis and ask follow-up questions to surface any missing stories.

### Step 5 — Generate a resume

Once initialized, paste a job posting:

```
Write me a resume for this role: [URL or paste job description here]
```

Claude will ask for your page preference (1 page / up to 2 pages), tailor your corpus to the role, generate the resume, run an expert review, and save the output to `resumes/{Company}/{Role}/`.

---

## File Structure

```
resume-gini/
├── README.md                        ← You are here
├── GOALS.MD                         ← Tool vision, goals, success criteria
├── AGENTS.MD                        ← Agent architecture and responsibilities
├── TODO.MD                          ← Implementation roadmap
│
├── memory/
│   ├── CLAUDE.md                    ← Working session memory (auto-updated)
│   ├── corpus.json                  ← Your STAR story corpus (auto-populated)
│   ├── gap_reports/                 ← Per-role gap analysis (auto-generated)
│   │   └── gap_report.template.json ← Schema reference
│   └── role_ideals/                 ← Cached MixtureOfExperts outputs per role
│
├── templates/
│   └── detected_format.json         ← Formatting spec extracted from your resume
│
└── resumes/
    └── {Company}/
        └── {Role}/
            └── {Title}_{Date}.docx  ← Generated resume outputs
```

---

## Privacy & Git Safety

Your corpus, gap reports, and generated resumes contain personal professional history. A `.gitignore` is included that prevents these files from being accidentally committed if you push to a public or shared repository:

- `memory/corpus.json` — your STAR stories
- `memory/gap_reports/*.json` — your gap analysis
- `memory/role_ideals/*.json` — your role ideal profiles
- `memory/CLAUDE.md` — your session state
- `resumes/**` — your generated resume files

The schema/template files and planning docs contain no personal data and are safe to share.

---

## Key Design Decisions

**Format fidelity** — Claude extracts the exact formatting spec (font family, weights, sizes, colors, margins, bullet indent values) from your original resume and applies it precisely to every generated output. No font substitutions, no layout drift.

**Corpus-grounded generation** — Every bullet traces to a verified story from your corpus. No hallucinated credentials.

**Mixture-of-Experts gap analysis** — Six expert personas (FAANG recruiter, IC hiring manager, management hiring manager, executive search, resume coach, DEI) each evaluate your corpus against the target role and identify blocking gaps, signal gaps, and genuine gaps.

**Expert review pass** — After generation, a four-lens review (formatting auditor, recruiter, hiring manager, resume coach) surfaces improvements and applies them before final output, while respecting all formatting and content constraints.

**Page count control** — Choose "1 page" (strict) or "up to 2 pages" (content-determined, never padded). Bullet length constraints adjust automatically: ≤120 chars for 1-page, ≤180 chars for 2-page.

---

## Building a Code Implementation

The planning documents describe a fully agentic implementation:

- `GOALS.MD` — Vision and success criteria
- `AGENTS.MD` — 10 agents with inputs, outputs, responsibilities, and constraints
- `TODO.MD` — 7 implementation phases with specific tasks

To build a standalone Python/Node.js implementation, see `TODO.MD` Phase 0 (scaffolding) through Phase 5 (formatting & expert review).

---

## Contributing

Pull requests welcome. See `TODO.MD` for the current backlog. Key open items include ATS simulation scoring, multi-variant generation, and a GUI wrapper.

---

## License

MIT
