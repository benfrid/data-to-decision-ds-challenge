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

## Use of AI tools

You are allowed to use AI tools such as Claude, Gemini and GPT for any part of this
assignment. If you use them, **share your conversation history with those tools** as part
of your submission. Export the conversations or include share links (make sure the links
open for reviewers), for example in an `ai-conversations/` folder. Include the history from
coding assistants and agents too. Remove any passwords, API keys or personal information
before sharing.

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

## Scenarios

Choose one. Each scenario folder has the full story, the dataset link and how to get the data.

- [Scenario A: Should we take on this project?](../scenarios/a-project-intake/README.md)
- [Scenario B: Staffing a new interdisciplinary course](../scenarios/b-course-staffing/README.md)
- [Scenario C: Planning next year's game slate](../scenarios/c-game-slate/README.md)

## Submission and next round presentation

Send your work before the next round as a single folder or repository containing:

- Your code, with a README that lists your assumptions and how to run everything.
- The dashboard or a recording or screenshots of it.
- Your pipeline design or simple working example, including an architecture diagram.
- Your presentation file.
- Your conversation history with any AI tools you used.

In the next round, present your summary and key takeaways in about 10minuts.

Submission deadline: to be confirmed by the recruiter.
