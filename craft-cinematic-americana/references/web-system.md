# Web System

## Start with content architecture

Before decoration, define:

- page purpose and audience;
- primary action;
- information hierarchy;
- required sections;
- available imagery and copy;
- responsive target and accessibility constraints.

## Translate the profile into tokens

Provide implementable values or narrow ranges:

```css
:root {
  --canvas: <profile background>;
  --ink: <accessible primary text>;
  --muted: <secondary text>;
  --accent: <one restrained profile accent>;
  --line: <border color>;
  --display-font: <serif category and fallback stack>;
  --body-font: <sans or serif category and fallback stack>;
  --space-unit: 0.5rem;
  --content-max: 80rem;
  --motion-fast: 160ms;
  --motion-slow: 520ms;
  --grain-opacity: <0.02 to 0.08>;
}
```

Do not invent a proprietary font. Recommend accessible open or system fallbacks.

## Page grammar

- Use a strong hero with one focal relationship, not a collage of motifs.
- Alternate image-led and text-led sections to create editorial rhythm.
- Let one signature interaction carry the profile: slow image reveal, painted mask, contact-sheet hover, or restrained parallax.
- Keep navigation quiet and utility text legible.
- Treat products or projects as stories with setting and evidence, not identical cards by default.

## Profile translations

| Profile | Layout behavior | Signature interaction |
|---|---|---|
| Cinematic Americana | formal grid, centered hero, stately whitespace | slow ceremonial reveal |
| Desert Noir | irregular crop, blunt type, dark/light alternation | documentary contact-sheet hover |
| Technicolor Dream | postcard panels, suspended imagery, cream canvas | gentle color-field dissolve |
| Coastal Painterly | split hero, open horizon, editorial columns | painted mask reveal |
| Intimate Americana | archive rhythm, captions, quiet object details | restrained photo-stack expansion |

## Responsive behavior

- Preserve hierarchy, not desktop coordinates.
- Collapse split heroes into image-first or type-first stacks based on the primary action.
- Keep display text within readable line lengths; reduce tracking before shrinking to illegibility.
- Remove decorative overlays that obscure content on small screens.
- Maintain crop focal points with `object-position` or art-directed sources.

## Accessibility and performance

- Meet WCAG AA contrast for body text and controls.
- Provide visible focus states.
- Honor `prefers-reduced-motion`; replace movement with opacity or instant state changes.
- Keep grain and paper texture in lightweight overlays; do not bake text into images.
- Provide alt text based on image function, not mood adjectives alone.

## Delivery contract

Return information architecture, profile rationale, token table, typography roles, section layout, signature interaction, responsive rules, accessibility checks, and asset-generation prompts. When authorized, build and verify the responsive site rather than stopping at a moodboard.
