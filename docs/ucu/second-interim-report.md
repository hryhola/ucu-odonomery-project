# Second interim report

[Moodle assignment](https://learn.ucu.edu.ua/mod/assign/view.php?id=128264)

Interim report 2 shows that your project **runs**. Your own core code works on small data, agrees with a library routine, and produces a first result you can plot. Most projects that get into trouble do so because their code first runs a few days before the deadline. This milestone moves that moment to early December, so that you have two weeks left to learn from your experiments.

**Deadline:** **Mon 7 December 2026, 23:59 Kyiv time**

**Worth:** 3 points (of the 25 for the project)

**Submission:** One PDF per team, uploaded by the team’s contact person. The PDF contains the link to your code repository.

**Format:** The project report template, with `\stage` set to 2 (this adds the *Code* line to the project card). At most **2 pages**, project card and figure included; references are not counted. Do not change the font size or the margins.

## What the report must contain

1. **Project card**, with the link to your code repository.
2. **Response to our feedback on interim report 1.** A few lines: what you changed after our comments, and anything you decided not to change, with the reason.
3. **First implementation.** What you have implemented yourselves and what you call from a library. Show that your core code runs on **small data**. Where you can, use data with a known answer: a synthetic example, a small matrix whose factorization you can check, or a planted solution. State how you checked correctness: for example, the residual $\lVert A\hat{\mathbf{x}} - \mathbf{b}\rVert$, the orthogonality error $\lVert Q^\top Q - I\rVert$, or agreement with the true solution.
4. **A first comparison with a library routine, with one figure.** Compare your implementation with the corresponding library routine (NumPy, SciPy, scikit-learn, …) in accuracy, in runtime, or in both. If you claimed in interim report 1 that your code matches the library to some tolerance, say for which problems (size, condition number) this is expected to hold. Label both axes and give units. The caption says what the reader should see.
5. **One prediction checked.** Take one prediction from interim report 1, about cost, conditioning, accuracy or a failure mode, and compare it with what you measured. For example, “runtime grows like $n^3$” against a log–log plot of time against $n$, or “the normal equations lose about $\log_{10}\kappa(A)^2$ digits” against the measured error. A prediction that turned out wrong, with an explanation, is as good as one that held.
6. **What is not working yet, and any change of plan.** Be specific: what fails, what you have tried, and what you will do about it. If you have dropped or added part of the plan, say so and say why.
7. **Outline of the final report and plan to the final submission.** The section headings of the final report, with one line each on what will go there; the remaining steps up to **Mon 21 December**; and who does what.

## The code repository

- A GitHub or GitLab repository, readable by the course staff (public, or shared with us).
- A `README` that says how to install the dependencies and how to run the code, and that names the command or notebook that reproduces the figure in your report.
- Fixed random seeds, so that we get the same figure when we run it.
- Large datasets do not belong in the repository: give a download script or a link.

The guidance boxes in the template show what belongs in each section. Delete them (or set `\showguidefalse`) before you submit.

## How it is graded

| Points | Description |
| --- | --- |
| 3 | **The baseline runs, with results.** Your own core code runs on small data and is checked for correctness; it is compared with a library routine in a figure; one prediction is checked; our feedback on interim report 1 is addressed; the outline and the plan are present; the repository reproduces the figure. |
| 2 | **Partial.** Your own code runs, but only part of the core is implemented; or there is no comparison with a library routine, no figure, or no checked prediction; or the figure cannot be reproduced from the repository; or our feedback on interim report 1 is largely ignored. |
| 1 | **Plan only.** No own core code runs yet: only data loading, library calls, or a description of what you will do. |
| 0 | Not submitted. |

We return written feedback within a week, before the final submission. The course late policy applies; late reports still receive feedback, but the later you submit, the less time you have to use it. Questions: the course Slack channel, or at the start of any class.
