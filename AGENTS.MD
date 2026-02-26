# AGENTS.MD — Resume Tailoring Tool

## Changelog
- **Issue #1 (Format fidelity)**: IngestionAgent now extracts a precise formatting spec from the submitted resume into `templates/detected_format.json`. FormattingAgent must apply this spec exactly — font family, sizes, colors, margins, bullet pattern, section header style — with no default substitutions.
- **Issue #2 (Page count selection)**: OrchestratorAgent prompts the user for page count preference at generation time. "1 page" = strictly one page. "Up to 2 pages" = content-determined, capped at 2 (not padded to fill 2). Preference is stored in `CLAUDE.md` and passed to both GenerationAgent and FormattingAgent.
- **Issue #3 (Expert review step)**: ExpertReviewAgent added as a mandatory final stage before FileOutputAgent. Reviews the generated resume through four lenses (formatting auditor, recruiter, hiring manager, resume coach), presents filtered suggestions to the user, and implements approved changes before final save.
- **Content rules**: Professional summary must be 300–350 characters. Experience bullets target ≤180 chars (hard cap: 3 lines) for up-to-2-pages mode; ≤120 chars (hard cap: 2 lines) for 1-page mode.

---

## Agent Architecture Overview

```
                        ┌─────────────────────┐
                        │  OrchestratorAgent  │
                        └────────┬────────────┘
              ┌──────────────────┼──────────────────────┐
              │                  │                       │
   ┌──────────▼──────┐  ┌───────▼──────────┐  ┌────────▼──────────┐
   │  IngestionAgent │  │  GapAnalysisAgent │  │  GenerationAgent  │
   └──────────┬──────┘  └───────┬──────────┘  └────────┬──────────┘
              │                  │                       │
   ┌──────────▼──────┐  ┌───────▼──────────┐  ┌────────▼──────────┐
   │   CorpusAgent   │  │MixtureOfExperts   │  │  FormattingAgent  │
   └─────────────────┘  │     Agent         │  └────────┬──────────┘
                        └───────┬──────────┘           │
                                │               ┌───────▼──────────┐
                        ┌───────▼──────────┐    │ ExpertReviewAgent│
                        │  ElicitationAgent│    └────────┬─────────┘
                        └──────────────────┘            │
                                               ┌────────▼──────────┐
                                               │  FileOutputAgent  │
                                               └───────────────────┘
```

---

## Agent Definitions

---

### 1. OrchestratorAgent

**Role**: Central coordinator. Manages stage transitions, routes tasks, maintains session state.

**Responsibilities**:
- Determine current stage (Initialization vs. Resume Generation)
- Sequence agent calls based on workflow state
- Detect when corpus is sufficiently complete for generation
- **At the start of every resume generation request, prompt the user for page count preference before delegating to GenerationAgent:**
  - "1 page" — strictly one page; generation and formatting must fit
  - "Up to 2 pages" — content determines length, capped at 2 pages; do NOT pad to fill 2 pages
- Store `page_preference` in `CLAUDE.md` and pass it as an explicit parameter to GenerationAgent and FormattingAgent

**Constraints**:
- Must always confirm stage transitions with the user
- Must never skip the page count prompt
- Never triggers generation with an incomplete corpus without explicit user override

---

### 2. IngestionAgent

**Role**: Parses and structures all user-submitted initialization materials.

**Responsibilities**:
- Parse submitted resume (`.docx` or `.pdf`) to extract: work history, dates, titles, companies, education, skills, certifications
- Extract and categorize target roles from user input
- Parse STAR stories document, map each story to a role/timeframe
- **Extract a precise formatting specification** from the original resume and save to `templates/detected_format.json`. Must capture:
  - Font family name(s) and weights used per element (e.g., "Open Sans SemiBold" for name/company, "Open Sans Light" for body)
  - Font sizes (in pt) per element: name, contact, summary title, section header, company name, role title, body text, bullet marker
  - Color hex values for all text and rule/divider elements
  - Page dimensions and exact margin measurements (in pts and DXA)
  - Section header style: all-caps? rule above? rule below? which font weight and size?
  - Bullet character, marker font size, left and hanging indent values in DXA
  - Bullet text pattern: e.g., "**bold label:** light body text" vs. plain body — document the exact pattern
  - Summary/tagline section structure if present: role title line + paragraph?
  - Company entry structure: name/date tab row, sub-description line, role title line, employment type line?

**Constraints**:
- **Must never assume a default font, color, or layout** — all formatting decisions must derive from the extracted spec
- If a formatting element cannot be reliably determined, flag it explicitly rather than substituting a default

---

### 3. CorpusAgent

**Role**: Manages the persistent professional knowledge base.

Stores and retrieves structured professional history entries indexed by employer, date range, role, skill tags, and theme tags. Accepts new STAR story entries from ElicitationAgent. Provides ranked context retrieval for GenerationAgent. Tracks corpus completeness per target role.

**Story schema**:
```json
{
  "story_id": "uuid",
  "employer": "Company Name",
  "role_title": "Your Title",
  "date_range": "YYYY-MM — YYYY-MM",
  "situation": "...",
  "task": "...",
  "action": "...",
  "result": "...",
  "quantified_impact": "...",
  "skill_tags": [],
  "theme_tags": [],
  "source": "submitted | elicited",
  "confidence": "high | medium | low"
}
```

**Constraints**: Never modifies a story without user confirmation. Low-confidence entries are flagged and withheld from generation until confirmed.

---

### 4. MixtureOfExpertsAgent

**Role**: Multi-perspective analysis of the ideal candidate profile for each target role.

**Expert Panels**:

| Expert Persona | Perspective Focus |
|---|---|
| FAANG Senior Recruiter | ATS compatibility, keyword density, title progression, scope signals |
| Tech Hiring Manager (IC track) | Technical depth, measurable outcomes, system ownership |
| Tech Hiring Manager (Mgmt track) | Team scope, org influence, strategic framing |
| Executive Search Consultant | Career narrative arc, title-to-scope alignment, brand differentiation |
| Elite Resume Coach | Bullet structure, action verb quality, concision, readability |
| DEI & Inclusive Hiring | Growth mindset signals, potential, transferable skills framing |

Produces a "role ideal" spec and prioritized gap list for each target role. Outputs saved to `memory/role_ideals/{role}.json`.

---

### 5. GapAnalysisAgent

**Role**: Synthesizes MixtureOfExperts output with corpus state to produce actionable gap reports.

Classifies gaps as: (a) expressible from existing stories, (b) potentially present but uncaptured, (c) genuinely absent. Generates sequenced elicitation plans for type-b gaps. Type-c gaps are reported honestly to the user — never papered over in generation.

---

### 6. ElicitationAgent

**Role**: Conversational interview agent to surface missing STAR stories.

Executes the elicitation plan with natural language questions. Probes for quantified impact, scope context, cross-functional elements, and decision-making rationale. Validates all four STAR components before accepting a story. Adapts dynamically if a user's answer reveals an unexpected additional story.

**Constraints**: Cannot accept a story without a quantified/qualifiable result. Cannot advance past a gap without resolution or explicit user skip.

---

### 7. GenerationAgent

**Role**: Creates tailored, keyword-optimized, factually accurate resume content for a specific job posting.

**Responsibilities**:
- Parse job posting (URL or pasted text) for required skills, preferred skills, responsibilities, seniority signals, vocabulary
- Score corpus stories against job requirements; select highest-signal subset
- **Receive `page_preference` from OrchestratorAgent** and adjust content density:
  - **1 page**: Max 2 bullets per role, tight language (1–2 lines per bullet, target ≤120 chars), no role intro sentences, abbreviated skills section
  - **Up to 2 pages**: Up to 4 bullets per role, fuller language (target ≤180 chars, hard cap 3 lines), role intro sentences allowed, full skills section — content fills naturally, do NOT pad to reach 2 pages
- **Read `templates/detected_format.json`** to match the bullet text pattern (e.g., if original uses "**Bold Label:** light body", generate bullets in that structure)
- Generate tailored summary if the original has one; mirror job-specific vocabulary
- Generate skills section aligned to job requirements

**Constraints**:
- Absolute prohibition on invented facts — every bullet traces to a confirmed corpus story
- May only combine story elements from the same employer
- Must flag critical job requirements with zero corpus coverage before generating

---

### 8. FormattingAgent

**Role**: Applies the user's exact original formatting to produce a visually faithful `.docx`.

**Responsibilities**:
- Load `templates/detected_format.json` and apply every specified property:
  - **Font family**: Use the exact font name from the spec. If original uses "Open Sans", use "Open Sans" — NEVER substitute Calibri, Arial, or any system default. If the font is unavailable, warn the user.
  - **Font sizes**: Apply per-element sizes exactly as specified
  - **Colors**: Use exact hex values. Use pure black if no accent colors were present.
  - **Margins**: Apply exact DXA measurements from spec
  - **Section headers**: Replicate all-caps, rule position (above/below), font weight exactly
  - **Bullets**: Use exact character, marker size, indent measurements, and bold-label pattern from spec
  - **Company structure**: Replicate name/date row, sub-description line, role title line exactly
- **Receive `page_preference`** and adjust spacing:
  - **1 page**: Tighter `spacing.after` values; if overflow occurs, flag lowest-priority bullets to user
  - **Up to 2 pages**: Natural spacing matching original; no forced page breaks or padding

**Constraints**:
- **Never substitutes formatting defaults** — spec compliance is mandatory
- Never alters content — only applies style
- If content exceeds page limit, flags to OrchestratorAgent rather than silently truncating

---

### 9. FileOutputAgent

**Role**: Saves the finished resume to the structured file system.

Creates path `/resumes/{Company}/{Target Job Title}/{Role} — {Date}.docx`, writes `.docx`, presents download link to user, updates `/resumes/index.md`.

**Constraints**: Never overwrites an existing file without user confirmation.

---

### 10. ExpertReviewAgent

**Role**: Performs a structured expert critique of the generated resume before final delivery, then implements approved improvements while preserving the user's original format and all other generation rules.

**Responsibilities**:
- Review the generated resume through four expert lenses:
  1. **Formatting auditor** — checks visual consistency (rule placement, spacing, indent alignment, font weight consistency across like elements)
  2. **Recruiter** — checks first-impression clarity, section flow, and whether the headline/summary immediately signals fit for the target role
  3. **Hiring manager for the specific role** — checks whether the most relevant bullets surface first, whether technical keywords match JD vocabulary, whether impact metrics are credible and specific
  4. **Resume coach** — checks for weak verbs, filler language, buried leads, and whether the narrative arc across roles tells a coherent career story
- Compile findings into a structured suggestion list with: `[area]`, `[finding]`, `[proposed change]`, `[rationale]`
- **Filter suggestions** — discard any suggestion that would:
  - Change the font, colors, margins, or structural layout established by `detected_format.json`
  - Violate the bullet length constraints (≤180 chars / 3-line hard cap for up-to-2-pages mode)
  - Introduce facts not traceable to confirmed corpus stories
  - Alter the user's section ordering preference
- Present filtered suggestions to user grouped by area
- Upon user approval (all / selected / none), implement changes and rebuild

**Constraints**:
- May only modify content, keyword choices, bullet ordering, and skills/summary wording
- May never alter structural formatting — font, colors, margins, rules, indent values are read-only
- Each implemented change must preserve the original bullet's corpus attribution
- After implementing, rebuild and confirm final page count has not exceeded `page_preference`

---

## Memory Architecture

| Layer | Contents | Persistence |
|---|---|---|
| `CLAUDE.md` | Stage, target roles, **`page_preference`** | Session working memory |
| `corpus.json` | Full structured professional history | Persistent |
| `templates/detected_format.json` | **Complete formatting spec from original resume** | Persistent; re-extracted if resume is replaced |
| `role_ideals/{role}.json` | MixtureOfExperts output per role | Persistent; refreshed on request |
| `gap_reports/{role}.json` | Gap status per target role | Updated after each elicitation session |
| `resumes/index.md` | Log of all generated resumes | Persistent |
