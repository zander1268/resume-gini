# TODO.MD — Resume Tailoring Tool Implementation Roadmap

## Changelog
- **Issue #1 (Format fidelity)**: Added tasks 1.4–1.6 for precise formatting extraction and `detected_format.json` schema. Updated Phase 5 to specify exact-match formatting requirements.
- **Issue #2 (Page count selection)**: Added task 4.0 for page count prompt at generation time. Updated 4.5–4.8 to consume `page_preference`. Updated 5.2 to enforce page limits without silent truncation.

---

## Implementation Philosophy

Build iteratively. Each phase delivers standalone value. A great corpus and precise format spec are the foundations everything else depends on.

**Status Legend**: `[ ]` Not started · `[~]` In progress · `[x]` Complete · `[!]` Blocked

---

## Phase 0 — Project Scaffolding

- [ ] **0.1** Create project directory structure:
  ```
  /resume-tool/
    ├── agents/
    │   ├── orchestrator.py
    │   ├── ingestion.py
    │   ├── corpus.py
    │   ├── mixture_of_experts.py
    │   ├── gap_analysis.py
    │   ├── elicitation.py
    │   ├── generation.py
    │   ├── formatting.py
    │   └── file_output.py
    ├── memory/
    │   ├── corpus.json
    │   ├── role_ideals/
    │   └── gap_reports/
    ├── resumes/
    │   └── index.md
    ├── templates/
    │   └── detected_format.json   ← extracted from user's resume during ingestion
    ├── prompts/
    │   ├── experts/
    │   └── generation/
    ├── CLAUDE.md
    ├── config.yaml
    └── main.py
  ```

- [ ] **0.2** Set up Python environment with dependencies:
  - `anthropic` (Claude API SDK)
  - `python-docx` for `.docx` parsing and generation
  - `pdfplumber` for PDF resume parsing and formatting extraction
  - `beautifulsoup4` + `httpx` for job posting URL scraping
  - `tiktoken` for token budget management
  - `jinja2` for prompt templating
  - `rich` for CLI formatting and progress display

- [ ] **0.3** Initialize `config.yaml` with model settings, temperature per agent, token limits, output paths

- [ ] **0.4** Initialize `CLAUDE.md` with session state schema:
  ```yaml
  stage: initialization | generation
  target_roles: []
  corpus_complete: false
  page_preference: null          # "1_page" | "up_to_2_pages"
  active_gap_report: null
  last_elicited_role: null
  ```

- [ ] **0.5** Initialize `memory/corpus.json` and `templates/detected_format.json` with empty schemas

---

## Phase 1 — Initialization: Ingestion Pipeline

### 1A — File Parsing

- [ ] **1.1** Build resume text parser (IngestionAgent):
  - Accept `.docx` and `.pdf` inputs
  - Extract structured data: job titles, companies, date ranges, bullets, education, skills, certifications
  - Output: `memory/corpus.json` seed

- [ ] **1.2** Build STAR story document parser:
  - Accept `.docx`, `.pdf`, or plain text
  - Parse and map each story to Situation / Task / Action / Result
  - Associate each story with the most likely employer/role
  - Output: Array of partial story objects → append to `corpus.json`

- [ ] **1.3** Build target role registry parser:
  - Accept free-text list of target roles
  - Normalize and classify each role by domain
  - Store in `CLAUDE.md` and `memory/role_registry.json`

### 1B — Formatting Spec Extraction ← Issue #1 fix

- [ ] **1.4** Build formatting spec extractor using `pdfplumber` (for PDFs) and `python-docx` (for DOCX):
  - Extract all of the following and save to `templates/detected_format.json`:
    - Font family names and weights per element type (use `pdfplumber` char-level font metadata for PDFs)
    - Font sizes in pt per element (name, contact, section header, company, role title, body, bullet marker)
    - Color hex values for text elements and rule/line elements
    - Page dimensions and margin measurements (convert pts to DXA: multiply by 20)
    - Section header style: detect all-caps, rule placement (above/below), font/size
    - Bullet character, marker size, left and hanging indent measurements (in DXA)
    - Bullet text pattern detection: LLM pass to classify "bold-label: body" vs. plain vs. other
    - Summary/tagline section structure detection
    - Company entry structure: detect name/date row, sub-description line, role title line

- [ ] **1.5** Define and validate `detected_format.json` schema:
  ```json
  {
    "font": {
      "name": { "family": "Open Sans", "weight": "SemiBold", "size_pt": 22 },
      "contact": { "family": "Open Sans", "weight": "Light", "size_pt": 10 },
      "section_header": { "family": "Open Sans", "weight": "Light", "size_pt": 10, "all_caps": true },
      "company": { "family": "Open Sans", "weight": "SemiBold", "size_pt": 12 },
      "role_title": { "family": "Open Sans", "weight": "SemiBold", "size_pt": 10 },
      "body": { "family": "Open Sans", "weight": "Light", "size_pt": 10 },
      "bullet_marker": { "family": "Open Sans", "weight": "Light", "size_pt": 12 }
    },
    "colors": {
      "all_text": "#000000",
      "rule_lines": "#000000"
    },
    "page": {
      "width_dxa": 12240,
      "height_dxa": 15840,
      "margin_left_dxa": 720,
      "margin_right_dxa": 720,
      "margin_top_dxa": 864,
      "margin_bottom_dxa": 1008
    },
    "section_header": {
      "rule_above": true,
      "rule_below": false,
      "all_caps": true,
      "rule_color": "#000000",
      "rule_weight_pt": 0.75
    },
    "bullets": {
      "character": "•",
      "marker_size_pt": 12,
      "indent_left_dxa": 316,
      "indent_hanging_dxa": 196,
      "text_pattern": "bold_label_colon_light_body"
    },
    "summary_section": {
      "present": true,
      "title_line": true,
      "title_size_pt": 12,
      "title_weight": "SemiBold",
      "body_size_pt": 10,
      "body_weight": "Light"
    },
    "company_entry": {
      "has_sub_description": true,
      "has_employment_type_line": true,
      "date_right_aligned": true
    }
  }
  ```

- [ ] **1.6** Build formatting spec validation and flag system:
  - If any required field cannot be extracted, set to `null` and add to `flags[]` list
  - OrchestratorAgent surfaces flagged fields to user at end of ingestion
  - User confirms or manually provides missing values before generation unlocks

### 1C — Corpus Finalization

- [ ] **1.7** Build CorpusAgent CRUD layer:
  - `add_story(story_object)` → validate schema, append to `corpus.json`
  - `get_stories(filters)` → query by employer, skill_tag, theme_tag, date range
  - `update_story(story_id, updates)` → with user confirmation
  - `get_completeness_report(role)` → % coverage vs. role ideal

- [ ] **1.8** Write story schema validator:
  - Enforce presence of all STAR components
  - Warn (not block) on missing `quantified_impact`
  - Auto-generate `skill_tags` and `theme_tags` via LLM classification

---

## Phase 2 — Initialization: Expert Gap Analysis

- [ ] **2.1** Build MixtureOfExpertsAgent with 6 expert persona prompts
- [ ] **2.2** Build ATS keyword seeder (fetch 3–5 real job postings per target role via web search)
- [ ] **2.3** Build role scoring function (score corpus vs. role ideal; classify gaps a/b/c)
- [ ] **2.4** Build GapAnalysisAgent with elicitation plan generator
- [ ] **2.5** Present gap report to user with honest type-c disclosures

---

## Phase 3 — Initialization: Conversational Elicitation

- [ ] **3.1** Build ElicitationAgent conversation loop
- [ ] **3.2** Build story completeness validator (require all 4 STAR + quantifiable result)
- [ ] **3.3** Build dynamic branching for unexpected stories
- [ ] **3.4** Build session persistence (save after every story; allow pause/resume)
- [ ] **3.5** Build corpus completion gate (re-run gap analysis after each session; surface completion status)

---

## Phase 4 — Resume Generation Pipeline

### 4A — Page Count Selection ← Issue #2 fix

- [ ] **4.0** Build page count prompt in OrchestratorAgent:
  - Triggered at the start of every generation request, before any other generation step
  - Present two options: "1 page" or "Up to 2 pages"
  - "Up to 2 pages" means content-determined length, max 2 — explicitly NOT padded to fill 2 pages
  - Store selection as `page_preference` in `CLAUDE.md`
  - Pass `page_preference` as explicit parameter to GenerationAgent (step 4.5) and FormattingAgent (step 5.1)

### 4B — Job Posting Analysis

- [ ] **4.1** Build job posting fetcher (URL scrape + pasted text fallback)
- [ ] **4.2** Build keyword extractor (hard requirements, soft signals, scope expectations, seniority vocabulary)

### 4C — Corpus-to-Job Matching

- [ ] **4.3** Build corpus relevance ranker (semantic similarity vs. job posting)
- [ ] **4.4** Build story selection optimizer (cover most critical requirements; fill bullet count per page mode)

### 4D — Content Generation

- [ ] **4.5** Build GenerationAgent bullet writer — **consumes `page_preference`**:
  - **1 page mode**: Max 2 bullets per role; 1–2 lines per bullet; no role intro sentences
  - **Up to 2 pages mode**: Up to 4 bullets per role; target ≤180 chars per bullet (hard cap: 3 lines); role intro sentences allowed; fill naturally
  - **1 page mode**: Max 2 bullets per role; target ≤120 chars per bullet (hard cap: 2 lines)
  - Read `templates/detected_format.json` for bullet text pattern; if pattern is "bold_label_colon_light_body", generate bullets with a short bold label followed by the detail body

- [ ] **4.6** Build summary generator (tailored to specific role; mirrors job description vocabulary)
- [ ] **4.7** Build skills section generator (job-aligned; mirror job posting's tech/tool vocabulary)
- [ ] **4.8** Run quality check pass:
  - Bullet length compliance per page mode
  - Keyword coverage check (≥85% of hard requirements)
  - Uniqueness check (no duplicate action verb + theme)
  - Factual attribution check (every bullet traces to a confirmed story ID)

---

## Phase 5 — Formatting & Output

- [ ] **5.1** Build FormattingAgent docx assembler — **loads `detected_format.json` and `page_preference`**:
  - **Font**: Use exact font family from spec. NEVER substitute. If font unavailable on build machine, emit a warning rather than silently using a fallback.
  - **Sizes, colors, margins**: Apply exact values from spec
  - **Section headers**: Replicate rule placement, all-caps, font weight from spec
  - **Bullets**: Use exact character, marker size, indent measurements, and text pattern from spec
  - **Company structure**: Replicate name/date row, sub-description, role title line exactly
  - **Spacing per page mode**:
    - 1 page: Reduce `spacing.after` values; no padding
    - Up to 2 pages: Use natural spacing matching original; no forced breaks; no padding

- [ ] **5.2** Build page-fit checker — **respects `page_preference`**:
  - 1 page: If overflow, identify lowest-priority bullets and surface to user for removal confirmation — NEVER silently truncate
  - Up to 2 pages: Accept 1 or 2 pages; flag if content naturally falls under 1 page (may indicate missing sections)

- [ ] **5.3** Build FileOutputAgent:
  - Path: `/resumes/{Company}/{Target Job Title}/{Role} — {YYYY-MM-DD}.docx`
  - Confirm path with user before writing
  - Never overwrite without permission
  - Append to `/resumes/index.md`

- [ ] **5.4** Present output to user with keyword coverage score, page count, and any flagged items

### 5E — Expert Review Pass ← Issue #3 fix

- [ ] **5.5** Build ExpertReviewAgent — four-lens structured review:
  - **Lens 1 — Formatting Auditor**: visual consistency check (rule placement, spacing, indent alignment, weight consistency across like elements)
  - **Lens 2 — Recruiter**: first-impression clarity, section flow, headline/summary fit signal for the target role
  - **Lens 3 — Hiring Manager (role-specific)**: bullet relevance ordering, JD keyword alignment, metric credibility and specificity
  - **Lens 4 — Resume Coach**: weak verb check, filler language, buried leads, cross-role narrative coherence

- [ ] **5.6** Compile suggestions into structured list `[area | finding | proposed change | rationale]`

- [ ] **5.7** Filter suggestions — automatically discard any that would:
  - Alter font, colors, margins, or layout from `detected_format.json`
  - Violate bullet length constraints
  - Introduce unattributed facts
  - Change user-specified section ordering

- [ ] **5.8** Present filtered suggestions to user, grouped by lens; user approves all / selected / none

- [ ] **5.9** Implement approved changes, rebuild `.docx`, verify page count still within `page_preference`

---

## Phase 6 — Quality & Hardening

- [ ] **6.1** Build end-to-end test harness (sample resume + STAR stories + 3 roles; 5 sample postings)
- [ ] **6.2** Build prompt regression suite for each LLM agent
- [ ] **6.3** Tune expert panel prompts (target ≥90% gap identification recall)
- [ ] **6.4** Build factual attribution audit trail (bullet → source story → employer → confirmed date)
- [ ] **6.5** Add graceful degradation (LLM retry, scrape fallback, missing-requirement warnings)
- [ ] **6.6** Build formatting spec regression test: given a known input resume, verify `detected_format.json` matches expected values to within acceptable tolerances

---

## Phase 7 — Future Enhancements (Backlog)

- [ ] **7.1** LinkedIn profile ingestion as alternative to resume upload
- [ ] **7.2** ATS simulation scoring before output
- [ ] **7.3** Multi-version generation (3 variants per posting: conservative / balanced / aggressive keyword density)
- [ ] **7.4** Cover letter generation stage (separate agent, same corpus)
- [ ] **7.5** Interview prep mode (generate likely questions based on resume + job posting)
- [ ] **7.6** Role fit scoring before generation (0–100% profile match)
- [ ] **7.7** GUI wrapper for non-technical users

---

## Milestones

| Milestone | Phases | Deliverable |
|---|---|---|
| M1 — Working Corpus + Format Spec | 0, 1 | `corpus.json` populated + `detected_format.json` extracted |
| M2 — Expert Gap Report | 0, 1, 2 | Ranked gap report for target role |
| M3 — Complete Initialization | 0–3 | Full Q&A loop; corpus complete signal; all stories stored |
| M4 — First Resume Generated | 0–5 | Job URL → tailored `.docx` in correct format, correct page count |
| M5 — Production Ready | 0–6 | Tested, hardened, attribution trail, format regression tests passing |
