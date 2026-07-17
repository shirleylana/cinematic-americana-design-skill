# Bilingual Visual README Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Turn the repository README into a Chinese-first bilingual product page backed by six original Skill-generated visual examples.

**Architecture:** Keep the installable Skill unchanged. Store optimized showcase images in `assets/examples/`, make `README.md` the bilingual presentation layer, and record visual/structural verification in `docs/evaluations/readme-gallery.md`. Generate each image from the existing Skill’s profile and medium contracts, then validate both the individual assets and the rendered GitHub Markdown.

**Tech Stack:** Markdown, GitHub-compatible HTML, WebP image assets, image generation, existing Codex Skill validator, Git.

## Global Constraints

- Chinese is the primary reading language; natural English follows every core section.
- Create exactly six original examples: two wallpapers, two posters/images, and two website-direction mockups.
- Cover at least four profiles: Desert Noir, Cinematic Americana, Technicolor Dream, Intimate Americana, and Coastal Painterly.
- Do not use celebrity likeness, official artwork, logos, lyrics, official merchandise, or copied cover compositions.
- Store final showcase files under `assets/examples/` using lowercase kebab-case names.
- Prefer WebP and keep each final file at or below 1.5 MB when quality permits.
- Keep full generation prompts inside GitHub `<details>` blocks so the README remains scannable.
- Do not modify `craft-cinematic-americana/SKILL.md` or its reference files.

---

### Task 1: Record the README baseline and asset contract

**Files:**
- Create: `docs/evaluations/readme-gallery.md`

**Interfaces:**
- Consumes: approved design spec at `docs/superpowers/specs/2026-07-18-bilingual-visual-readme-design.md`.
- Produces: a fixed acceptance checklist used by Tasks 2–6.

- [ ] **Step 1: Record the failing baseline**

Document that the current README is English-only, contains no rendered examples, has no per-example briefs or capability proof, and therefore cannot visually demonstrate the Skill.

- [ ] **Step 2: Add the asset manifest**

List these exact required paths:

```text
assets/examples/desert-noir-phone-wallpaper.webp
assets/examples/cinematic-americana-desktop-wallpaper.webp
assets/examples/technicolor-dream-film-poster.webp
assets/examples/intimate-americana-music-poster.webp
assets/examples/coastal-painterly-portfolio-web.webp
assets/examples/technicolor-dream-shop-web.webp
```

- [ ] **Step 3: Add the pass criteria**

Require six decodable images, three media categories with two examples each, five represented profiles, bilingual captions, six expandable prompts, valid relative links, no protected source material, and a passing Skill validator.

- [ ] **Step 4: Commit the baseline contract**

```bash
git add docs/evaluations/readme-gallery.md
git commit -m "Document visual README acceptance criteria"
```

### Task 2: Generate and verify the wallpaper pair

**Files:**
- Create: `assets/examples/desert-noir-phone-wallpaper.webp`
- Create: `assets/examples/cinematic-americana-desktop-wallpaper.webp`
- Update: `docs/evaluations/readme-gallery.md`

**Interfaces:**
- Consumes: `craft-cinematic-americana/references/visual-core.md`, `era-profiles.md`, `wallpaper-recipes.md`, and `originality-guardrails.md`.
- Produces: the two wallpaper assets used by the README gallery and case studies.

- [ ] **Step 1: Generate the Desert Noir phone wallpaper**

Use the existing Skill to shape and execute this brief:

```text
Vertical 9:19.5 iPhone wallpaper, person-free and text-free. A sun-blown black-and-white roadside motel at hard noon, weathered black car material entering only the lower edge, bleached concrete, dry hills, an irregular documentary crop, and a large silent sky kept calm for the clock. Fragile beauty exposed to roadside menace and emotional distance. Deep outdoor shadows, dirty ivory highlights, tobacco-warm chemical cast, visible but controlled 35mm grain. Keep the bottom dock area quiet. Avoid generic rock-band grunge, horror styling, celebrity likeness, signage, logos, lyrics, watermark, and copied album composition.
```

Save the selected result as `assets/examples/desert-noir-phone-wallpaper.webp`.

- [ ] **Step 2: Generate the Cinematic Americana desktop wallpaper**

Use this brief:

```text
Wide 16:10 desktop wallpaper, person-free and text-free. A deserted formal suburban swimming pool in late summer, photographed straight-on with monumental ceremonial symmetry and a low horizon. White balustrades and pale stone frame the pool; one isolated chrome lounge chair and one muted lipstick-red scarf suggest that everyone has just left. Clear sky blue, crisp white, deep navy shadows, restrained red accent, polished afternoon cinema light, subtle grain, gentle halation, faded print response. Preserve calm edge zones for desktop icons. Avoid cheerful resort advertising, decorative palm-tree shorthand, celebrity likeness, logos, lyrics, watermark, and copied cover composition.
```

Save the selected result as `assets/examples/cinematic-americana-desktop-wallpaper.webp`.

- [ ] **Step 3: Inspect both images visually**

Open each file at original detail. Confirm focal composition, safe zones, profile recognition, absence of text/people/protected material, and no obvious warped architecture or duplicated objects. Regenerate only the failing asset.

- [ ] **Step 4: Record dimensions and visual verdicts**

Add each filename, pixel dimensions, file size, and `Pass`/`Regenerated` verdict to `docs/evaluations/readme-gallery.md`.

- [ ] **Step 5: Commit the wallpaper pair**

```bash
git add assets/examples/desert-noir-phone-wallpaper.webp assets/examples/cinematic-americana-desktop-wallpaper.webp docs/evaluations/readme-gallery.md
git commit -m "Add cinematic Americana wallpaper examples"
```

### Task 3: Generate and verify the poster pair

**Files:**
- Create: `assets/examples/technicolor-dream-film-poster.webp`
- Create: `assets/examples/intimate-americana-music-poster.webp`
- Update: `docs/evaluations/readme-gallery.md`

**Interfaces:**
- Consumes: `craft-cinematic-americana/references/visual-core.md`, `era-profiles.md`, `image-recipes.md`, and `originality-guardrails.md`.
- Produces: two original poster examples with fictional copy.

- [ ] **Step 1: Generate the Technicolor Dream film poster**

Use this brief and exact fictional title:

```text
Vertical original film poster for the fictional title “AFTER THE LAST SWIM”. Cream canvas, faded coral and pool-turquoise relationship, a still roadside travel stop at twilight, vintage bus-window geometry, one cluster of pale flowers, and a small moon suspended above the scene. Old-Hollywood poise inside mundane travel space; controlled optical bloom and postcard color with one faint futuristic gloss. Reserve a clear title zone and use elegant high-contrast serif typography with disciplined tracking. No person or celebrity likeness. Avoid pastel resort advertising, pin-up nostalgia, kitsch collage, official logos, lyrics, watermark, and copied album composition.
```

Save the selected result as `assets/examples/technicolor-dream-film-poster.webp`.

- [ ] **Step 2: Generate the Intimate Americana music poster**

Use this brief and exact fictional title:

```text
Vertical original music-night poster for the fictional title “PORCHLIGHT ARCHIVE”. A weathered porch and old wooden table photographed from family-snapshot distance; a candle, faded denim ribbon, empty chair, and one small stack of anonymous photographs act as evidence of memory and absence. Sepia, porch white, wood brown, pale green, candle cream, and bruised burgundy. Quiet literary serif title, modest utility text, generous whitespace, restrained flash, faded-paper response. Avoid cottagecore, rustic-wedding styling, sentimental scrapbook decoration, copied handwriting, celebrity likeness, lyrics, official logos, watermark, and copied cover composition.
```

Save the selected result as `assets/examples/intimate-americana-music-poster.webp`.

- [ ] **Step 3: Inspect text and originality**

Open both files at original detail. Confirm exact title spelling, clean hierarchy, legible type, original composition, profile-specific anchors, and no protected material. If title rendering fails, regenerate once; if it still fails, select a text-free art result and add the exact title with a deterministic image-layout workflow.

- [ ] **Step 4: Record dimensions and verdicts**

Update `docs/evaluations/readme-gallery.md` with dimensions, size, spelling check, and final verdict for both posters.

- [ ] **Step 5: Commit the poster pair**

```bash
git add assets/examples/technicolor-dream-film-poster.webp assets/examples/intimate-americana-music-poster.webp docs/evaluations/readme-gallery.md
git commit -m "Add cinematic Americana poster examples"
```

### Task 4: Generate and verify the website-direction pair

**Files:**
- Create: `assets/examples/coastal-painterly-portfolio-web.webp`
- Create: `assets/examples/technicolor-dream-shop-web.webp`
- Update: `docs/evaluations/readme-gallery.md`

**Interfaces:**
- Consumes: `craft-cinematic-americana/references/visual-core.md`, `era-profiles.md`, `web-system.md`, and `originality-guardrails.md`.
- Produces: two landscape website-direction mockups that demonstrate information hierarchy rather than claiming to be deployed sites.

- [ ] **Step 1: Generate the Coastal Painterly portfolio mockup**

Use this brief:

```text
Landscape 16:10 high-fidelity responsive portfolio homepage direction shown in a clean browser viewport, no device frame. Split hero with a large open Pacific horizon and a hand-painted sky-mask intervention, ocean blue, sailcloth cream, weathered teal, smoky gray, and one sun-faded red accent. Expressive editorial serif display type paired with simple sans-serif navigation. Visible hierarchy: quiet navigation, project statement, selected-work section, image-led and text-led editorial rhythm, restrained painted-mask interaction cue. Intimacy at the edge of a beautiful ending. Use only short fictional English interface copy with correct spelling. Avoid generic coastal tourism, nautical décor, cluttered cards, copied artist assets, logos, lyrics, and watermark.
```

Save the selected result as `assets/examples/coastal-painterly-portfolio-web.webp`.

- [ ] **Step 2: Generate the Technicolor Dream shop mockup**

Use this brief:

```text
Landscape 16:10 high-fidelity responsive fictional boutique homepage direction shown in a clean browser viewport, no device frame. Cream canvas with restrained faded coral, pool turquoise, dusty rose, and botanical green. Postcard-like product story panels, elegant high-contrast serif display type, quiet sans-serif utility text, one hero product still life, a travel-note editorial section, and a clear shop action. Refined presentation coexisting with the feeling of a brief stop on a long journey. Use only short fictional English interface copy with correct spelling. Avoid generic mid-century ecommerce templates, pastel resort advertising, official merchandise, celebrity likeness, logos, lyrics, and watermark.
```

Save the selected result as `assets/examples/technicolor-dream-shop-web.webp`.

- [ ] **Step 3: Inspect interface credibility**

Open both files at original detail. Confirm recognizable navigation, hero hierarchy, section rhythm, readable short copy, consistent profile tokens, and absence of malformed UI or protected material. Regenerate only the failing asset.

- [ ] **Step 4: Record dimensions and verdicts**

Update `docs/evaluations/readme-gallery.md` with dimensions, size, interface checks, and final verdicts.

- [ ] **Step 5: Commit the web mockup pair**

```bash
git add assets/examples/coastal-painterly-portfolio-web.webp assets/examples/technicolor-dream-shop-web.webp docs/evaluations/readme-gallery.md
git commit -m "Add cinematic Americana web design examples"
```

### Task 5: Rewrite the README as a Chinese-first bilingual showcase

**Files:**
- Replace: `README.md`

**Interfaces:**
- Consumes: all six paths in the asset manifest and the approved case descriptions.
- Produces: the GitHub product page users see first.

- [ ] **Step 1: Write the bilingual hero and value proposition**

Lead with `电影感美式复古设计 Skill / Cinematic Americana Design Skill`. State in Chinese, then English, that the project translates artist-adjacent cultural atmosphere into original, adjustable decisions for wallpaper, images/posters, and websites.

- [ ] **Step 2: Add the 2×3 gallery**

Use a GitHub-compatible HTML table with relative `<img src="assets/examples/...">` paths, bilingual alt text, and short bilingual labels. Keep all six images visible without opening folded content.

- [ ] **Step 3: Add the bilingual capability overview**

Explain the three media categories, five era profiles, three resonance levels, anti-generic check, and originality guardrails. Present Chinese first and natural English second.

- [ ] **Step 4: Add six case-study sections**

For each image, include:

```markdown
### <中文案例名> / <English case name>

![<中文用途> / <English short name>](assets/examples/<file>.webp)

**需求 / Brief**  
<Chinese brief>  
<Natural English equivalent>

**设计决策 / Design decisions**
- <profile and resonance>
- <narrative contradiction>
- <three visible anchors>

**能力证明 / What this demonstrates**  
<Chinese capability statement>  
<English capability statement>

<details>
<summary>查看完整生成 Prompt / View full generation prompt</summary>

```text
<exact prompt used for this asset>
```
</details>
```

- [ ] **Step 5: Add bilingual installation, examples, and boundaries**

Keep installation technically exact. Include one wallpaper, one poster, and one website invocation. End with the research basis and originality statement in both languages.

- [ ] **Step 6: Check README structure locally**

Run:

```bash
rg -c '<details>' README.md
rg -o 'assets/examples/[a-z0-9-]+\.webp' README.md | sort -u
```

Expected: first command returns `6`; second command returns exactly the six manifest paths.

- [ ] **Step 7: Commit the README rewrite**

```bash
git add README.md
git commit -m "Rewrite README as bilingual visual showcase"
```

### Task 6: Validate the package and rendered GitHub result

**Files:**
- Update: `docs/evaluations/readme-gallery.md`
- Modify generated assets or `README.md` only when a specific validation check fails.

**Interfaces:**
- Consumes: the completed README and six assets.
- Produces: final verification evidence and a publishable repository state.

- [ ] **Step 1: Validate all image files**

Use an available image inspector to report file type, pixel dimensions, and byte size. Expected: six decodable WebP files; each at or below 1.5 MB unless the evaluation records a justified quality exception.

- [ ] **Step 2: Run structural checks**

```bash
test "$(find assets/examples -maxdepth 1 -type f -name '*.webp' | wc -l | tr -d ' ')" = "6"
test "$(rg -c '<details>' README.md)" = "6"
git diff --check
```

Expected: all commands exit `0` with no whitespace errors.

- [ ] **Step 3: Validate the unchanged Skill**

```bash
PYTHONPATH=/tmp/cinematic-skill-validator python3 /Users/fanshiyu/.codex/skills/.system/skill-creator/scripts/quick_validate.py craft-cinematic-americana
```

Expected: `Skill is valid!`. If the temporary YAML dependency is unavailable, install `PyYAML` into `/tmp/cinematic-skill-validator` and rerun without changing repository dependencies.

- [ ] **Step 4: Review the README adversarially**

Confirm: Chinese can be read independently; English conveys the same meaning naturally; all six images load; each case explains capability rather than merely mood; website images are labeled as direction mockups; originality boundaries are explicit; the first screen communicates value before installation details.

- [ ] **Step 5: Record final evidence**

Complete `docs/evaluations/readme-gallery.md` with the six asset verdicts, README counts, validator output, and remote rendering check status.

- [ ] **Step 6: Commit verification evidence**

```bash
git add docs/evaluations/readme-gallery.md README.md assets/examples
git commit -m "Verify bilingual visual README"
```

### Task 7: Publish and verify the GitHub repository

**Files:**
- No new files.

**Interfaces:**
- Consumes: clean local commits from Tasks 1–6.
- Produces: updated `main` on `shirleylana/cinematic-americana-design-skill` and verified public README rendering.

- [ ] **Step 1: Audit commit scope and status**

```bash
git status -sb
git log --oneline origin/main..HEAD
```

Expected: only intentional commits; no untracked or unstaged files.

- [ ] **Step 2: Push the approved update**

```bash
git push origin main
```

- [ ] **Step 3: Verify the remote files**

Fetch `README.md` plus all six manifest paths from `main` through the GitHub app. Expected: each fetch succeeds and the remote blob SHA matches the pushed tree.

- [ ] **Step 4: Verify the rendered repository page**

Open `https://github.com/shirleylana/cinematic-americana-design-skill` and confirm the 2×3 gallery, bilingual sections, images, and `<details>` blocks render correctly. Record the result in the final handoff.
