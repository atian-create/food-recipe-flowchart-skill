# Food Recipe Flowchart Skill

Create warm hand-drawn food recipe flowcharts from dish names, recipe notes, ingredients, or reference images.

This skill is meant for visual recipe cards like:

- Xiaohongshu food recipe flowcharts
- hand-drawn ingredient-prep cards
- step-by-step cooking infographics
- watercolor cookbook-style posters

## Example

User:

```text
Use $food-recipe-flowchart to create a hand-drawn recipe flowchart for 宫保鸡丁.
```

Output style:

![Kung Pao Chicken example](examples/gongbao-chicken-flowchart.png)

## Install

Clone this repository directly into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/atian-create/food-recipe-flowchart-skill.git ~/.codex/skills/food-recipe-flowchart
```

Restart Codex, then call:

```text
Use $food-recipe-flowchart to make a recipe flowchart for 番茄炒蛋.
```

## What It Does

The skill helps an agent:

- turn a dish name into a compact recipe brief
- choose a hand-drawn food infographic layout
- generate a food image brief for an image model
- inspect generated recipe cards
- repair obvious text mistakes while keeping the hand-drawn look

## Notes

This skill does not provide professional nutrition, medical, or food-safety advice. It creates visual recipe content for creative and publishing workflows. Check recipes manually before cooking or publishing.

## License

MIT
