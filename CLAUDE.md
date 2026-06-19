# CLAUDE.md

## Project Overview

A curated list of academic papers about **agentic robot learning** — using LLM/VLM agents (coding agents, planners, evaluators) to propose tasks, write code-as-policy, run rollouts, verify outcomes, and self-improve robot behavior. Maintained as a single `README.md`. Papers are categorized by topic and sorted by date (newest first) within each section.

## Sections (in order)

1. Coding Agents and Code-as-Policy
2. Agentic Self-Improvement, Play and Lifelong Learning
3. Agentic Reward and Task / Curriculum Design
4. Agentic Planning and Reasoning
5. Generative Simulation and Environment Synthesis
6. Foundation-Model and VLM Agents for Embodiment
7. Benchmarks and Surveys

## Adding a Paper

Each entry follows this format:

```
- [<venue> <YYYY.MM>](<url>), <Paper Title>
```

Optional suffixes:
- `, [website](<project-page-url>)` — if a project page exists
- `, [code](<repo-url>)` — if code is released
- `🌟` prefix — if code is open-sourced

**Venue prefix examples:** `arXiv 2026.03`, `CoRL 2025`, `ICRA 2025`, `website 2026`

**Ordering:** Within each section, entries are sorted by date descending (newest first), then by arXiv ID descending for the same month.

**Section choice:** Pick the section that best matches the paper's primary contribution. A paper may appear in multiple sections if it spans topics (e.g., a coding agent that also designs rewards).

**Scope note:** This list is agent-centric — the loop of propose / act / verify / refine. End-to-end VLA policies without an agentic loop belong in the sibling robot-learning lists, not here.

## Word Cloud

`scripts/generate_wordcloud.py` regenerates `assets/wordcloud.png` from paper titles in `README.md`.
Run `python3 scripts/generate_wordcloud.py` after adding papers (needs `pip install wordcloud matplotlib`).

## Commit Style

Commit messages are short and descriptive, e.g.:
- `Add <Paper Name> paper`
- `Add <Venue> <Paper Name>`

## Workflow

After adding new papers, regenerate the word cloud, then commit and push to the remote repository.
