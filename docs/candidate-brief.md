# From Data to Decision: Candidate Brief

## How this assignment works

Pick one of the three scenarios below and solve it end to end. You decide the plan, the
success criteria and the scope.

This is not a timed test. Scope your solution so that it could realistically be completed
in about 5 hours of effort. Treat 5 hours as guidance on how much to take on, not a limit;
we are not timing you.

Each scenario is a short business story built on a public Kaggle dataset. The stories are
deliberately open: there is no single right answer, and you will not be able to build
everything. We are interested in how you approach the problem and the choices you make
along the way.

You will need to submit your work prior to the next round, and present your work in about 10mins during the next round.

## Ground rules and scoping

Work on one scenario only. As a rough guide, the effort below adds up to about 5 hours.
The split is a suggestion to help you judge scope, not a schedule. Shift effort wherever
you think it earns the most, and say so in your presentation.

| Phase | Rough effort |
| --- | --- |
| Business understanding and problem framing | 40 min |
| Data exploration and quality checks | 55 min |
| Modelling, optimisation or recommender logic | 90 min |
| Dummy dashboard with what-if scenarios | 55 min |
| Cloud pipeline design or simple working example | 30 min |
| Preparing the presentation | 30 min |

- The story leaves gaps on purpose. Make reasonable assumptions and write them down.
- Do not take statements in the story or the dataset description on trust. Check them
  against the data.
- You may bring in outside data or references if you justify why.
- Polish is not the goal. A rough dashboard that supports a good decision beats a pretty
  one that does not.
- Anything you left out to keep the scope realistic belongs in your presentation as a
  next step, with how you would do it.

## What to deliver (all scenarios)

1. **Problem framing.** The business context, who uses the result, how you will judge
   success (business and model measures), and your assumptions.
2. **Data assessment.** What you found in the data, including problems, and how you
   handled each.
3. **Working prototype.** The model, optimiser or recommender, with an  evaluation
   of how well it works and where it does not.
4. **Dummy dashboard.** A simple interface for about 30 users that supports what-if
   scenarios. Any tool is fine.
5. **Cloud pipeline.** How this would run in production: data, training, inference,
   monitoring, access and rough cost. Amazon SageMaker is preferred; an equivalent cloud
   service is acceptable if you explain the choice. A design document, or a simple
   working example of the pipeline, is enough.
6. **End-to-end presentation.** From business understanding and problem formulation to
   productionisation, in slides, HTML or any tool you like.

## Scenario A: Should we take on this project?

You are the head of the project management office (PMO) at an IT services firm. A client
has asked the firm to take on a new project, and leadership must decide within two weeks
whether to accept it and on what terms. The firm's teams are already stretched, and people
shared across projects mean that a new commitment can raise the risk of projects already
under way.

Build a decision-support tool for the roughly 30 project managers and leaders involved. It
should help them judge the risk of the new project under different team sizes and
timelines, understand what accepting it would do to the existing portfolio, and test
what-if options before deciding.

Decide for yourself what "risk" means here, what counts as an unacceptable impact on
existing projects, and how much you can trust the numbers your tool produces.

Dataset: [Project Management Risk Raw](https://www.kaggle.com/datasets/ka66ledata/project-management-risk-raw)

## Scenario B: Staffing a new interdisciplinary course

You run a university in India and want to launch a new one-year course in Artificial
General Intelligence (AGI). The course must combine skills from several disciplines, such
as mathematics, robotics and biotechnology. Some departments, mathematics in particular,
supply faculty to many programmes and may already carry a heavy workload.

Design a recommender system that allocates people to the new course without a major impact
on existing courses. The university's leadership and department heads, about 30 people,
will use it. They need to see who is recommended and why, and to run what-if scenarios, for
example changing the course's skill mix, its duration or the number of faculty available,
to see the effect on both the new course and existing teaching.

The course is fictional. Check any assumption you make about workload, skills or
availability against the data, and decide yourself how to measure "major impact" on
existing courses.

Dataset: [University HR Allocation Dataset](https://www.kaggle.com/datasets/colabsss/university-hr-allocation-dataset/data)

## Scenario C: Planning next year's game slate

You are a data scientist at a mid-size video game publisher. Next year's budget is fixed,
and the portfolio team must decide which genres to back, on which platforms, and which
regions to prioritise. The head of strategy wants a recommendation grounded in the
company's market history, not instinct.

Build a planning tool for the roughly 30 people in the portfolio, marketing and regional
teams. It should forecast demand by genre, platform and region, recommend where to place
the budget, and let users run what-if scenarios, for example shifting spend from one region
to another or dropping a platform.

Decide yourself how to define a good recommendation, what the data can and cannot tell
you, and how far the forecasts can be trusted.

Dataset: [Video Game Sales](https://www.kaggle.com/datasets/gregorut/videogamesales)

## Submission and next round presentation

Send your work before the next as a single folder or repository containing:

- Code and notebooks, with a README that lists your assumptions and how to run everything.
- The dashboard or a recording or screenshots of it.
- Your pipeline design or simple working example, including an architecture diagram.
- Your presentation file.

In the next round, present your summary and key takeaways in about 10minuts.

Submission deadline: to be confirmed by the recruiter.
