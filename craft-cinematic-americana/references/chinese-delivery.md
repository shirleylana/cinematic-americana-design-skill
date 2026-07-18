# Chinese Delivery Playbook

## Language contract

- Use Chinese for user-facing reasoning, labels, assumptions, and quality verdicts when the user writes in Chinese.
- Keep final prompts for image-generation tools in English unless the user explicitly requests Chinese prompts.
- Preserve exact user-supplied text in its original language and quote it verbatim.
- Avoid machine-translated parallel prose during normal Skill use. Bilingual presentation is for repository documentation; execution responses should be concise in the user's language.

## Disambiguate Chinese fan shorthand

Interpret terms by context rather than by their literal characters:

| Expression in a design request | Default interpretation | Do not infer |
|---|---|---|
| `打雷感`, `雷味`, `很打雷` | Lana Del Rey-adjacent cinematic Americana aesthetics | lightning, thunder, storms, or rain |
| `拉娜感`, `Lana 感` | era profile + narrative contradiction + visible anchors | celebrity likeness or copied cover |
| `美式忧郁`, `忧郁夏日` | emotional direction to be grounded in one profile | generic blue tint or empty sadness |
| `复古电影感` | composition, optical process, palette, and material decisions | grain-only retro filter |

Add literal storm weather only when the brief also contains explicit evidence such as `闪电`, `雷暴`, `暴雨`, `天气`, `storm`, `lightning`, or `thundercloud`.

## Fast defaults

When the user requests direct execution and details are reversible:

| Missing detail | Default |
|---|---|
| Chinese artist-adjacent intensity | `concentrated` |
| Phone wallpaper ratio | 9:19.5 portrait |
| Desktop wallpaper ratio | 16:10 landscape |
| People or likeness not specified | person-free scene |
| Wallpaper text not specified | no text |
| Exact era not specified | choose from the mood and state the interpretation after execution |
| Secondary profile | none |

Do not ask for palette, camera, grain, or era when the Skill can infer them without irreversible consequences.

## Choose a profile from Chinese mood cues

| User cues | Primary candidate |
|---|---|
| 华丽、蓝天、泳池、仪式感、盛夏离场 | Cinematic Americana |
| 黑白、公路、危险、疲惫、冷硬 | Desert Noir |
| 蜜月、慢电影、花、月亮、珊瑚与青绿 | Technicolor Dream |
| 海岸、末日感、手绘、亲密、开放地平线 | Coastal Painterly |
| 家庭、门廊、旧物、信仰、记忆、缺席 | Intimate Americana |

When cues fit multiple profiles, choose one primary profile and use one motif from a secondary profile at most.

## Direct-generation response shape

Generate first. After showing or linking the artifact, use this compact Chinese shape:

```text
谱系与强度：<profile> · <resonance>
核心叙事：<one visible contradiction and its key evidence>
原创性与质量检查：<safe zones/text/hierarchy verdict>; excluded likeness, official artwork, logos, lyrics, and copied cover composition.
```

Do not expose a long internal design brief before the artifact unless the user asks for the reasoning.

## Design-guidance response shape

For a Chinese user who asks for a direction rather than execution, return only relevant sections:

1. `方向` — concept, resonance, primary profile, narrative contradiction.
2. `时代锚点` — three or more visible choices from different categories.
3. `视觉系统` — palette, type, framing, light, and texture.
4. `媒介配方` — wallpaper composition, poster prompt, or web tokens/layout.
5. `英文生成 Prompt` — execution-ready when an image tool is the next step.
6. `原创性检查` — transformation and exclusions.

## Case-proven medium patterns

Use these as structural evidence, not templates to copy:

- **Phone wallpaper:** reserve the clock and dock zones; place era identity in the lower-middle relationship and large atmosphere.
- **Desktop wallpaper:** preserve calm edge zones; use one symbolic object rather than a row of decorative props.
- **Poster:** reserve the title zone before generation; verify exact spelling; keep one display role and one utility role.
- **Portfolio web:** use a split hero, editorial rhythm, one signature interaction, and a clear content hierarchy.
- **Shop web:** treat products as stories, preserve a clear action, and keep utility text quieter than the emotional display role.

## Post-generation quality loop

Inspect the actual output in this order:

1. **Intent:** Did Chinese shorthand map to the intended cultural aesthetic rather than a literal object or weather event?
2. **Recognition:** Can the primary profile be inferred without its label?
3. **Structure:** Are the narrative contradiction and three anchor categories visible?
4. **Function:** Do safe zones, exact poster text, or web hierarchy work?
5. **Originality:** Is the result free of protected material and copied cover structure?

Retry once only when a single, correctable failure is clear. State the exact correction and preserve all passing choices.
