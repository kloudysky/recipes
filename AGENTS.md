# Recipes

Recipes live at `recipes/<kebab-case-title>.cook`, in [Cooklang](https://github.com/cooklang/spec). Adapt them to the equipment in `kitchen.md`.

## Format

```cooklang
---
title: Garlic Butter Corn
description: Grilled corn with garlic butter
servings: 4
tags: [side, grill]
status: idea
source: https://example.com/original
---

Mash @butter{60%g} with @garlic{2%cloves}(minced) and @salt{1/2%tsp}.

Grill @corn{4%ears} on the #grill{} at 200°C / 400°F for ~{12%minutes}, turning often, until charred in spots.

Brush the corn with the garlic butter.

> **Swap:** miso for the salt. Use 1 tbsp.
```

- Amounts, equipment and times live only in the step that uses them. Ingredient lists and total times are derived from the steps.
- Tag an ingredient with `@` where it is added. Later mentions are plain words, so it is counted once.
- Pair each time with a doneness cue. For meat, also give the internal temperature.
- `status` values are defined in `llms.txt`. Only Cloud's report of having cooked it moves a recipe past `idea`.
- `source` is optional: a link, or whoever the idea came from.
- Notes hold what the steps cannot: `**Swap:**` for a substitution and its amount, `**Learned:**` for what happened when it was cooked.

## Changing a recipe

A change is done when every step agrees with it. Swapping an ingredient or equipment can move times, temperatures, liquid, salt and step order, so reread the whole recipe after the edit.

Edit the file in place, since git keeps the old versions. Create a separate recipe only when both versions are worth cooking.

## Index

Every recipe has one line under `## Recipes` in `llms.txt`, updated in the same commit:

`- [Title](recipes/file.cook): description; main equipment; status`
