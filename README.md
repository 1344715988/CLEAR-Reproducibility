# CLEAR reproducibility

CLEAR (Cross-Modal Environment-Adaptive Recognition) links particle-level micro–Fourier transform infrared (μ-FTIR) polymer assignments to high-resolution optical masks for environmental microplastics. CE-YOLO uses these annotations to propose candidate particles for targeted spectroscopy. The optical predictions do not confirm chemical identity.

## Download

Download [CLEAR_Reproducibility.zip](https://github.com/1344715988/CLEAR-Reproducibility/releases/download/v1.0.0/CLEAR_Reproducibility.zip) from [Release v1.0.0](https://github.com/1344715988/CLEAR-Reproducibility/releases/tag/v1.0.0). Use the named release attachment, not GitHub's automatically generated source-code archive.

SHA-256: `98416e4a4abf99b68b3b278fc0b183ba376caa4b5cb606f2a4fd4a0fd3707489`

## What is included

- The CE-YOLO independent-validation checkpoint and architecture, the custom modules, and inference and evaluation scripts. This checkpoint was initialized from standard-particle pretraining and fine-tuned on environmental particles.
- The independent membrane's optical images, 956 HD reference annotations, anonymized split identifiers, and archived predictions and matches.
- Ten representative μ-FTIR spectra in CSV format, the disclosed spectral-audit tables, the LD–HD registration audit, the label-sensitivity summaries, and the HD-contour ECD data for Figure 6D.

The original training and development-validation datasets, the full spectral archive, and raw instrument spectra are not distributed. The archive README distinguishes author-entered score records from independent instrument exports and describes the limitations of the training-label comparisons.

## Reproduce independent validation

1. Extract the release attachment and open the included `README.md`. Verify the files against `SHA256SUMS.txt`.
2. Follow the archive instructions to create an environment and install the pinned dependencies. Exact agreement was verified with the CUDA configuration documented in the archive.
3. From the extracted package root with that environment active, run:

   ```sh
   python -I -B scripts/run_membrane.py --weights models/CE-YOLO.pt --device 0 --out independent_validation_run --verify
   ```

The archived Table S16 results are 1,734 candidates, 956 references, 482 spatial matches and 369 correctly classified matches. The candidate localization recall is 50.42%; polymer classification accuracy among localized particles is 76.56%. The archive README describes matching, output files and the documented registration checks.
