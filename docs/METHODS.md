# Methods and metrics

## Pipeline
Images are flattened into numerical pixel columns and class labels. BSTabDiff is trained on the flattened data, sampled, and reshaped to the original image grid. The ordering arms include raster/default, random explicit permutation, GO-BS, and patch-major spatial ordering. For 28×28 images, spatial order follows 4×4 patches.

## Downstream utility
TSTR: fit a logistic-regression classifier on synthetic labeled images, then evaluate on the official real test set. TRTR: same model family fitted to real training images. Class weighting, preprocessing, and subset sizes are determined by the corresponding runner and should be checked when comparing datasets.

## Fidelity
Reported FID/KID use a **custom CNN feature extractor**, not Inception-V3. FID values are meaningful only under the same extractor and preprocessing. A discriminator ROC AUC of 0.5 indicates chance-level separation; 1.0 indicates perfect separation by the tested discriminator, not an absolute measure of image quality.

## Coverage
Precision, recall, diversity ratios, and nearest-neighbor comparisons are supplementary empirical diagnostics. Nearest-neighbor checks are not formal privacy guarantees.

## Training budgets
BSTabDiff experiments use epochs; baseline DDPM experiments use optimization steps. These units are not interchangeable. The reported U-Net and TabDDPM baselines are explicitly undertrained and single-seed.

## Block granularity
M denotes both the number of blocks and the latent dimension. At M=49 with spatial patch-major ordering on 28×28 inputs, each block exactly matches one 4×4 patch. Comparisons across M also vary the learned diffusion-prior parameter count.

## Prevalence
PneumoniaMNIST training prevalence is approximately 26% normal and 74% pneumonia. Balanced and prevalence-matched synthetic sampling are different evaluation protocols and must not be silently pooled.
