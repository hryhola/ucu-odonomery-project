# UZH-FPV stereo data

Keep downloaded sequences and calibration files out of Git. The [implementation](https://github.com/hryhola/ucu-odometry-implementation#data) defaults to `implementation/data/The UZH FPV Dataset/` in this checkout. To use this folder instead, run `make estimate DATA_ROOT=../data` from `implementation/` with the extracted sequence and calibration folders directly under `data/`.
