# Recipe Brief

Use this reference to turn a dish name or recipe notes into a compact visual recipe brief.

## Brief Fields

- Dish name:
- Intended format:
- Visual style:
- Finished dish:
- Ingredients:
- Sauce/seasoning:
- Prep:
- Cooking steps:
- Text to render:
- Avoid:

## Default Step Pattern

For most home-cooking Chinese dishes:

1. Prep or marinate main ingredient.
2. Mix sauce or prepare aromatics.
3. Heat oil and cook aromatics/main ingredient.
4. Add sauce/secondary ingredients and reduce or finish.

Use 3 steps for simple cold dishes and 5 steps for more complex recipes.

## Example: Kung Pao Chicken

- Dish name: `宫保鸡丁`
- Finished dish: glossy diced chicken with peanuts, dried red chilies, scallion pieces, and reddish-brown sauce.
- Ingredients: chicken thigh, peanuts, dried chilies, scallion, ginger, garlic, Sichuan peppercorns, cucumber cubes, sauce.
- Sauce: light soy sauce, vinegar, sugar, starch, cooking wine or water.
- Steps:
  1. `鸡肉切丁腌制`
  2. `调宫保料汁`
  3. `爆香辣椒花椒`
  4. `下鸡丁花生翻炒收汁`

## Example Prompt Shape

```text
Create a warm hand-drawn watercolor recipe flowchart for "[dish name]".
Use cream paper texture, black handwritten Chinese, a large finished dish illustration, an ingredient-prep area, and a vertical cooking-step column.
Text:
Title: "[dish name]"
Section: "食材准备："
Ingredients: "[short ingredient list]"
Section: "步骤："
STEP1: "[short step]"
STEP2: "[short step]"
STEP3: "[short step]"
STEP4: "[short step]"
No logos, no watermark, no unrelated brands.
```
