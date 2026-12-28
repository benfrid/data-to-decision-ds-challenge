# Scenario A: Should we take on this project?

You are the head of the project management office (PMO) at an IT services firm. A client has asked the firm to take on a new project, and leadership must decide within two weeks whether to accept it and on what terms. The firm's teams are already stretched, and people shared across projects mean that a new commitment can raise the risk of projects already under way.

Build a decision-support tool for the roughly 30 project managers and leaders involved. It should help them judge the risk of the new project under different team sizes and timelines, understand what accepting it would do to the existing portfolio, and test what-if options before deciding.

Decide for yourself what "risk" means here, what counts as an unacceptable impact on existing projects, and how much you can trust the numbers your tool produces.

Dataset: [Project Management Risk Raw](https://www.kaggle.com/datasets/ka66ledata/project-management-risk-raw)

## Use of AI tools

You are allowed to use AI tools such as Claude, Gemini and GPT for any part of this
assignment. If you use them, **share your conversation history with those tools** as part
of your submission. See the
[candidate brief](../../docs/candidate-brief.md#use-of-ai-tools) for how to share it.

## Getting the data

Download the dataset from the Kaggle page above into this scenario's `data/` folder
(that folder is git-ignored). If you have the Kaggle CLI configured:

```bash
kaggle datasets download -d ka66ledata/project-management-risk-raw --unzip -p scenarios/a-project-intake/data
```

See [`docs/candidate-brief.md`](../../docs/candidate-brief.md) for the deliverables,
scoping guidance and ground rules that apply to every scenario.
