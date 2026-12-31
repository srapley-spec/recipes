# Recipes

The recipes, menus and finished meals behind a home cooking app. This repository holds data only. The app's code, and the schemas these files follow, are in [cooking-assistant](https://github.com/srapley-spec/cooking-assistant).

- `recipes/`: one file for each recipe. A recipe can be a part of another, so the herb butter and each steamed vegetable can be used alone.
- `menus/`: which recipes make up a meal, course by course.
- `pictures/`: a picture for a recipe until there is one of our own. Other people took them; `pictures.json` says who, on what licence and where each is from. All are cropped.
- `config/`: the lists recipes are filed under, the safe temperatures the app checks against, and what was in the cupboard and spice drawer on the day it was checked.
- `cooks/`: what happened when a meal was cooked, with times and probe temperatures.

Anything that was not written down is listed under `gaps`, or marked `planned` or `not-recorded`. It is never filled in with a guess that looks like a fact.

This repository is public. It holds no plans for future meals, no personal preferences or dietary needs, no lists of kitchen equipment, and no photos of people.
