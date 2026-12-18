# Interim report 2

Run `make pdf` here to build [the report](LA-report-template-2026.pdf) with pdfLaTeX and latexmk.
Edit [the LaTeX source](LA-report-template-2026.tex) and use `make watch` for live builds.
The [assignment](../docs/ucu/second-interim-report.md) allows two pages plus references.

## Reproduce the results

The figure is included so the report builds without Python or flight data. To regenerate
it after [implementation setup](../implementation/README.md#setup), run these commands
from this directory.

```sh
(cd ../implementation && uv run python scripts/interim_2.py)
cp ../implementation/data/results/interim-2/alignment.pdf figures/
make pdf
```

The [flight comparisons](../implementation/README.md#interim-report-2) use the corrected
RANSAC code. Compare the two weighting choices using median errors. Test the RANSAC
prediction using the 90th percentile of rotation error on the same frame pairs.

For the refit check, use the winning three-point pose to select matches. Compare
the sum of squared 3D residuals on those same matches before and after the first
equal-weight refit. Separately count how many of **all** matches have squared
Mahalanobis distance below 20 for each pose. This distinguishes a better fit on
the selected points from a loss of support across all points.

Before submission, check the feedback paragraph against any comments on the submitted
first report, confirm the proposed division of work and ensure the linked repository
contains the code and figure command.
