# Sources

## Stereo odometry

- **Hartley & Zisserman (2004), [Multiple View Geometry in Computer Vision, 2nd ed.](https://www.robots.ox.ac.uk/~vgg/hzbook/)** — linear triangulation and its uncertainty (§§12.2, 12.6), covariance (§§5.2–5.3), and RANSAC (§4.7).
- **Arun, Huang & Blostein (1987), [Least-Squares Fitting of Two 3-D Point Sets](https://doi.org/10.1109/TPAMI.1987.4767965)** — rigid alignment by SVD of a $3 \times 3$ matrix.
- **Sorkine-Hornung & Rabinovich (2017), [Least-Squares Rigid Motion Using SVD](https://igl.ethz.ch/projects/ARAP/svd_rot.pdf)** — weighted centroids, weighted alignment and the determinant correction that prevents reflections (§§2–4).
- **Delmerico et al. (2019), [The UZH-FPV Drone Racing Dataset](https://rpg.ifi.uzh.ch/docs/ICRA19_Delmerico.pdf)** — dataset, sensors, and flight conditions.

## Monocular plan from interim report 1

- **Hartley (1997), [In defense of the eight-point algorithm](https://doi.org/10.1109/34.601246)** — eight-point estimation and normalisation.
- **Hartley & Zisserman (2004)** — normalisation, epipolar geometry, pose recovery and homogeneous least squares (§§4.4, 9.6, 11.1–11.2, 11.9, A5.3).
- **Nistér (2004), [An Efficient Solution to the Five-Point Relative Pose Problem](https://doi.org/10.1109/TPAMI.2004.17)** — five-point baseline.

## Supplementary

- **Carlone, [Visual and Visual-Inertial Odometry](https://vnav.mit.edu/material/20-VO-VIO.pdf#page=8)** — stereo matching, triangulation and 3D alignment in one diagram (slide 8).
- **Markley & Mortari (2000), [New Developments in Quaternion Estimation from Vector Observations](https://ntrs.nasa.gov/citations/20000034107)** — rotation uniqueness (eqs. 15 and 24). Their signed $s_3$ is $d\sigma_3$ in the code, so $s_2+s_3$ is the recorded `margin`.
- **Demmel (1997), Applied Numerical Linear Algebra** — SVD and numerical stability; §§3.2.3, 3.3, and 3.5.
- [OpenCV documentation](https://docs.opencv.org/4.x/d9/d0c/group__calib3d.html) — estimation, pose recovery, and camera models.
- [XFeat and LighterGlue](https://github.com/verlab/accelerated_features) — feature extraction and matching in the stereo pipeline.
- [UZH-FPV data and calibration](https://fpv.ifi.uzh.ch/datasets/) — sequence selection, calibration, and ground truth.

Local PDFs are excluded from Git.
