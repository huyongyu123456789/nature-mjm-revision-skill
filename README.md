# nature-mjm-revision-skill

Codex skill for revising, formatting, and preparing manuscripts for the Malaysian Journal of Microbiology (MJM).

## What it does

- Revises MJM research articles, short communications, invited reviews, cover letters, and reviewer responses.
- Checks MJM scope fit for tropical, developing-country, applied, environmental, food, agricultural, industrial, plant-pathology, biotechnology, microbial-genetics, soil, water, and biodeterioration microbiology.
- Enforces MJM-specific structure: structured abstract, main headings, APA-style author-year citations, alphabetical references, tables/figures, SI units, abbreviations, and microorganism nomenclature.
- Uses an official-guideline reference file under `references/mjm-author-guidelines.md`.

## Install for Codex

Copy this whole folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R nature-mjm-revision-skill ~/.codex/skills/nature-mjm-revision
```

Restart Codex, then trigger it with a prompt such as:

```text
Revise this manuscript for Malaysian Journal of Microbiology.
```

## Files

```text
SKILL.md
agents/openai.yaml
references/mjm-author-guidelines.md
LICENSE
```

## Source

The guideline summary was prepared from the official MJM website pages for aims/scope, manuscript preparation, and publication policies, checked on June 6, 2026.
