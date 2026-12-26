# Scorch

Small-batch hot sauce, rated by how much you will regret it. Mix peppers, set the heat, and print a label that warns people.

**Live site:** https://vadym-rogynskyi.github.io/scorch-hot-sauce/

![Screenshot of Scorch](cover.jpg)

> This is a design concept. The company, its products and its prices are fictional, and nothing here takes payment.

## What it does

- Sauce mixer with nine peppers and real Scoville ranges
- Heat estimate that dilutes as you add fruit and vinegar
- Label maker with generated art and a name
- Tolerance test that finds your bottle
- Batch recipe you can take home

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
