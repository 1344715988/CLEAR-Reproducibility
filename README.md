# CLEAR Reproducibility

CLEAR (Cross-Modal Environment-Adaptive Recognition) links particle-level micro-Fourier transform infrared (μ-FTIR) polymer assignments to high-resolution optical masks for environmental microplastics.

CE-YOLO uses these annotations to identify candidate particles for targeted spectroscopy. Optical predictions do not independently confirm chemical identity.

This repository provides the datasets, model checkpoints, inference scripts, evaluation tools, and supporting records for independent verification of the reported results.

## 1. Download

All reproducibility materials are available in [Release v1.0.0](https://github.com/1344715988/CLEAR-Reproducibility/releases/tag/v1.0.0).

| Download | Contents | Corresponding results |
|---|---|---|
| [CLEAR_Reproducibility.zip](https://github.com/1344715988/CLEAR-Reproducibility/releases/download/v1.0.0/CLEAR_Reproducibility.zip) | Particle localization and polymer classification, representative μ-FTIR spectra, spectral audits and LD–HD registration records | Table S16 protocol and supporting analyses |
| [CE-YOLO_Table1_full_inference_6models.zip](https://github.com/1344715988/CLEAR-Reproducibility/releases/download/v1.0.0/CE-YOLO_Table1_full_inference_6models.zip) | Six-model comparison, 18 checkpoints, test images, annotations and evaluation scripts | Table 1 |

Please download the named release attachments rather than GitHub's automatically generated source-code archives.

### SHA-256 checksums

**CLEAR_Reproducibility.zip**

`504b9f2b0641c366827d0287d60895fcd6213de7cdfc181147a4e2b618c17041`

**CE-YOLO_Table1_full_inference_6models.zip**

`5298af259480c3547b0d78f8b88036e1badb34d39583aab39e4b898d32b5ef97`

Extract the two archives separately. Use a separate Python 3.10 environment for each archive and keep both environments outside the extracted directories. Run `verify.py` from the corresponding package root before inference. Choose a new output directory outside the package for each run.

## 2. Main experimental results — Table 1

### Included materials

- Six model configurations evaluated using three random seeds (0, 1 and 2).
- Eighteen model checkpoints.
- 81 test images (640 × 640 pixels each) with 606 annotated particles.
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

If you have already run Section 2.2, extract a fresh copy of the archive and enter its `main_experiment/` directory. Runtime cache files from a previous run can cause the integrity check to fail. With the environment from Section 2.1 active, run:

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

## 3. Validation of particle localization and polymer classification (Table S16 protocol)

### Validation data

The validation set comprises 416 optical image tiles (640 × 640 pixels each) covering 200.87 mm², with 842 unique high-resolution (HD) reference particles. Some Table 1 test images originate from the same sample. The validation set excludes tiles that overlap known Table 1 test regions.

The archive includes the paired images and segmentation labels, the HD reference masks and particle tables, anonymized split identifiers, and a list of excluded windows. The CE-YOLO checkpoint used for this evaluation was pretrained on standard particles and fine-tuned on environmental particles. It is separate from the Table 1 checkpoints.

### 3.1 Environment setup and inference

Extract `CLEAR_Reproducibility.zip` and enter `CLEAR_Reproducibility/`. With a separate Python 3.10 environment active and a CUDA-compatible GPU, run:

```bash
python -I -B verify.py
python -m pip install torch==2.11.0 torchvision==0.26.0 --index-url https://download.pytorch.org/whl/cu128
python -m pip install -r requirements.txt
python -I -B scripts/run_membrane.py --weights models/CE-YOLO.pt --device 0 --out ../independent_validation_run --verify
```

### 3.2 Scoring and reference results

The script maps predictions to the original image coordinates and removes duplicate detections across overlapping tiles. It matches predicted and reference masks one to one in descending order of intersection over union (IoU), using a minimum IoU of 0.50. Polymer labels are compared only after spatial matching.

| Metric | Reference value |
|---|---:|
| Model mask candidates | 1,568 |
| Unique HD reference particles | 842 |
| Spatially matched reference particles | 431 |
| Correctly classified spatial matches | 333 |
| Candidate localization recall | 51.19% (431/842) |
| Polymer classification accuracy among localized particles | 77.26% (333/431) |

The two percentages have different denominators. Localization recall uses all reference particles. Classification accuracy uses only the spatially matched particles.

### 3.3 Inspect the results

The output directory contains `results.json`, `candidates.csv`, `candidate_polygons.json`, `matches.csv`, `timings.json` and `tile_timings.csv`. Compare them with the archived records in `expected_results/`. The `--verify` option checks the new counts against `expected_results/table_s16_target.json`.

## 4. Spectral and registration records

The `CLEAR_Reproducibility.zip` archive includes:

- `representative_spectra/` — ten μ-FTIR spectra and an index identifying the seven spectra shown in Figure S6.
- `spectral_audit/` — spectral match scores for 5,843 environmental segmentation instances, review and exclusion records, and counts for Tables S18 and S24.
- `registration_audit/` — checkpoint data, frozen transforms and scripts for Text S8 and Table S22.

To regenerate the registration audit tables, run the following commands from a **separate copy** of `CLEAR_Reproducibility/`. The scripts write results into `registration_audit/`.

```bash
python -B registration_audit/build_tables.py
python -B registration_audit/registration_sensitivity.py
```

To run the separate LD–HD registration example, use the environment from Section 3.1:

```bash
python -I -B scripts/registration_qc.py --out ../registration_qc.json
```

This example checks landmark alignment. It does not generate the Table S22 results. The archive README distinguishes compiled spectral scores from direct instrument exports and describes the scope of each audit.

## 5. Scope and data availability

The released materials support:

- Independent evaluation of the six model configurations in Table 1.
- Per-seed and aggregated metric verification.
- Particle localization and polymer classification using the Table S16 protocol.
- Inspection of representative spectra and registration audit records.

The original training and development-validation datasets, complete spectral archive and raw instrument spectra are not distributed.

The supplied checkpoints support inference-level reproduction. Reproducing the reported inference metrics does not independently verify the original training history.

For detailed environment requirements, evaluation settings, file structures and known limitations, please refer to the README.md files included in the respective archives.
