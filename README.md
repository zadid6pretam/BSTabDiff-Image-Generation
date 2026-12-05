# BSTabDiff Beyond Tabular Data: Spatial Structure and Fidelity-Utility Trade-offs in Grayscale Image Generation

**An exploratory study of block-subunit diffusion for low-resolution image synthesis.** 

BSTabDiff was developed for High-Dimensional Low-Sample Size (HDLSS) tabular data. Here, grayscale images are flattened into numerical pixel features, modeled with BSTabDiff, and reshaped into images at generation time. We investigate how block-subunit factorization prior, feature ordering, block organization, training budget, and synthetic class prevalence influence fidelity, distributional coverage, and downstream utility.

## Original BSTabDiff: paper, implementation, and resources

This repository reports **new exploratory image generation experiments** using BSTabDiff. The original BSTabDiff model, implementation, and published tabular-data evaluation are documented separately in our **NeurIPS 2026** paper, *BSTabDiff: Block-Subunit Diffusion Priors for High-Dimensional Tabular Data Generation*.

| Resource | Link |
|:--|:--|
| **Original source code** | [BSTabDiff GitHub](https://github.com/zadid6pretam/BSTabDiff) |
| **NeurIPS 2026 paper** | [Official NeurIPS paper page](https://neurips.cc/virtual/2026/poster/151140) |
| **Preprint** | [arXiv:2606.09257](https://arxiv.org/abs/2606.09257) |
| **Project webpage** | [BSTabDiff project](https://www.zadidhabib.com/bstabdiff.html) |
| **Python package** | [BSTabDiff on PyPI](https://pypi.org/project/bstabdiff/) |
| **Interactive demo** | [BSTabDiff Studio on Hugging Face](https://huggingface.co/spaces/zadid6pretam/BSTabDiff-Studio) |

**Please cite the original NeurIPS 2026 BSTabDiff paper when using the method, implementation, or findings derived from it.** This image generation repository is an exploratory extension and is not itself a published paper.

## At a glance

![Real MNIST and generated digits from three diffusion models](figures/mnist_4panel_spatial.webp)

*Real MNIST | BSTabDiff with spatial ordering | small U-Net DDPM | TabDDPM. Rows show classes 0–9. The U-Net and TabDDPM runs are preliminary, single-seed, undertrained calibrations; this figure is not a comparison against converged image generation baselines.*

![Real MNIST and generated digits from three diffusion models](figures/tabddpm_vs_bstabdiff_side_by_side.webp)

*Real MNIST | BSTabDiff with spatial ordering | TabDDPM*

### MNIST calibration: identical evaluation pipeline

The study uses a stratified 5,000-image training subset (seed 42) and evaluates a Logistic Regression classifier trained on 5,000 generated images against the official real MNIST test set. The corresponding Train on Real/Test on Real (TRTR) reference is **88.77%**.

| Generator | TSTR accuracy ↑ | CNN-feature FID ↓ | Training configuration |
|:--|--:|--:|:--|
| Real MNIST (TRTR reference) | 0.8877 | — | 5,000 real training images |
| **BSTabDiff, spatial** | **0.7980 ± 0.0047** | **64.4** | 1,500 epochs; TSTR is a 3-seed mean |
| BSTabDiff, raster/default | 0.7889 ± 0.0032 | 91.4 | 1,500 epochs; TSTR is a 3-seed mean |
| Small U-Net DDPM | 0.4331 | 483.3 | 2,000 steps; one undertrained run |
| TabDDPM | 0.1199 | 2350.2 | 1,000 steps; one undertrained run |

**NB** The BSTabDiff TSTR entries above are *multi-seed means*, whereas the pictured synthetic examples and FID scores are from the corresponding calibration/evaluation artifacts. For the pictured seed 42 BSTabDiff run, spatial TSTR was 0.7994 and default TSTR was 0.7858. 

**FID is computed using features from a small custom CNN**, not the conventional Inception network. These scores are only meaningful within this study's shared extractor and evaluation protocol and must not be compared numerically with published Inception FID scores.

The U-Net is a small approximately 1.54M parameter model, trained for only 2,000 steps (~3.5 hours on the CPU-only VM). TabDDPM was also undertrained. The results describe **the evaluated compute limited configurations**, not the relative performance of converged models. A better-tuned or longer-trained image-native model may reverse the ranking.

## Grayscale dataset results: ordering and training budget

**TSTR accuracy (%), mean ± standard deviation across seeds.** `Default` means raster order; `Spatial` means patch-major ordering. Unless otherwise specified, M=32. A dash indicates no reported experiment. The full table, including GO-BS and random ordering, is in [`docs/main_table.md`](docs/main_table.md).

| Dataset | Epochs | Real TRTR | Default | Spatial | Spatial − Default |
|:--|--:|--:|--:|--:|--:|
| MNIST | 1,500 | 88.77 | 78.89 ± 0.32 | **79.80 ± 0.47** | +0.91 pp (3 paired seeds) |
| Fashion-MNIST | 1,500 | 78.91 | 70.54 ± 0.74 | **72.31 ± 0.50** | +1.77 pp (5 paired seeds) |
| Fashion-MNIST | 10,000 | 78.91 | 70.10 ± 0.54 | **70.74 ± 0.62** | +0.63 pp (5 paired seeds) |
| EMNIST Digits | 1,500 | 89.89 | 76.92 ± 0.81 | **78.90 ± 1.10** | +1.97 pp (5 paired seeds) |
| EMNIST Digits | 10,000 | 89.89 | 77.79 ± 0.53 | **80.76 ± 0.42** | +2.97 pp (5 paired seeds) |
| PneumoniaMNIST | 1,500 | 85.42 | **83.59 ± 0.76** | 82.79 ± 0.42 | −0.80 pp (5 paired seeds) |
| PneumoniaMNIST | 10,000 | 85.42 | **83.53 ± 0.21** | 83.43 ± 0.53 | −0.10 pp (5 paired seeds) |
| CIFAR-10, grayscale | 1,500 | 18.77 | 20.47 | **23.56** | +3.09 pp (**one seed only**) |

The reported CIFAR-10 grayscale improvement is in **weak classifier utility**, not recognizable object generation: qualitative samples did not show coherent objects. PneumoniaMNIST also differs in sample count and class balance; see the prevalence note below.

### What these observations do and do not show

- Spatial ordering helps TSTR on the evaluated MNIST, Fashion-MNIST, and EMNIST configurations, but **not consistently on PneumoniaMNIST**.
- On Fashion-MNIST, longer training improves CNN-feature FID while TSTR decreases for the spatial arm (72.31% → 70.74%). Existing precision/recall and diversity measurements are consistent with reduced coverage; this is not proof of mode collapse.
- GO-BS is competitive on EMNIST but not universally strongest. The benefit of an ordering strategy appears **dataset-dependent**.
- Neither the present results nor the undertrained baselines establish SOTA image synthesis or clinical validity of generated chest X-rays.

![Fashion-MNIST fidelity and downstream utility](figures/tstr_vs_fid.webp)

*Lower CNN-feature FID is better; higher TSTR is better. Each faint point is a seed, and outlined markers are group means.*

## Block-subunit structure and the M-sensitivity study

BSTabDiff's parameter **M controls both the number of feature blocks and the latent dimensionality** (one latent per block). Without explicit block assignments, features are divided into M approximately equal contiguous chunks *after ordering*.

For 28×28 images, patch-major spatial ordering groups pixels into 49 contiguous 4×4 patches. At **M=49**, all **49 blocks exactly match one 4×4 patch**. At M=16, 32, and 64, the block boundaries differ from these patches. The diffusion-prior parameter count changes from approximately 124k at M=16 to 149k at M=64, so **capacity is a remaining confound**, even though block granularity changes more strongly.

![Block assignments for raster and spatial ordering](figures/block_assignments.webp)

*Colors indicate block identity, not pixel intensity. The M=49 spatial partition is exactly patch-aligned.*

The M-sensitivity design is **2 datasets × 2 orderings × 4 M values × 5 paired seeds = 80 configurations** at 1,500 epochs. The uploaded materials include the assignment figure and analysis scripts, **but not the completed per-run matrix or its final statistics**. Consequently, this README does **not** claim that M=49 maximizes performance.

## Compute-limited calibration

![Training time against TSTR and custom CNN-feature FID](figures/efficiency.webp)

*Training/fit time on the study's CPU environment, shown on a log scale. The U-Net point is explicitly undertrained. Fit time excludes sampling and evaluation; comparisons are descriptive, not equal-compute matched optimization studies.*

The reported MNIST BSTabDiff 1,500-epoch fit took approximately **23 seconds** on the study VM (approximately 53 seconds for the broader run), while the small U-Net training calibration took approximately **3.5 hours**. This demonstrates a substantial observed efficiency difference **for these particular configurations**, not a general theorem about tabular versus convolutional generators.

## PneumoniaMNIST: class-prevalence caveat

The real PneumoniaMNIST training data contain approximately **26% normal / 74% pneumonia** examples, while some synthetic evaluation sets were generated at **50% / 50%**. The balanced and prevalence-matched synthetic training protocols therefore answer different questions. In an initial calibration, default BSTabDiff TSTR changed from **0.829 to 0.808** when matching the real prevalence. The primary comparison table above preserves the supplied balanced-synthetic results. ROC AUC, balanced accuracy, sensitivity, and specificity are important complementary measures; no diagnostic or clinical claim is made.

## Repository contents

```text
.
├── README.md
├── docs/
│   ├── main_table.md
│   └── METHODS.md
└── figures/
    ├── mnist_4panel_spatial.webp
    ├── tabddpm_vs_bstabdiff_side_by_side.webp
    ├── efficiency.webp
    ├── tstr_vs_fid.webp
    └── block_assignments.webp
```

This is a **results and documentation release only**. No source code, model checkpoints, datasets, synthetic sample arrays, or raw experiment logs are distributed here.

## Experimental environment (brief)

The experiments were conducted on a **CPU-only Linux virtual machine** with **Python 3.12**. Study notes identify `bstabdiff==0.2.1`, `diffusers==0.43.0`, and a local PyTorch installation. Several experiment runners configured `OMP_NUM_THREADS=2`, `MKL_NUM_THREADS=2`, and `TORCH_NUM_THREADS=2`. 

The evaluated datasets are MNIST, Fashion-MNIST, EMNIST Digits, PneumoniaMNIST, and grayscale CIFAR-10. All third-party datasets and their licenses remain with their original distributors.

**Code availability:** Experiment scripts and model integrations are not being released at this stage. Figures and summary tables are intended to document preliminary findings, not enable end-to-end reproduction.

## Research integrity and scope

The figures are study artifacts provided with this release. Numerical results were transcribed from the study tables; **raw checkpoints, synthetic arrays, full run records, and source code are not included** for independent recomputation. All comparative claims should be interpreted in that context.

This is a research prototype and not a clinical image synthesis or diagnostic system.

## Citation

If you use BSTabDiff or build on these experiments, **please cite the original NeurIPS 2026 paper**:

```bibtex
@inproceedings{habib2026bstabdiff,
  title     = {BSTabDiff: Block-Subunit Diffusion Priors for High-Dimensional Tabular Data Generation},
  author    = {Habib, Al Zadid Sultan Bin and Ahamed, Md Younus and Gyawali, Prashnna Kumar and Doretto, Gianfranco and Adjeroh, Donald A.},
  booktitle = {Advances in Neural Information Processing Systems (NeurIPS)},
  year      = {2026}
}
```

**Paper:** https://openreview.net/forum?id=ciPCMXX1aj  
**Original implementation:** https://github.com/zadid6pretam/BSTabDiff

The image generation study is preliminary; a separate citation will be added if a paper or preprint becomes available.

## License

**License not yet specified.** Please select a license or usage statement for the original figures and documentation. No source code is included in this release.
