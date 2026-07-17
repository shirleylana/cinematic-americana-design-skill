---
name: craft-cinematic-americana
description: Use when a user requests a Lana Del Rey-style or Lana-adjacent aesthetic, cinematic Americana, melancholic vintage glamour, album-era visual direction, or an original wallpaper, image, poster, landing page, portfolio, shop, website, or moodboard with this cultural and visual language.
---

# Craft Cinematic Americana

## Core principle

Translate an artist reference into an original, visible design system. Preserve the emotional and cultural logic; do not copy a likeness, cover, logo, lyric, merchandise graphic, or signature composition.

## Workflow

1. Parse the brief: medium, subject, format, text, assets, mood, and constraints.
2. Select a resonance level and one primary era profile.
3. State one narrative contradiction and choose era anchors from different categories.
4. Load only the references required by the requested medium.
5. Produce implementable decisions, then generate or build when authorized.
6. Run the specificity and originality checks before delivery.

Do not force an interview when missing details are reversible. Infer sensible defaults and state them briefly. Ask one focused question only when aspect ratio, likeness, supplied assets, or site scope materially changes the result.

## Select resonance

| Level | Use | Required evidence |
|---|---|---|
| `subtle` | Broad commercial usability | Shared core + one era anchor |
| `recognizable` | Clearly authored mood | One contradiction + two era anchors + analog treatment |
| `concentrated` | Explicit Lana Del Rey or album-era request | One contradiction + three anchors from different categories + one anti-generic constraint |

Default explicit artist-adjacent requests to `concentrated`. Read [visual-core.md](references/visual-core.md) for the anchor categories and direction contract.

## Select one primary profile

| Profile | Reference family | Distinguishing tension |
|---|---|---|
| Cinematic Americana | *Born to Die* / *Paradise* | Ceremony inside suburbia; glamour against emptiness |
| Desert Noir | *Ultraviolence* | Vulnerable beauty under roadside menace |
| Technicolor Dream | *Honeymoon* / *Lust for Life* | Old-Hollywood poise inside mundane travel space |
| Coastal Painterly | *Norman Fucking Rockwell!* | Intimacy at the edge of a beautiful ending |
| Intimate Americana | *Chemtrails*, *Blue Banisters*, *Ocean Blvd* | Ordinary domestic evidence carrying memory, faith, and absence |

Read [era-profiles.md](references/era-profiles.md) after selecting the profile. Use at most one secondary profile; it may contribute one motif or material treatment but never control palette, typography, or composition.

## Load the medium recipe

| Request | Required reference |
|---|---|
| Standalone image, poster, cover-like original artwork | [image-recipes.md](references/image-recipes.md) |
| Phone, tablet, or desktop wallpaper | [wallpaper-recipes.md](references/wallpaper-recipes.md) |
| Landing page, portfolio, editorial site, or shop | [web-system.md](references/web-system.md) |

Always read [originality-guardrails.md](references/originality-guardrails.md) for direct imitation, likeness, lyrics, logos, official assets, or cover-like requests.

## Output contract

Return only the sections that help the requested medium:

1. **Direction** — concept, resonance, primary profile, and narrative contradiction.
2. **Era anchors** — concrete composition, setting, color, typography, symbolism, or photographic choices.
3. **Visual system** — palette, type roles, framing, light, texture, and restraint.
4. **Medium recipe** — final image prompt, wallpaper-safe composition, or web tokens and layout.
5. **Originality check** — what was transformed, excluded, and kept deliberately original.

Every adjective must map to a visible or implementable choice. “Dreamy, vintage, cinematic” alone is not a direction.

## Execute when authorized

- For bitmap artwork, use the available image-generation workflow after shaping the prompt.
- For websites, define information architecture and tokens first, then use the available site-building workflow when present.
- If execution tooling is unavailable, return a complete generation-ready or implementation-ready brief; never claim an artifact was produced.

## Specificity check

Before delivery, remove the artist and album labels mentally. The visible decisions must still distinguish the selected profile from generic travel advertising, fashion editorial, rustic lifestyle design, or retro templates.

For `concentrated` work, verify all four:

- one narrative contradiction;
- three anchors from different categories;
- one explicit anti-generic constraint;
- a profile that can be inferred from visible evidence rather than its label.

## Common mistakes

| Failure | Correction |
|---|---|
| Palm trees + film grain presented as the whole style | Add a profile-specific contradiction, composition, and symbolic anchor |
| Mixing several album eras equally | Restore one primary profile; retain one secondary motif at most |
| Long moodboard prose with no decisions | Convert each descriptor into color, type, framing, light, texture, or layout |
| Safe but generic retro Americana | Raise resonance and apply the profile's anti-generic constraint |
| Copying official imagery or celebrity likeness | Change subject, setting, framing, and symbols; use an original fictional subject or person-free scene |
| Website treated as a large poster | Define hierarchy, content rhythm, responsive behavior, interaction, and accessibility |
