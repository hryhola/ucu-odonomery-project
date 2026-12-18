# Visual odometry for drone navigation

This UCU Linear Algebra team project estimates relative camera motion. The original monocular plan recovers rotation and translation direction. The stereo implementation uses the calibrated camera separation to recover translation in metres.

The team develops the implementation and is responsible for explaining its mathematics and core code. AI assistance focuses on explaining concepts, answering questions, and giving feedback on the team's reasoning and code. The team records AI use in the report.

- The [project brief and professor's checklist](docs/our-case.md) describe the approved scope and planned experiments. The [course materials](docs/ucu/OVERVIEW.md) contain the requirements and report templates.
- [implementation/](implementation/) contains stereo triangulation, 3D alignment with equal or uncertainty-based weights, and RANSAC. The original eight-point plan is in [interim report 1](interim-report-1/).
- The evaluation starts with synthetic ground truth and measures rotation and translation-direction errors per frame pair. Stereo also gives translation error in metres. Reported results come from experiments the team has run.
- [implementation/data/](implementation/data/README.md) holds local datasets and experiment results. Copyrighted PDFs in `sources/` are kept out of Git.
