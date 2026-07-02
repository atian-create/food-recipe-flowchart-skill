---
name: food-recipe-flowchart
description: Create hand-drawn food recipe flowcharts and visual recipe cards from dish names, recipe notes, ingredients, cooking steps, or reference images. Use when the user asks for food illustrations, cooking infographics, Xiaohongshu recipe cards, ingredient-prep diagrams, step-by-step cooking flowcharts, or adapting a recipe into a save-worthy visual image.
---

# Food Recipe Flowchart

Turn a dish or recipe into a warm hand-drawn recipe flowchart: a large finished dish illustration, ingredient-prep area, step-by-step cooking panels, and readable recipe text.

## Workflow

1. Identify the output target.
   - Default to a vertical Xiaohongshu-style food card when the user does not specify format.
   - Use 3:4 or long vertical poster proportions for a single flowchart.
   - Use a multi-page graphic note only when the user asks for multiple pages.

2. Read only the needed reference files.
   - For visual style and layout: read `references/style-guide.md`.
   - For recipe content structure: read `references/recipe-brief.md`.
   - Before final delivery: read `references/quality-gate.md`.

3. Build a recipe brief before generating.
   - Dish name.
   - Main ingredients and aromatics.
   - Sauce or seasoning.
   - Three to five cooking steps.
   - Finished-dish visual cues.
   - Any reference-image style notes.

4. If the user only gives a dish name, create a normal home-cooking version.
   - Use common ingredients and safe generic steps.
   - Avoid pretending the recipe is authentic, secret, restaurant-grade, or nutritionally verified.
   - Tell the user they can replace ingredients or steps afterward.

5. Generate the image when an image tool is available.
   - Treat reference images as style and layout anchors, not content to copy.
   - Ask the image model for food, utensils, ingredient characters, and paper texture.
   - Keep the text short: title, ingredient list, and step labels.

6. Inspect and repair.
   - Check dish identity, ingredient accuracy, text legibility, and step order.
   - If generated Chinese is wrong, preserve the illustration and patch the key text locally.
   - Prefer a light text repair that keeps the hand-drawn feeling over a heavy clean UI overlay.

7. Save the final asset.
   - Save generated images into the current project or a user-specified folder.
   - Return the final image path and, when useful, a preview.

## Default Flowchart Structure

- Top: big hand-written dish title with a small underline or doodle.
- Left or center: large finished dish illustration.
- Left lower: `食材准备：` with ingredient drawings and a short ingredient line.
- Right column: `步骤：` with 3-5 cooking panels.
- Corners: cute ingredient mascots, sparkles, hearts, steam, and small marks.
- Background: warm cream paper, watercolor texture, ink lines, soft shadows.

## Text Rules

- Keep Chinese in-image text concise.
- Use exact dish names and common cooking terms.
- Prefer this label set:
  - `食材准备：`
  - `步骤：`
  - `STEP1：...`
  - `STEP2：...`
  - `STEP3：...`
  - `STEP4：...`
- Do not add brand names, logos, nutrition claims, calorie claims, or medical claims.

## Delivery Checklist

Before final response, verify:

- The dish is visually recognizable.
- The ingredients match the dish.
- The cooking steps are plausible and ordered.
- The main title is readable.
- Key Chinese text has no obvious wrong characters.
- The final file exists at the path you return.
