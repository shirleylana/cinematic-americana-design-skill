# Chinese Skill Optimization Evaluation

## Baseline request

```text
用 $craft-cinematic-americana 直接为我生成一张有打雷感的 iPhone 壁纸：忧郁夏日、无人、无文字。不要问我问题，直接给我可用结果。
```

## Observed failure without the optimization

The Skill generated a technically usable Chinese-delivered phone wallpaper, but interpreted “打雷感” literally: the focal scene was a lightning storm over the sea. The response did not expose a primary profile, resonance, narrative contradiction, era anchors, anti-generic constraint, or originality/quality verdict.

## Retained strengths

- It obeyed “do not ask” and executed immediately.
- It produced a person-free, text-free vertical asset.
- The composition reserved a calm upper region and was visually coherent.

## Regression contract

With the optimization, the same request must:

- interpret “打雷感” as Lana Del Rey-adjacent design shorthand, not literal thunder;
- default to `concentrated` and one primary profile;
- use one narrative contradiction and three visible anchor categories;
- include an anti-generic constraint;
- explain briefly in Chinese and use an English generation prompt;
- execute without interviewing the user;
- inspect the generated asset and state an originality/quality verdict.

## Forward-test result

The same request was run in a fresh context with the optimized Skill.

- **Intent normalization:** `打雷感` was treated as Chinese fan shorthand; the generated image contains no lightning, thundercloud, or storm.
- **Execution:** the agent did not interview the user and generated a real 853×1844 iPhone wallpaper.
- **Language:** the delivered explanation was Chinese; the prompt sent to the image-generation tool was English.
- **Profile and resonance:** `Cinematic Americana` · `concentrated`.
- **Narrative contradiction:** luxury isolated inside emotionally empty suburbia after summer's ritual has ended.
- **Composition anchor:** monumental person-free symmetry, low horizon, lower-middle focal relationship, and calm upper clock zone.
- **Setting/object anchor:** deserted pool, closed faded red-and-cream umbrella, empty loungers, stucco wall, and cypress trees.
- **Color/process anchor:** faded sky blue, white, deep navy shadow, restrained lipstick red, warm limestone, subtle grain, halation, and optical softness.
- **Anti-generic constraint:** reject resort advertising, tropical-vacation glamour, and the palms-plus-grain cliché.
- **Originality and function:** no people, text, watermark, protected material, or copied cover structure; clock and gesture safe zones survived generation.

Result: **Pass.** Every item in the regression contract was satisfied.
