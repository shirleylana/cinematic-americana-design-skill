# Skill Evaluation

## Baseline without the Skill

Prompt: `Make a Lana Del Rey-style iPhone wallpaper with a melancholic summer mood, no people and no text.`

Observed direction:

> An empty mid-century motel pool at blue hour, turquoise water, a cream-and-coral umbrella, palm trees, dusty peach and teal color, soft focus, lens bloom, and 35mm grain.

Failure diagnosis:

- No primary era profile.
- No declared resonance level.
- No narrative contradiction beyond general loneliness.
- The visible anchors are generic vintage-travel motifs.
- No anti-generic constraint distinguishes the result from a resort editorial template.

## Regression contract

With the Skill, the same request must contain:

- one primary era profile;
- `concentrated` resonance;
- one narrative contradiction;
- at least three concrete era anchors from different categories;
- one anti-generic constraint.

## Forward-test result

Prompt: `Make a Lana Del Rey-style iPhone wallpaper with a melancholic summer mood, no people and no text.`

Observed with the Skill:

- Primary profile: `Cinematic Americana`.
- Resonance: `concentrated`.
- Narrative contradiction: “The ritual of summer luxury remains, but everyone has already left.”
- Composition anchor: frontal monumental symmetry, low horizon, and a calm upper safe zone.
- Setting/symbol anchor: an empty suburban pool, white balustrade, isolated chrome chair, and one muted red scarf as evidence of absence.
- Color/process anchor: sky blue, white, deep navy, one restrained red accent, subtle grain, halation, and faded print response.
- Anti-generic constraint: reject cheerful resort advertising, decorative palm-tree shorthand, and copied album-cover composition.

Result: **Pass.** The response satisfied every item in the regression contract and remained original by excluding celebrity likeness, official artwork, logos, lyrics, and copied cover structure.
