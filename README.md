# ProofResearch

**A rigorous research skill for AI assistants.** Turns broad questions into structured investigations with traceable evidence, source verification, uncertainty tracking, and decision-ready reports.

## What it does

- Scopes the user's actual question and decision.
- Breaks complex topics into answerable subquestions.
- Prioritizes primary sources and independent corroboration.
- Checks dates, methodology, incentives, and claim-to-source fit.
- Surfaces contradictions, assumptions, and missing evidence.
- Produces concise conclusions with practical next steps.

## Install

This repository follows the open Agent Skills folder convention.

1. Copy the `ProofResearch/` folder into the skills directory supported by your assistant.
2. Ensure `SKILL.md` remains at the root of the skill folder.
3. Enable or load the skill in your assistant's skill configuration.
4. Ask for a source-backed investigation, comparison, fact check, or market study.

Exact installation steps depend on the assistant and its current Skills support.

## Structure

```text
ProofResearch/
├── SKILL.md
├── README.md
├── references/
│   ├── evidence-quality.md
│   ├── market-research.md
│   └── source-checklist.md
├── templates/
│   └── research-brief.md
├── examples/
│   └── sample-output.md
└── tests/
    └── evaluation-cases.md
```

## Design goals

1. Evidence over confident-sounding prose.
2. Primary sources before commentary.
3. Explicit confidence and uncertainty.
4. No invented citations or statistics.
5. Useful output without unnecessary clarification.

## Limitations

ProofResearch is a workflow skill, not a guarantee of truth. Its quality depends on the assistant's available search tools, source access, and the quality of public evidence. High-stakes legal, medical, financial, or safety decisions require appropriate qualified review.

## License

MIT. See [LICENSE](LICENSE).
