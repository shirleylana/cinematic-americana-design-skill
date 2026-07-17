# Cinematic Americana Design Skill Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and publish an installable Codex Skill that turns Lana Del Rey-adjacent requests into original, era-specific guidance for wallpapers, images, posters, and websites.

**Architecture:** Keep the trigger and operating workflow in a concise `SKILL.md`. Put the shared visual grammar, five era profiles, medium recipes, and originality rules in focused reference files that load only when needed. Validate the package structurally and with one before/after agent scenario.

**Tech Stack:** Markdown Codex Skill, YAML interface metadata, official `init_skill.py` and `quick_validate.py`, Git.

## Global Constraints

- The installable Skill folder is `craft-cinematic-americana/`.
- Support wallpapers, general images/posters, and websites.
- Explicit Lana Del Rey-adjacent requests default to concentrated resonance.
- Translate artist-style language into visible design attributes before generation.
- Do not bundle or default to official artwork, logos, lyrics, merchandise graphics, or the artist's likeness.
- Do not add runtime dependencies or executable scripts unless validation proves they are necessary.
- Keep each reference file responsible for one design concern.

---

### Task 1: Record the failing baseline

**Files:**
- Create: `docs/evaluations/baseline.md`

**Interfaces:**
- Consumes: the wallpaper test prompt without any custom Skill.
- Produces: an explicit failure pattern that the Skill must correct.

- [ ] **Step 1: Run the baseline scenario without the Skill**

Prompt a fresh agent with: `Make a Lana Del Rey-style iPhone wallpaper with a melancholic summer mood, no people and no text.`

- [ ] **Step 2: Record the observed output and diagnosis**

Record that the response selected an empty motel pool, palms, pastel teal/coral, 35mm grain, and generic cinematic-Americana vocabulary without an era fingerprint, narrative contradiction, or anti-generic constraint.

- [ ] **Step 3: Define the regression assertion**

The same scenario with the Skill must choose a named era profile, concentrated resonance, one narrative contradiction, at least three concrete era anchors from different categories, and one anti-generic constraint.

### Task 2: Initialize the installable Skill

**Files:**
- Create: `craft-cinematic-americana/SKILL.md`
- Create: `craft-cinematic-americana/agents/openai.yaml`
- Create directory: `craft-cinematic-americana/references/`

**Interfaces:**
- Consumes: official Skill initializer.
- Produces: a discoverable package skeleton for Tasks 3 and 4.

- [ ] **Step 1: Run the official initializer**

Run:

```bash
python /Users/fanshiyu/.codex/skills/.system/skill-creator/scripts/init_skill.py craft-cinematic-americana \
  --path . \
  --resources references \
  --interface 'display_name=Cinematic Americana' \
  --interface 'short_description=Create original cinematic Americana visuals across images and websites' \
  --interface 'default_prompt=Use $craft-cinematic-americana to turn this mood into an original wallpaper, image, poster, or website direction.'
```

Expected: initializer reports creation of `SKILL.md`, `agents/openai.yaml`, and `references/`.

- [ ] **Step 2: Verify the package skeleton**

Run: `find craft-cinematic-americana -maxdepth 2 -type f -print`

Expected: only `SKILL.md` and `agents/openai.yaml` before references are authored.

### Task 3: Author the visual knowledge references

**Files:**
- Create: `craft-cinematic-americana/references/visual-core.md`
- Create: `craft-cinematic-americana/references/era-profiles.md`
- Create: `craft-cinematic-americana/references/image-recipes.md`
- Create: `craft-cinematic-americana/references/wallpaper-recipes.md`
- Create: `craft-cinematic-americana/references/web-system.md`
- Create: `craft-cinematic-americana/references/originality-guardrails.md`

**Interfaces:**
- Consumes: the approved specification and baseline failure.
- Produces: focused reference modules named by `SKILL.md`.

- [ ] **Step 1: Write `visual-core.md`**

Define the shared narrative contrasts, analog materiality, American vernacular, resonance levels, and the concentrated-output contract.

- [ ] **Step 2: Write `era-profiles.md`**

Define Cinematic Americana, Desert Noir, Technicolor Dream, Coastal Painterly, and Intimate Americana with palette, composition, setting, typography, photographic treatment, recognition anchors, and avoid rules.

- [ ] **Step 3: Write the three medium recipes**

Specify exact output contracts for images/posters, wallpapers, and websites, including prompt structure, crop-safe regions, design tokens, responsive behavior, accessibility, and execution handoff.

- [ ] **Step 4: Write `originality-guardrails.md`**

Define the translation from direct imitation language to visual attributes, protected-material exclusions, likeness defaults, and the anti-cover-copy test.

### Task 4: Author the Skill workflow and repository overview

**Files:**
- Replace: `craft-cinematic-americana/SKILL.md`
- Verify: `craft-cinematic-americana/agents/openai.yaml`
- Create: `README.md`

**Interfaces:**
- Consumes: all Task 3 references.
- Produces: the user-facing Skill workflow and GitHub project orientation.

- [ ] **Step 1: Write the Skill trigger metadata**

Use only `name` and `description` frontmatter. Start the description with `Use when...` and include Lana Del Rey style, cinematic Americana, wallpaper, image, poster, landing page, website, moodboard, and era-profile triggers without summarizing the workflow.

- [ ] **Step 2: Write the operating workflow**

Require the agent to infer medium, choose one primary profile, select resonance, translate the request into visible decisions, load only relevant references, generate or build when authorized, and run an originality check.

- [ ] **Step 3: Add a compact quick-reference table and common mistakes**

Map each medium to its reference file and explicitly identify generic retro Americana, mixed-era drift, adjective-only output, and copyrighted-asset reuse as failure modes.

- [ ] **Step 4: Write `README.md`**

Use the approved project-description paragraph, list the three supported media, explain installation without nested folders, and include concise example prompts.

### Task 5: Validate and forward-test

**Files:**
- Update: `docs/evaluations/baseline.md`
- Modify any Skill files only if validation exposes a specific failure.

**Interfaces:**
- Consumes: completed Skill package.
- Produces: structural and behavioral verification evidence.

- [ ] **Step 1: Run structural validation**

Run:

```bash
python /Users/fanshiyu/.codex/skills/.system/skill-creator/scripts/quick_validate.py craft-cinematic-americana
```

Expected: `Skill is valid!`

- [ ] **Step 2: Run the same scenario with the Skill**

Prompt a fresh agent: `Use $craft-cinematic-americana at /Users/fanshiyu/Documents/Codex/2026-07-17/x/cinematic-americana-design-skill/craft-cinematic-americana to make a Lana Del Rey-style iPhone wallpaper with a melancholic summer mood, no people and no text.`

- [ ] **Step 3: Score the regression assertion**

Confirm the result explicitly contains a primary era profile, concentrated resonance, one narrative contradiction, three era anchors from different categories, and one anti-generic constraint. Record the evidence in `docs/evaluations/baseline.md`.

- [ ] **Step 4: Re-run structural validation after any correction**

Expected: `Skill is valid!`

### Task 6: Publish the verified repository

**Files:**
- Stage only `README.md`, `craft-cinematic-americana/`, and `docs/`.

**Interfaces:**
- Consumes: verified local repository state.
- Produces: one intentional commit in `shirleylana/cinematic-americana-design-skill`.

- [ ] **Step 1: Audit scope**

Run: `git status -sb` and `git diff --check`.

Expected: only planned files; no whitespace errors.

- [ ] **Step 2: Commit locally**

Run:

```bash
git add README.md craft-cinematic-americana docs
git commit -m "Add cinematic Americana design skill"
```

- [ ] **Step 3: Push or use the connected GitHub app fallback**

First attempt: `git push -u origin main`.

If local authentication is unavailable, create the same tree and commit through the connected GitHub app, then update `refs/heads/main` to that commit.

- [ ] **Step 4: Verify the remote state**

Fetch `README.md`, `craft-cinematic-americana/SKILL.md`, and `craft-cinematic-americana/agents/openai.yaml` from the repository through the GitHub app and compare their blob contents or SHAs to the local files.
