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

The most common defect is a swap that is right in one step and missing from the others. After any edit, reread the whole recipe and settle each of these:

- **Heat:** temperature, cooking mode, preheat, time and doneness cue.
- **Balance:** salt, acid, sweetness, fat and liquid.
- **Order:** prep, marinating, resting, and what has to finish together.
- **Equipment:** capacity, batches, and whether `kitchen.md` has it.
- **Words:** title, description, tags, notes, and later mentions of what was replaced.

Edit the file in place, since git keeps the old versions. Create a separate recipe only when both versions are worth cooking.

## Index

Every recipe has one line under `## Recipes` in `llms.txt`, updated in the same commit:

`- [Title](recipes/file.cook): description; main equipment; status`

## Pull requests

Every change reaches `main` through a pull request that Cloud merges. Branch from the latest `origin/main`, open the pull request ready for review, give Cloud the link, and stop there. Cloud's login can push straight to `main`, so this holds even when a push would succeed.

- **One dish per pull request.** Include everything that dish needs, such as its index line. Follow-up requests go on the same branch while it is open.
- **Title:** `add`, `tweak`, `fix` or `docs`, with the dish as scope, saying what the cook will notice: `tweak(garlic-butter-corn): miso replaces salt for a deeper glaze`.
- **Body:** what Cloud wanted in a sentence or two, then what changed and what it moved in the other steps.
- **Verification:** what was cooked and how it turned out, in Cloud's words. Otherwise write `Not cooked yet` and name the amounts, times or temperatures you are least sure of. Cite a source for meat temperatures.
- **Last line:** the model and harness that did the work.
