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

Pending implementation.
