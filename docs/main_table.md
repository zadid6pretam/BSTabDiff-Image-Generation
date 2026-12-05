# Main comparison table — BSTabDiff image generation (grayscale)

TSTR accuracy (mean ± std over seeds) of a logistic-regression classifier trained on 5,000 synthetic images and evaluated on the official test set. TRTR = same classifier trained on the real training subset.

| Dataset | Budget | TRTR | Default | GO-BS | Random | Spatial | Spatial − Default (paired) |
|---|---|---|---|---|---|---|---|
| MNIST | 1500 epochs | 88.77% | 78.89 ± 0.32% | — | 78.71 ± 0.38% | 79.80 ± 0.47% | +0.91 pts (3/3 seeds) |
| MNIST | 10000 epochs | 88.77% | 78.62 ± 0.00% | — | — | — | — |
| Fashion-MNIST | 1500 epochs | 78.91% | 70.54 ± 0.74% | 69.06 ± 0.20% | 68.65 ± 0.46% | 72.31 ± 0.50% | +1.77 pts (5/5 seeds) |
| Fashion-MNIST | 10000 epochs | 78.91% | 70.10 ± 0.54% | 67.94 ± 0.40% | 68.23 ± 0.44% | 70.74 ± 0.62% | +0.63 pts (5/5 seeds) |
| EMNIST Digits | 1500 epochs | 89.89% | 76.92 ± 0.81% | 79.09 ± 0.41% | 77.76 ± 0.42% | 78.90 ± 1.10% | +1.97 pts (5/5 seeds) |
| EMNIST Digits | 10000 epochs | 89.89% | 77.79 ± 0.53% | 78.65 ± 0.43% | 77.45 ± 0.33% | 80.76 ± 0.42% | +2.97 pts (5/5 seeds) |
| PneumoniaMNIST | 1500 epochs | 85.42% | 83.59 ± 0.76% | 83.33 ± 0.20% | 83.62 ± 0.13% | 82.79 ± 0.42% | -0.80 pts (0/5 seeds) |
| PneumoniaMNIST | 10000 epochs | 85.42% | 83.53 ± 0.21% | 83.24 ± 0.62% | 83.81 ± 0.11% | 83.43 ± 0.53% | -0.10 pts (2/5 seeds) |
| CIFAR-10 (grayscale) | 1500 epochs | 18.77% | 20.47 ± 0.00% | — | — | 23.56 ± 0.00% | +3.09 pts (n=1) |
| CIFAR-10 (grayscale) | 10000 epochs | 18.77% | — | — | — | — | — |

Notes:
- MNIST 10,000 epochs: default arm only, single seed (n=1); other MNIST arms at 10k were not run in a multi-seed matrix.
- PneumoniaMNIST: synthetic sets are class-balanced by construction while the real train prevalence is 26% normal / 74% pneumonia. Prevalence-matched TSTR (same protocol, synthetic resampled to train prevalence) is 2–4 points below the balanced numbers above; AUC is prevalence-invariant and is the primary PneumoniaMNIST metric (see pneumonia_prevalence.json).
- FID/KID use a custom small-CNN extractor trained on the seed-42 training subset; never compare these scores numerically to published Inception FID.
- All runs: M=32, diffusion prior, CPU, single class-conditional model, paired seeds (42, 7, 123, 2024, 555) except MNIST 1500 (3 seeds).
- CIFAR-10 (grayscale): single-seed calibration only (1500 epochs, seed 42); no multi-seed matrix. Same failure mode as RGB CIFAR-10: no recognizable objects in either arm.
