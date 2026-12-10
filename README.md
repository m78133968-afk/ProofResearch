# ProofResearch

**Compact, evidence-first research skill for AI assistants.** Routes each task to the smallest useful workflow, verifies important claims, exposes uncertainty, and produces decision-ready answers without wasting context.

## Capabilities
- Fast fact checks and source verification
- Startup, niche, and market discovery
- Competitor, product, pricing, and growth analysis
- Local opportunity research
- YouTube video, channel, transcript, and trend research (when a connector/API is configured)
- Technical feasibility and due diligence
- Evidence grading, contradiction handling, and decision briefs
- Token-aware search and progressive loading of specialist modules

## Design
The root `SKILL.md` is a compact router. Detailed playbooks live in `references/` and should be loaded only when relevant. This keeps routine tasks light while preserving depth for difficult research.

## Install and compatibility
This follows the open Agent Skills folder convention. Keep the folder and `SKILL.md` at the skill root. Install using the skill import mechanism supported by the target assistant.

- **Claude**: use the supported Skills upload/install flow or the relevant Claude Code skills directory.
- **ChatGPT / other assistants**: use the platform's supported skill or instruction import mechanism.
- Tool access is host-dependent. This skill does not itself connect accounts, enable web search, or grant access to Claude/ChatGPT APIs.

Exact steps vary by product and version; consult current platform documentation.

## Structure
```text
ProofResearch/
├── SKILL.md
├── README.md
├── references/
│   ├── advanced-methods.md
│   ├── domains.md
│   ├── evidence-quality.md
│   ├── market-research.md
│   ├── source-checklist.md
│   └── token-efficiency.md
├── templates/
│   └── research-brief.md
├── examples/
│   └── sample-output.md
└── tests/
    └── evaluation-cases.md
```

## Limitations
A workflow improves rigor; it cannot guarantee truth. Results depend on available tools, source access, and evidence quality. High-stakes legal, medical, financial, and safety decisions may require qualified review.

## License
MIT. See [LICENSE](LICENSE).
