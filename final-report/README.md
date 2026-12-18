# Final report draft

Run `make pdf` in this directory to rebuild [the draft](LA-report-template-2026.pdf)
with pdfLaTeX and latexmk. Use `make watch` while editing [the source](LA-report-template-2026.tex).
The title uses the course logo in `docs/ucu/examples/` and the draft reuses
[the interim figure](../interim-report-2/figures/alignment.pdf).

The [current assignment](../docs/ucu/final-report-submission.md) allows eight pages
of text from the abstract through the conclusion. The draft sets aside seven body
pages. The log counts the pages occupied by figures too.

| Body page | Planned content |
| --- | --- |
| 1 | Abstract, motivation and the move to stereo |
| 2 | Triangulation, depth uncertainty and motion between camera frames |
| 3 | Equal and uncertainty weights, predicted cost and uniqueness of rotation |
| 4 | Synthetic checks, SciPy comparison and rotation errors by axis |
| 5 | Conditioning, accuracy limits, measured runtime and memory |
| 6 | Camera comparison, all five variants, RANSAC settings and drift |
| 7 | Weighting trade-offs, limitations and conclusion |

Replace each `\task` and `\slot` as the team writes. Adjust the page breaks when
inserting figures. Before submission, complete the contribution and AI-use statements,
link the recording on the project card, verify the references and remove the draft labels.
