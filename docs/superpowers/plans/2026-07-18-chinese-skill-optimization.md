# Chinese Skill Optimization Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Make the Skill Chinese-first, disambiguate Chinese fan shorthand, and add a verified direct-generation quality loop.

**Architecture:** Keep core profile knowledge unchanged. Add one focused Chinese delivery reference, route Chinese and direct-generation requests through it from `SKILL.md`, update UI metadata, then verify the original failing request in a fresh context.

**Tech Stack:** Markdown Codex Skill, YAML interface metadata, image-generation forward test, official Skill validator, Git.

## Global Constraints

- Preserve the five existing profiles and originality guardrails.
- Chinese user-facing guidance; English execution prompts.
- Treat “打雷感” as cultural shorthand in design context, not literal weather without explicit weather evidence.
- Do not add runtime dependencies or bundle test images inside the Skill.

### Task 1: Record baseline

**Files:** Create `docs/evaluations/chinese-skill-optimization.md`.

- [ ] Record the exact Chinese request, literal-lightning output, retained strengths, and regression contract.
- [ ] Commit the baseline evidence.

### Task 2: Add Chinese delivery playbook

**Files:** Create `craft-cinematic-americana/references/chinese-delivery.md`.

- [ ] Define language behavior, slang disambiguation, direct-generation mode, compact delivery templates, proven medium defaults, and post-generation QA.
- [ ] Keep the reference focused and link it directly from `SKILL.md`.

### Task 3: Update Skill routing and interface

**Files:** Modify `craft-cinematic-americana/SKILL.md`; modify `craft-cinematic-americana/agents/openai.yaml`.

- [ ] Add Chinese triggers to frontmatter without summarizing the workflow.
- [ ] Add intent normalization before profile selection and require the new reference for Chinese requests.
- [ ] Separate direct-generation delivery from design-guidance delivery.
- [ ] Add a one-retry quality gate.
- [ ] Change interface title, description, and default prompt to Chinese-first quoted strings.

### Task 4: Update repository documentation

**Files:** Modify `README.md`.

- [ ] Add a Chinese-user optimization section covering fan shorthand, output language, direct execution, and QA.
- [ ] Add one Chinese quick-start example using “打雷感”.

### Task 5: Forward-test and validate

**Files:** Update `docs/evaluations/chinese-skill-optimization.md`.

- [ ] Run the original failing request in a fresh context with the updated Skill.
- [ ] Confirm no literal lightning, one profile, concentrated resonance, three anchor categories, anti-generic constraint, Chinese explanation, English prompt, and actual generated asset.
- [ ] Run `quick_validate.py`, README asset checks, `git diff --check`, and a placeholder scan.
- [ ] Commit and publish all verified changes to `main`, then fetch remote `SKILL.md`, `openai.yaml`, and `README.md`.
