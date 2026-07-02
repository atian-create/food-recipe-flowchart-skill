# Quality Gate

Use this reference before returning a generated recipe image.

## Must Pass

- Dish name is correct and prominent.
- Main dish illustration matches the dish.
- Ingredients are plausible for the dish.
- Steps are in a reasonable cooking order.
- The largest Chinese text is readable.
- No obvious wrong Chinese characters in title, ingredient heading, or step labels.
- No logos, watermarks, fake restaurant names, or unrelated claims.
- Output file exists in the final path.

## Repair Rules

- If the food looks right but generated Chinese has a few wrong characters, patch only the broken text locally.
- If text repair covers too much illustration, create a lighter repair version and prefer the one with better visual integrity.
- If the dish is visually wrong, regenerate with stronger ingredient and finished-dish cues.
- If the image is too decorative and not useful as a recipe, ask for more recipe-card density: ingredients, steps, sauce, and final texture cues.
- If the image is too crowded, reduce steps to 4 and move details to the caption.
