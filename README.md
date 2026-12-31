# Online Conformal Calibration of Safety Certificates for Quadrotors With Learned World Models

[Samin Yasar](https://orcid.org/0000-0002-5070-3535), [Ahmad Alsharif](https://orcid.org/0000-0003-1060-1953), and [Mahmoud Nabil Mahmoud](https://orcid.org/0000-0003-3059-7912)<br>
Department of Computer Science, The University of Alabama

Submitted to *IEEE Transactions on Vehicular Technology*, December 2026.

> **Code status.** The code, the trained checkpoints, the evaluation logs, and the scripts that produce every number in the paper will be released in this repository.

<p align="center">
  <img src="docs/overview.png" width="720" alt="Three panels. (a) A thin buffer certifies a plan, then an obstacle moves into the path. (b) The buffer widens after each false certification and shrinks slightly after other decisions. (c) A wider buffer does not certify the plan, so the vehicle brakes.">
</p>
<p align="center"><sub>Online calibration of the safety buffer (top view, not to scale). Blue: paths predicted by the ensemble members; orange: buffer; gray: obstacles; red: their safety margins.</sub></p>

## Overview

A quadrotor that plans with a world model judges a plan safe by its predicted clearance, the distance the vehicle will keep from obstacles. Safe model-based reinforcement learning subtracts a safety buffer from this prediction, often scaled by the disagreement within a model ensemble. Under distribution shifts, however, the models can err together while still agreeing, and no buffer setting bounds how often a plan judged safe breaks the safety margin.

**UC-WMPO** (Uncertainty-Calibrated World-Model Policy Optimization) adds an online conformal safety certificate to policy training and deployment.

- **Certify.** The vehicle certifies a plan only if its predicted clearance, less the buffer, stays above the safety margin. A runtime shield flies a certified plan whenever one exists.
- **Calibrate.** The buffer grows after each false certification, a certified plan followed by a margin violation, and shrinks slightly otherwise. Outcomes may arrive late and are pooled across vehicles.
- **Bound.** Under bounded predictions, the long-run fraction of all decisions that are false certifications stays at or below a user-chosen target, even while the policy keeps learning. The margin-violation rate is then bounded by this fraction plus the uncertified-decision rate, which is known at runtime.

## Results in brief

In simulation with a 1% target:

- The false-certification rate stayed within 0.9–1.8% on seven test suites, against 4–7% under the hardest shifts for the same world model with an ensemble-based buffer or none.
- When changed vehicle dynamics made the predictions unreliable, uncertified decisions rose from 0.6% to 22.5%.

Calibration does not itself reduce collisions, but it makes the uncertified-decision rate a runtime warning of rising violations.

## What will be released

| Item | Status |
|---|---|
| Code for training and deploying UC-WMPO | Coming soon |
| Trained checkpoints | Coming soon |
| Evaluation logs | Coming soon |
| Scripts that produce every number in the paper | Coming soon |

## Citation

```bibtex
@misc{yasar2026conformal,
  title  = {Online Conformal Calibration of Safety Certificates for Quadrotors With Learned World Models},
  author = {Yasar, Samin and Alsharif, Ahmad and Mahmoud, Mahmoud Nabil},
  year   = {2026},
  note   = {Submitted to IEEE Transactions on Vehicular Technology}
}
```

## Acknowledgment

This work was supported by the NASA University Leadership Initiative under Grant 80NSSC25M7098. The opinions, findings, and conclusions are those of the authors and do not necessarily reflect the views of NASA.

## Contact

For questions, please open a [GitHub issue](../../issues).
