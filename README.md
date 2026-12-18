# CLEAR Reproducibility

CLEAR (Cross-Modal Environment-Adaptive Recognition) links particle-level micro-Fourier transform infrared (μ-FTIR) polymer assignments to high-resolution optical masks for environmental microplastics.

CE-YOLO uses these annotations to identify candidate particles for targeted spectroscopy. Optical predictions do not independently confirm chemical identity.

This repository provides the datasets, model checkpoints, inference scripts, evaluation tools, and supporting records for independent verification of the reported results.

## 1. Download

All reproducibility materials are available in [Release v1.0.0](https://github.com/1344715988/CLEAR-Reproducibility/releases/tag/v1.0.0).

| Download | Contents | Corresponding results |
|---|---|---|
| [CLEAR_Reproducibility.zip](https://github.com/1344715988/CLEAR-Reproducibility/releases/download/v1.0.0/CLEAR_Reproducibility.zip) | Independent whole-membrane validation, representative spectra, registration audits and supporting records | Table S16 and supporting analyses |
| [CE-YOLO_Table1_full_inference_6models.zip](https://github.com/1344715988/CLEAR-Reproducibility/releases/download/v1.0.0/CE-YOLO_Table1_full_inference_6models.zip) | Six-model comparison, 18 checkpoints, test images, annotations and evaluation scripts | Table 1 |

Please download the named release attachments rather than GitHub's automatically generated source-code archives.

### SHA-256 checksums

**CLEAR_Reproducibility.zip**

`92e15b175b6f28e2f4edf87fceef3415fff24c6524eaebac4044a3258c79db0c`

**CE-YOLO_Table1_full_inference_6models.zip**

`5298af259480c3547b0d78f8b88036e1badb34d39583aab39e4b898d32b5ef97`

Extract the two archives separately. Each archive contains its own README, dependency requirements and file-integrity information.

## 2. Main experimental results — Table 1

### Included materials

- Six model configurations evaluated using three random seeds (0, 1 and 2).
- Eighteen model checkpoints.
- Eighty-one test images (640 × 640 pixels) and corresponding reference annotations.
- YOLO and COCO evaluation annotations.
- Model configurations and required custom modules.
- Archived MMDetection predictions.
- Inference, evaluation and metric aggregation scripts.
- Reference results and integrity checksums.

### Models

| Model | Seeds |
|---|---|
| Base-YOLO | 0, 1, 2 |
| EPA-only | 0, 1, 2 |
| EPA+P2 | 0, 1, 2 |
| CE-YOLO | 0, 1, 2 |
| RTMDet-Ins | 0, 1, 2 |
| Mask2Former | 0, 1, 2 |

### Evaluation metrics

- Precision (P)
- Recall (R)
- F1-score
- Mask mAP50
- Mask mAP50–95

Results are reported as the arithmetic mean ± sample standard deviation across three random seeds.

### 2.1 Environment setup

Extract `CE-YOLO_Table1_full_inference_6models.zip` and enter the `main_experiment` directory.

Use a fresh Python 3.10 environment with a CUDA-compatible GPU.

```bash
python -I -B verify.py

python -m pip install torch==2.11.0 torchvision==0.26.0 --index-url https://download.pytorch.org/whl/cu128

python -m pip install -r requirements.txt pycocotools==2.0.11
```

### 2.2 Verification using archived MMDetection predictions

```bash
python -I -B run_table1.py --mm archive --out ../table1_archive
```

This command performs fresh inference using all 12 YOLO checkpoints and recomputes the five evaluation metrics from the six archived sets of MMDetection instance-mask predictions.

The archived predictions are evaluated against the supplied reference annotations.

### 2.3 Fresh inference for all six models

To perform fresh inference using all 18 checkpoints, install the additional dependencies and execute:

```bash
python -m pip install -r requirements-mm-lite.txt

python -I -B run_table1.py --mm lite --out ../table1_fresh
```

The portable Lite implementation uses Torchvision NMS and PyTorch deformable attention in place of compiled MMCV operators.

Instructions for native MMDetection inference are also provided in the supplementary archive.

### 2.4 Inspect the evaluation results

| Output file | Description |
|---|---|
| `results/table1.csv` | Aggregated results for all six models |
| `results/per_seed.csv` | Individual checkpoint evaluation results |
| `results/comparison.json` | Comparison with the reported Table 1 values |

All metrics in the aggregated table are expressed on a 0–1 scale.

The evaluation scripts preserve the model-specific evaluation settings documented in the archive.

**Numerical reproducibility:** A local CUDA evaluation using the portable Lite implementation reproduced 28 of 30 metric entries at the published precision. The two differences were Mask2Former precision (0.42 ± 0.05 versus 0.43 ± 0.04) and F1-score (0.41 ± 0.03 versus 0.42 ± 0.03).

These differences are reported explicitly by the comparison script. Use `--strict` to require exact agreement at the reported precision.

## 3. Independent whole-membrane validation — Table S16

### Included materials

- CE-YOLO independent-validation checkpoint and network architecture.
- Custom modules and inference and evaluation scripts.
- Independent membrane optical images.
- 956 HD reference annotations.
- Anonymized dataset split identifiers.
- Archived predictions and particle-level matching records.

The independent-validation checkpoint was initialized from standard-particle pretraining and fine-tuned on environmental particles. It is separate from the Table 1 evaluation checkpoints.

### Reproduction procedure

1. Extract `CLEAR_Reproducibility.zip`.
2. Open the included `README.md` and verify the files against `SHA256SUMS.txt`.
3. Create the environment and install the pinned dependencies following the archive instructions.
4. From the extracted package root, run:

```bash
python -I -B scripts/run_membrane.py --weights models/CE-YOLO.pt --device 0 --out independent_validation_run --verify
```

### Reference results

| Metric | Reference value |
|---|---:|
| Model mask candidates | 1,734 |
| HD reference annotations | 956 |
| Spatially matched reference particles | 482 |
| Correctly classified spatial matches | 369 |
| Candidate localization recall | 50.42% |
| Polymer classification accuracy among localized particles | 76.56% |

The archive README describes the inference settings, mask-matching procedure, output files and verification criteria.

## 4. Spectral and registration supporting materials

The independent-validation archive additionally provides:

- Representative μ-FTIR spectra in CSV format.
- An index linking representative spectra to Figure S6.
- Disclosed spectral-audit records.
- LD–HD image registration audit records.
- Supporting quantitative data and methodological documentation.

The archive README distinguishes author-entered score records from direct instrument exports and describes the scope of the released audit records.

## 5. Scope and data availability

The released materials support:

- Independent evaluation of the six model configurations in Table 1.
- Per-seed and aggregated metric verification.
- Independent whole-membrane inference and evaluation.
- Inspection of representative spectra and registration audit records.

The original training and development-validation datasets, complete spectral archive and raw instrument spectra are not distributed.

The supplied checkpoints support inference-level reproduction. Reproducing the reported inference metrics does not independently verify the original training history.

For detailed environment requirements, evaluation settings, file structures and known limitations, please refer to the README.md files included in the respective archives.
