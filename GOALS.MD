# GOALS.MD — Resume Tailoring Tool

## Vision

Build an AI-powered resume tailoring system that transforms a candidate's raw professional history into perfectly crafted, keyword-optimized resumes — unique for every role they apply to. The tool is designed specifically to survive the screening gauntlet at elite tech firms, where ATS filters, recruiting coordinators, and senior hiring managers each impose their own bar before a candidate ever reaches a hiring committee.

---

## Core Problem

Generic resumes fail for two compounding reasons:

1. **Keyword mismatch**: ATS systems score resumes against job descriptions. A resume that doesn't mirror the language of the posting is filtered out before a human sees it.
2. **Narrative mismatch**: Even resumes that pass ATS fail with recruiters because bullets don't speak to the specific impact, scope, or seniority signals expected for the target role.

Most candidates don't know what they're missing — and even those who do often lack the language to express their experience in the format elite recruiters respond to.

---

## Goals

### G1 — Build a Complete Professional Corpus
Develop a persistent, structured knowledge base representing the user's full professional and educational history, captured at the story level (STAR format). The corpus must be rich enough to support unlimited future resume generation across multiple roles and companies.

### G2 — Surface Hidden Experience Through Guided Elicitation
Using an expert-informed gap analysis, identify work history required for the target role but not yet captured. Prompt the user through a conversational interview to surface those stories, capturing enough detail to generate strong, specific resume bullets.

### G3 — Generate Role-Specific, Keyword-Optimized Resumes
Given any job posting URL or pasted text, generate a complete, tailored resume that:
- Mirrors the language of the job description to maximize ATS compatibility
- Highlights the most relevant stories from the user's corpus in priority order
- **Matches the visual formatting of the user's original submitted resume exactly** (font family, sizes, colors, margins, bullet style, section header style)
- Meets elite-tier resume best practices for the target role's domain

### G4 — Never Invent, Always Optimize
The tool must never fabricate experience, misattribute stories to incorrect roles, or overstate scope. All output must be grounded in context the user has explicitly provided. The tool may rephrase, reframe, combine analogous stories, and substitute terminology — but only within the bounds of what the user has confirmed as true.

### G5 — Respect User-Specified Page Constraints
At generation time, the user selects their page count preference:
- **1 page**: Resume is strictly one page. Content density is adjusted (shorter bullets, max 2 per role) to fit.
- **Up to 2 pages**: Content determines length, capped at 2 pages. The resume is not padded or artificially extended to fill 2 pages — it ends where the content ends.

The tool must enforce these constraints without silently truncating content. If a page limit cannot be met without dropping content, the user is consulted before any story is removed.

### G6 — Persistent File System Output
Save every generated resume as a `.docx` file in a structured output hierarchy:

```
/resumes/
  └── {Company Name}/
        └── {Target Job Title}/
              └── {Role or Req ID} — {Date}.docx
```

### G7 — Scalable Across Multiple Target Roles
The system must support simultaneous preparation for multiple target roles with role-specific gap analyses and resume generation logic for each.

---

## Success Criteria

| Metric | Target |
|--------|--------|
| ATS keyword match score (vs. job description) | ≥ 85% keyword coverage |
| Format fidelity vs. original resume | Exact match on font, color, margin, bullet style |
| Factual accuracy | 100% grounded in user-confirmed history |
| Corpus completeness | All blocking gaps resolved before generation |
| User time to generate tailored resume (post-init) | < 5 minutes |
| Resume uniqueness per posting | Substantively differentiated per job description |
| Page count compliance | 100% — 1-page resumes never exceed 1 page; up-to-2 never exceed 2 |

---

## Non-Goals

- The tool does **not** write cover letters (separate scope)
- The tool does **not** apply to jobs on the user's behalf
- The tool does **not** fabricate experience, credentials, or metrics under any circumstances

---

## Target Users

Professionals preparing to apply for competitive roles at elite tech companies who have real, strong work history but need help surfacing, structuring, and expressing it in the exact format and language that elite hiring pipelines reward.

---

## Stage Overview

```
STAGE 1: INITIALIZATION
  ├── Ingest: Resume + Target Roles + STAR Stories Doc
  ├── Extract: Precise formatting spec → templates/detected_format.json
  ├── Analyze: Gap analysis using Mixture of Experts
  ├── Elicit: Conversational Q&A to fill corpus gaps
  └── Store: Persist full professional corpus to memory

STAGE 2: RESUME GENERATION
  ├── Input: Job posting (URL or text)
  ├── Prompt: Page count preference (1 page | up to 2 pages)
  ├── Match: Keyword extraction + corpus alignment
  ├── Draft: Role-tailored, ATS-optimized resume bullets (density per page mode)
  ├── Format: Apply detected_format.json exactly (font, color, margins, bullet style)
  └── Save: Output .docx to structured file system
```
