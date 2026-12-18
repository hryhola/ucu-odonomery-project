# Final report submission

[Moodle assignment](https://learn.ucu.edu.ua/mod/assign/view.php?id=77321)

The final submission is where you show the main skill of the course: *given an applied problem, identify the linear-algebraic structure, choose the factorization, predict its cost and failure modes, and implement it*. It consists of a **report**, your **code**, a **recorded presentation** and two short **statements**. Staff grade it, and in January several classmates review your report and recording with the same criteria.

**Deadline:** **Mon 21 December 2026, 23:59 Kyiv time**

**Worth:** 12 points from staff and 4 points from peer review (of the 25 for the project). Your own reviews of classmates’ projects are worth another 4 points.

**Submission:** One PDF per team, uploaded by the team’s contact person. The project card in the PDF contains the links to the code repository and to the recording.

**Format:** The project report template, with `\stage` set to 3. At most **8 pages of text** from the abstract to the end of the Conclusion. Figures, tables, the title page, the references and the appendices are not counted. Do not change the font size or the margins.

## 1. The report

Follow the sections of the template. The guidance box in each section names the criterion it serves.

1. **Title page and project card**, with the links to the code and the recording.
2. **Abstract**: five to eight sentences giving the problem, the linear-algebra object, the methods, the main quantitative result and the main limitation.
3. **Problem and motivation** (criterion A): what goes in, what comes out, why it matters, and a short overview of the approaches in the literature.
4. **Linear-algebra formulation** (criterion A): the matrix or operator, its size and structure, the unknowns, and what you do with the matrix; why this structure suggests your methods.
5. **Methods** (criteria B and C): at most two algorithms. For each: the key idea in your own words; the central claims, proved or sketched (say which, and cite the source of any proof you do not give); the cost in flops and memory; and when it fails or becomes slow.
6. **Implementation and experiments** (criteria C and D): what you implemented and what you called from a library; the data and metrics; then accuracy, the condition numbers of the matrices you actually factor, runtime against problem size next to the predicted cost, and the size or condition number at which a method stops working.
7. **Discussion and limitations** (criteria C and D): did the experiments confirm your predictions? Explain every surprise and every failure.
8. **Conclusion**: what you achieved, the main difficulties, and what you would do next.
9. **References**: only sources you have actually read, each cited in the text, with a link or DOI. Cite the datasets and the main software you used.
10. **Appendices** (required): the **contribution statement**, saying who did what, agreed by all members; and the **AI-use statement**, saying which tools you used and for what (or that you used none). An optional appendix may hold proofs and extra results; reviewers are not required to read it.

**Figures.** Figures do not count towards the 8 pages, but keep their number **moderate**: include a figure only if it carries a result, refer to it in the text, and say in the caption what the reader should see. Label both axes, with units, and use a logarithmic axis when values span several orders of magnitude. Report the spread over repeated runs, not a single lucky run.

**Page count.** The template prints the number of pages from the abstract to the Conclusion at the end of the log file. This count includes pages taken up by figures, so it can be above 8 even when your text is within the limit.

## 2. The code

- A GitHub repository, readable by the course staff and by your reviewers (public, or shared with us).
- A `README` that says how to install the dependencies and run the code, and which script or notebook reproduces **each** figure and table in the report.
- Your own implementation of the core algorithm, separate from the library calls you compare it with.
- Fixed random seeds. Large datasets do not belong in the repository: give a download script or a link.

## 3. The recorded presentation

- **10–12 minutes**, as a video link on the project card. The link must be viewable by the course staff and your classmates until the end of January.
- **Every team member speaks**, preferably about the part of the project they worked on.
- The audience is **a classmate who has not read your report**. Cover the problem, the linear-algebra object, the idea of the method, the main result with one or two figures, and the main limitation.
- Slides are recommended. Keep them readable: few words, large fonts, labelled plots. Do not read the report aloud.
- The recording is worth **5 of the 12 staff points**; see the criteria P1–P4 below.

## 4. How it is assessed

The 12 staff points are split between the **report with the code** (7 points) and the **recorded presentation** (5 points). Each criterion is scored 0–3; a score of 0 means missing, or not recognisable as an attempt. Staff and peers use the same criteria.

### Report and code: 7 points

| Criterion | Weight | 3 | 2 | 1 |
| --- | --- | --- | --- | --- |
| **A.** Problem and formulation | 1 | problem and its practical value clear; matrix, unknowns and factorization stated precisely; method choice justified by the structure | formulation correct, but the link from structure to method choice is left implicit | LA appears only in passing, or the formulation is vague or wrong |
| **B.** Mathematics of the method | 2 | key ideas explained correctly in the team’s own words; central claims proved or convincingly sketched; notation consistent; sources cited | correct but closely follows the sources, or has gaps in the key step | errors in the key step, or a paraphrase of sources without understanding |
| **C.** Cost and failure modes | 1 | flop count and memory predicted and checked; conditioning and stability discussed for the actual matrices; limits of the method found experimentally | cost stated but not checked, or conditioning mentioned without evidence | cost or limitations mentioned only in general terms |
| **D.** Implementation and experiments | 2 | core algorithm implemented by the team; fair comparison with a library routine and a benchmark on accuracy and runtime; every figure reproducible from the `README` | implementation works, but the comparison is thin or not fully reproducible | library calls only, or results that cannot be reproduced |
| **E.** Clarity of the report | 1 | readable by a classmate; clear structure; within the page limit; every figure labelled, referred to in the text and honest; claims supported by results | mostly clear, with lapses in structure, figures or length | hard to follow; key results buried or missing; well over the page limit |

Report points $= \frac{1}{3}(A + 2B + C + 2D + E)$, out of 7.

### Recorded presentation: 5 points

| Criterion | Weight | 3 | 2 | 1 |
| --- | --- | --- | --- | --- |
| **P1.** The linear algebra, explained | 2 | the problem, the LA object and the idea of the method explained correctly and at the level of a classmate who has not read the report; the key step is shown, not only named | correct, but the key idea is rushed, or explained only in the words of the sources | the linear algebra is missing, wrong, or replaced by a list of formulas |
| **P2.** Results and limitations | 1 | the main result shown with one or two clear figures; cost and failure modes stated; limitations admitted honestly | results shown, but their meaning or their limits are left unclear | no clear result, or results without any interpretation |
| **P3.** Structure and delivery | 1 | within 10–12 minutes; a clear storyline; readable slides with few words and labelled plots; spoken, not read aloud | mostly clear, with lapses in timing, structure or slides | far outside the time; slides unreadable; text read aloud |
| **P4.** Every member | 1 | every member speaks and explains their own part with understanding | one member speaks only briefly, or only reads their part | one member does not speak at all |

Presentation points $= \frac{1}{3}(2P_1 + P_2 + P_3 + P_4)$, out of 5.

- **Staff grade** = report points + presentation points, out of 12.
- **Peer grade:** each reviewer scores the same criteria; the resulting 12-point score is averaged over reviewers and rescaled to 4. Staff moderate the peer grade and override clear outliers.

## 5. Peer review in January

- The review runs in **Moodle Workshop**, 11–24 January. Each student, individually, reviews **two** projects (report and recording) of other teams, so each project receives about five reviews.
- For each criterion you give a score 0–3 and at least two sentences of justification, then one paragraph of advice to the authors.
- **Your review quality (4 points):** 2 from Workshop, for how close your scores are to the other reviewers’ scores; 2 from staff, for whether your comments are specific, correct and useful.
- A review not submitted scores 0 for that review.

## 6. Individual grades, lateness, AI tools

- **Individual grades.** All members receive the team’s grade by default. Staff may adjust an individual grade when the contribution statement, the recording (criterion P4) or a Q&A shows a clearly unequal contribution. Staff grades and any short online Q&A are completed by 29 January.
- **Late submission.** A project that misses the Workshop submission phase cannot be peer-reviewed, so its peer grade is 0.
- **AI tools** are allowed for help with code, language editing and finding literature, and must be declared in the AI-use statement. Every member must be able to explain every equation and every line of the core code. References must be real and read; an invented reference is treated as a serious breach.

Questions: the course Slack channel, or at the start of any class.
