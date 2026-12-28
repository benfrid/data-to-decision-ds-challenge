# Scenario B: Staffing a new interdisciplinary course

You run a university in India and want to launch a new one-year course in Artificial General Intelligence (AGI). The course must combine skills from several disciplines, such as mathematics, robotics and biotechnology. Some departments, mathematics in particular, supply faculty to many programmes and may already carry a heavy workload.

Design a recommender system that allocates people to the new course without a major impact on existing courses. The university's leadership and department heads, about 30 people, will use it. They need to see who is recommended and why, and to run what-if scenarios, for example changing the course's skill mix, its duration or the number of faculty available, to see the effect on both the new course and existing teaching.

The course is fictional. Check any assumption you make about workload, skills or availability against the data, and decide yourself how to measure "major impact" on existing courses.

Dataset: [University HR Allocation Dataset](https://www.kaggle.com/datasets/colabsss/university-hr-allocation-dataset/data)

## Use of AI tools

You are allowed to use AI tools such as Claude, Gemini and GPT for any part of this
assignment. If you use them, **share your conversation history with those tools** as part
of your submission. See the
[candidate brief](../../docs/candidate-brief.md#use-of-ai-tools) for how to share it.

## Getting the data

Download the dataset from the Kaggle page above into this scenario's `data/` folder
(that folder is git-ignored). If you have the Kaggle CLI configured:

```bash
kaggle datasets download -d colabsss/university-hr-allocation-dataset --unzip -p scenarios/b-course-staffing/data
```

See [`docs/candidate-brief.md`](../../docs/candidate-brief.md) for the deliverables,
scoping guidance and ground rules that apply to every scenario.
