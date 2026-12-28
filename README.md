# From Data to Decision: An End-to-End Data Science Challenge

Pick **one** of three business scenarios and solve it end to end. You decide the plan,
the success criteria and the scope.

Takes approximately 5hours to complete. Treat it as a guidance on how much to take on, not a limit.

The scenarios are deliberately open. There is no single right answer, and you will not be
able to build everything. We are interested in how you approach the problem and the
choices you make along the way.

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
5. Cloud pipeline: a design, or a simple working example (Amazon SageMaker preferred).
6. End-to-end presentation (slides, HTML or any tool) for round 3.

Use the template in [`submission/`](submission/) for your written notes if it helps.

## Use of AI tools

You are allowed to use AI tools such as Claude, Gemini and GPT for any part of this
assignment. If you use them, **share your conversation history with those tools** as part
of your submission. Export the conversations or include share links (make sure the links
open for reviewers), for example in an `ai-conversations/` folder. Include the history from
coding assistants and agents too. Remove any passwords, API keys or personal information
before sharing.

## Getting started

This repo uses [uv](https://docs.astral.sh/uv/) to manage Python.

```bash
uv sync                          # base dependencies
uv sync --extra optimize         # optional: OR-Tools, PuLP
uv sync --extra aws              # optional: boto3, SageMaker SDK
uv run <your_command>            # run any command in the project environment
uv add <package>                 # add any other library you need
```

Use scripts, notebooks or any other tools you like, and add or remove dependencies as
needed. Download your chosen dataset into that scenario's `data/` folder (see the
scenario README). Data files are git-ignored.

## Submitting

Send a single folder or repository containing your code,
a README with your assumptions and run instructions, the dashboard (or a recording or
screenshots), your pipeline design with an architecture diagram, your presentation, and your
AI conversation history if you used AI tools.

Submission deadline: to be confirmed by the recruiter.

## Presenting

In the next round you will have 10 minutes to present your work. You will not be
able to cover everything, so decide the key message you want to communicate and build
your presentation around it.
