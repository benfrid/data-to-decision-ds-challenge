# From Data to Decision: An End-to-End Data Science Challenge

Pick **one** of three business scenarios and solve it end to end in about **5 hours**.
You decide the plan, the success criteria and the scope.

The scenarios are deliberately open. There is no single right answer, and you will not be
able to build everything. We want to see how you frame the problem, check the data, choose
an approach, and take it from analysis to something a team of about 30 people could use.

Read the full brief in [`docs/candidate-brief.md`](docs/candidate-brief.md).

## Choose a scenario

| | Scenario | Dataset |
| --- | --- | --- |
| A | [Should we take on this project?](scenarios/a-project-intake/README.md) | [Project Management Risk Raw](https://www.kaggle.com/datasets/ka66ledata/project-management-risk-raw) |
| B | [Staffing a new interdisciplinary course](scenarios/b-course-staffing/README.md) | [University HR Allocation Dataset](https://www.kaggle.com/datasets/colabsss/university-hr-allocation-dataset/data) |
| C | [Planning next year's game slate](scenarios/c-game-slate/README.md) | [Video Game Sales](https://www.kaggle.com/datasets/gregorut/videogamesales) |

## What to deliver

1. Problem framing: context, users, success criteria, assumptions.
2. Data assessment: what you found, including problems, and how you handled each.
3. Working prototype with an honest evaluation.
4. Dummy dashboard with what-if scenarios for about 30 users.
5. Cloud pipeline design or stub (Amazon SageMaker preferred).
6. End-to-end presentation (slides, HTML or any tool) for round 3.

Use the template in [`submission/`](submission/) for your written notes if it helps.

## Getting started

This repo uses [uv](https://docs.astral.sh/uv/) to manage Python.

```bash
uv sync                      # base dependencies
uv sync --extra optimize     # optional: OR-Tools, PuLP
uv sync --extra aws          # optional: boto3, SageMaker SDK
uv run jupyter lab           # notebooks
uv run streamlit run <your_app>.py
```

You are free to use other tools and add or remove dependencies. Download your chosen
dataset into that scenario's `data/` folder (see the scenario README). Data files are
git-ignored.

## Submitting

Send a single folder or repository before round 3 containing your code and notebooks,
a README with your assumptions and run instructions, the dashboard (or a recording or
screenshots), your pipeline design with an architecture diagram, and your presentation.

Submission deadline and presentation length: to be confirmed by the recruiter.
