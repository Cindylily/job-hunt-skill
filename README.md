# Job Hunt Skill

A job hunting skill that goes beyond search — it ranks JDs by match score, tailors your resume for each position, benchmarks your LinkedIn against top candidates, and runs 4-round mock interviews (3 tech + 1 HR) with personalized study plans generated from your real performance. Covers HK & CN markets: Web3 / AI / Fintech / Bank / Securities.

Built on the [Agent Skills open standard](https://agentskills.io) — works across Claude Code, Cursor, GitHub Copilot, Gemini CLI, and any other Agent Skills-compatible assistant.

---

## Features

- **Phase 1** — User profiling: years of experience, target role, skills, location preference
- **Phase 2** — JD discovery: searches across platforms, ranked by match score (high / medium / low), exported as a local Markdown table you can track and update
- **Phase 3** — Resume & LinkedIn optimization: per-JD resume tailoring with keyword alignment + gap analysis; LinkedIn profile benchmarked against top candidates in your field
- **Phase 4** — Mock interview: 3 tech rounds (fundamentals · system design · open-ended) + 1 HR round, industry-aware question depth
- **Phase 5** — Study plan: generated from your actual interview weak points, forming a mock → review → mock feedback loop

## Supported Markets & Industries

| Market | Industries |
|--------|-----------|
| Hong Kong | Web3, Fintech, Banking, Securities, AI |
| Mainland China | Web3, Fintech, State-owned Enterprise, Securities, AI |

---

## Installation

### Claude Code

```
/plugin marketplace add Cindylily/job-hunt-skill
/plugin install job-hunt@job-hunt-skill
```

### Cursor

Place the skill in your project or global config:

```bash
# Project-level
cp -r skills/job-hunt .cursor/skills/

# Global (applies to all projects)
cp -r skills/job-hunt ~/.cursor/skills/
```

### Gemini CLI

```bash
# Global
cp -r skills/job-hunt ~/.gemini/skills/

# Project-level
cp -r skills/job-hunt .gemini/skills/
```

### GitHub Copilot

```bash
cp -r skills/job-hunt .copilot/skills/
```

### Manual (any Agent Skills-compatible assistant)

Copy the `skills/job-hunt/` directory to your assistant's skills folder. Refer to your assistant's documentation for the exact path.

---

## Usage

Just say anything like:

**中文**
- 我想找工作
- 帮我优化简历
- 我要准备 Web3 面试
- 帮我做模拟面试

**English**
- Help me find a job in Hong Kong Web3
- Optimize my resume for this JD
- I want to do a mock interview for a fintech role
- Prepare me for a banking interview

The skill auto-detects your language and jumps directly to the relevant phase. All 5 phases can be entered independently.

---

## Platform Compatibility

| Capability | With web search | Without web search |
|------------|----------------|-------------------|
| JD discovery | Auto-searches & ranks results | Prompts user to paste JD content |
| LinkedIn research | Searches comparable profiles | Prompts user to provide reference profiles |

| Capability | With file write access | Without file write access |
|------------|----------------------|--------------------------|
| Output files | Saves `.md` files locally | Outputs full content in chat for manual save |

The skill degrades gracefully — no configuration needed.

---

## Languages

Fully supports Chinese and English. Auto-detects input language and responds consistently throughout the session.
