# SCI Publication Master

An Agent Skill for writing, revising, humanizing, auditing, formatting and releasing evidence-grounded scientific manuscripts, figures, references, supplements and reviewer responses.

It is designed for SCI papers and prioritizes research integrity over persuasive language: claims must be traceable to evidence, statistics and reporting standards must match the study design, and journal-specific rules override internal defaults. It never fabricates results, citations, authorship, experiments or completed checks.

## Contents

- `SKILL.md` — the complete skill: discovery and planning, source research, evidence/novelty ledger, scientific narrative, humanizer, anti-defensive writing, statistics and reproducibility, references, formatting and figures, authorship/submission completeness, quality gates and release.
- `references/FORMATTING.md` — internal formatting profile (defaults, not universal rules), with notes on Nature and PLOS Computational Biology conventions.
- `references/SOURCES.md` — research basis and source registry, including linked prior work and official author guidelines.

## Install

Copy this directory into your agent's skills folder, for example `.workbuddy/skills/sci-publication-master/` or `.claude/skills/sci-publication-master/`. The `name` and `description` fields in `SKILL.md` follow the Agent Skills frontmatter convention.

## Use

Invoke the skill when a task involves scientific manuscript writing or revision, manuscript polishing, citation verification, figure/legend auditing, reviewer responses, journal formatting or publication quality control. Provide the manuscript and source materials when available; the skill will mark missing evidence and journal requirements as unresolved rather than guessing.

## Attribution

This is an original synthesis, not a verbatim redistribution of third-party skills. The ideas, prior skills and official guidelines consulted are listed in `references/SOURCES.md`; reverify current journal requirements at execution time.

## License

MIT. See `LICENSE`.
