# Originality Guardrails

## Translate, do not imitate

When the user says “in Lana Del Rey's style” or names an album era:

1. Acknowledge the reference briefly.
2. Select the closest era profile.
3. Translate the reference into composition, setting, color, typography, light, material, and narrative evidence.
4. Write generation prompts with those attributes rather than the artist's name as the style instruction.

## Protected and identifying material

Do not default to or bundle:

- the artist's likeness or a close lookalike;
- official logos or album typography lockups;
- lyrics or distinctive quoted copy;
- album covers, music-video frames, tour graphics, or merchandise artwork;
- a cover's distinctive subject/placement/background combination.

Use an original fictional adult subject, a person-free scene, or user-provided material they are authorized to use.

## Cover-similarity test

Before delivery, compare at the level of structure:

- Is the subject posed in the same place and orientation?
- Is the background the same distinctive environment?
- Is the title positioned and styled as the same lockup?
- Are the same symbolic props carrying the composition?

If two or more answers are yes, change the framing, setting, subject, and graphic hierarchy—not only the palette.

## Factual references

It is acceptable to discuss albums, eras, public works, and documented visual themes as factual context. Keep reference notes concise and do not reproduce source text or images inside the Skill.

## Ambiguity and error handling

- **Unknown era:** map the user's traits to the closest profile and label the mapping as an interpretation.
- **Conflicting profiles:** preserve one primary profile; remove incompatible secondary lighting, palette, or layout.
- **Requested celebrity likeness:** use the appropriate image workflow and supplied reference only when permitted; otherwise offer an original fictional subject or person-free alternative.
- **Lyrics or logo request:** ask the user to supply material they are authorized to use; otherwise propose original copy and typography.
- **Unavailable generation tool:** return a complete execution-ready brief without claiming generation.

## Final originality statement

Use one concise line:

```text
Originality check: translated the reference into <visible attributes>; excluded celebrity likeness, official artwork, logos, lyrics, and copied cover composition.
```
