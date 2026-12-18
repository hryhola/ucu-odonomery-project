# Visual odometry for drone navigation

| Registration | Details |
| --- | --- |
| Entry | No. 2, submitted 17 October 2026 |
| Status | Approved |
| Team | Bohdan Prokhorov, Markiian Yatsyshyn, Vladyslav Hryhola |
| Contact | Bohdan Prokhorov |
| Application domain | Computer vision and navigation |
| Method family | SVD and low-rank approximation |

## Current stereo implementation

The [first report](../interim-report-1/) proposed monocular odometry. The [implementation](https://github.com/hryhola/ucu-odometry-implementation) uses two calibrated cameras. Their known separation gives translation in metres.

At each time step, the code undistorts matched points, filters stereo matches and triangulates each point by SVD of a $4 \times 4$ matrix. Across time steps, it fits $q_i \approx R p_i + t$ to matched 3D points by SVD of a $3 \times 3$ cross-covariance matrix $H$. The fit uses equal weights (Arun) or weights based on triangulation uncertainty. Both variants can run inside RANSAC. See the [stereo references](../sources/README.md).

The per-pair measurements include rotation error (degrees), translation error (metres) and translation-direction error (degrees). Chaining the inverse transforms gives a camera trajectory. For $H = U\Sigma V^\top$, the code also records $\sigma_2 + \det(VU^\top)\sigma_3$. Whether a small value predicts large rotation errors remains an experimental question.

## Original monocular problem

- **Input** — A sequence of camera frames with feature points matched between consecutive frames and known camera calibration.
- **Output** — Relative rotation and translation direction at each step. A single camera leaves each step's length unknown.
- **Motivation** — Camera-based motion estimation helps robots, drones, and vehicles navigate where GPS is unavailable or unreliable.

## Data

The [UZH-FPV Drone Racing Dataset](https://fpv.ifi.uzh.ch/) contains 31 indoor and outdoor flight sequences from a racing quadrotor flown by an expert pilot. It includes camera images, IMU measurements, and event-camera data. Laser-tracked ground truth is public for 16 sequences.

Two of the [tested sequences](https://github.com/hryhola/ucu-odometry-implementation/blob/main/ransac_failure.md) form an Easy/Hard comparison within UZH-FPV. The [dataset catalogue](https://fpv.ifi.uzh.ch/datasets/) labels `indoor_forward_3` Easy and `indoor_forward_7` Hard. Both use the same stereo calibration and have public ground truth.

## Monocular linear-algebra formulation

Build an $N \times 9$ matrix $A$ from $N \ge 8$ point matches between two frames. Estimate the essential matrix $E$ by solving the homogeneous least-squares problem $\min_{\lVert e\rVert_2=1} \lVert Ae\rVert_2$ using the right singular vector corresponding to the smallest singular value. Project $E$ to rank two with singular values $(s, s, 0)$ by SVD and decompose it into $R$ and $t$.

Without point normalisation, $A$ can be poorly conditioned. Translation is known up to scale.

## Original plan for methods and experiments

1. Implement the eight-point algorithm with and without Hartley normalisation. Build $A$, solve the homogeneous least-squares problem, project onto the essential-matrix set, and decompose $E$ into $R$ and $t$ using a library SVD.
2. Implement RANSAC around the same estimator. Use OpenCV for feature matching and as a five-point baseline. Compare an Easy and a Hard sequence.

## Professor's feedback

Rostyslav Hryniv approved the original topic and suggested the following checks.

- [ ] **Pose ambiguity.** Resolve the four-fold ambiguity when decomposing $E$ by triangulating matched points. Formulate triangulation as a homogeneous least-squares problem and solve it by SVD.
- [ ] **Degenerate cases.** Test small camera baselines and points on a single plane. Check whether the gap between the two smallest singular values of $A$ flags these cases.
- [ ] **Evaluation with unknown scale.** Start with synthetic data with known relative poses. Measure rotation error and translation-direction error for each frame pair.
- [x] **UZH-FPV camera model.** Check the calibration and undistort the images or feature coordinates if the camera uses a fisheye model.
- [x] **Easier real sequence.** Consider KITTI or EuRoC for the easier sequence. UZH-FPV racing footage may be difficult because of the high speeds. The stereo runs include the Easy sequence above.
- [ ] **Hartley normalisation.** Estimate the fundamental matrix $F$ from pixel coordinates and compare $\operatorname{cond}(A)$ with and without normalisation. The effect on conditioning is expected to be largest in pixel coordinates.

## Relation to the course

Lab 1 solves the inhomogeneous problem $Ax = b$ by QR. Both the monocular estimator and stereo triangulation use SVD to solve homogeneous problems. The stereo pipeline extends Lab 4's point-cloud alignment by estimating depth from images, weighting uncertain points and testing the effect of outliers.

**LLM relation** — None.

## References

- R. Hartley, “In defense of the eight-point algorithm,” *IEEE TPAMI* 19(6), 1997.
- R. Hartley and A. Zisserman, *Multiple View Geometry in Computer Vision*, 2nd ed., Cambridge University Press, 2004. Chapters 9 and 11 cover epipolar geometry, the essential matrix, and the eight-point algorithm. Chapter 4 covers normalisation and RANSAC. Appendix A5 covers homogeneous least squares by SVD.
- J. Delmerico et al., “Are We Ready for Autonomous Drone Racing? The UZH-FPV Drone Racing Dataset,” ICRA 2019. [Paper](http://rpg.ifi.uzh.ch/docs/ICRA19_Delmerico.pdf)

## Backup topic

Structure from motion on the same dataset.
