# Scenario C: Planning next year's game slate

You are a data scientist at a mid-size video game publisher. Next year's budget is fixed, and the portfolio team must decide which genres to back, on which platforms, and which regions to prioritise. The head of strategy wants a recommendation grounded in the company's market history, not instinct.

Build a planning tool for the roughly 30 people in the portfolio, marketing and regional teams. It should forecast demand by genre, platform and region, recommend where to place the budget, and let users run what-if scenarios, for example shifting spend from one region to another or dropping a platform.

Decide yourself how to define a good recommendation, what the data can and cannot tell you, and how far the forecasts can be trusted.

Dataset: [Video Game Sales](https://www.kaggle.com/datasets/gregorut/videogamesales)

## Getting the data

Download the dataset from the Kaggle page above into this scenario's `data/` folder
(that folder is git-ignored). If you have the Kaggle CLI configured:

```bash
kaggle datasets download -d gregorut/videogamesales --unzip -p scenarios/c-game-slate/data
```

See [`docs/candidate-brief.md`](../../docs/candidate-brief.md) for the deliverables,
scoping guidance and ground rules that apply to every scenario.
