# Job Hunt Skill for Claude Code

A Claude Code job hunt skill that goes beyond search — it ranks JDs by match score, tailors your resume for each position, benchmarks your LinkedIn against top candidates, and runs 4-round mock interviews (3 tech + 1 HR) with personalized study plans generated from your real performance. Covers HK & CN markets: Web3 / AI / Fintech / Bank / Securities.

## Features

- **Phase 1** — User profiling: years of experience, target role, skills, location preference
- **Phase 2** — JD discovery: WebSearch across platforms, ranked by match score (high / medium / low), exported as a local Markdown table you can track
- **Phase 3** — Resume & LinkedIn optimization: per-JD resume tailoring with keyword alignment + gap analysis; LinkedIn profile benchmarked against top candidates in your field
- **Phase 4** — Mock interview: 3 tech rounds (fundamentals · system design · open-ended) + 1 HR round, industry-aware question depth
- **Phase 5** — Study plan: generated from your actual interview weak points, forming a mock → review → mock feedback loop

## Supported Markets & Industries

| Market | Industries |
|--------|-----------|
| Hong Kong | Web3, Fintech, Banking, Securities, AI |
| Mainland China | Web3, Fintech, Banking (State-owned), Securities, AI |

## Installation

```
/plugin marketplace add Cindylily/job-hunt-skill
/plugin install job-hunt@job-hunt-skill
```

## Usage

Just say anything like:

- 我想找工作
- Help me find a job in Hong Kong Web3
- 帮我优化简历
- I want to do a mock interview for a fintech role

The skill auto-detects your language and jumps to the relevant phase.

## Languages

Fully supports Chinese and English. Auto-detects input language.
