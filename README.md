# Dead-fish-counting

**A Decoupled Vision–Language Framework for Dead Fish Counting and Loss Assessment in Aquaculture**

## Overview

Dead-fish-counting is a research project for detecting and counting visible dead fish in aquaculture water-surface images and generating structured mortality-loss assessments. The project consists of two complementary modules:

- **FMC-YOLO**, a lightweight object-detection and counting model designed for aquaculture scenes with varying fish densities, occlusion, and overlapping targets.
- **AquaticRisk-LLM**, a structured reporting framework that combines large language models with deterministic calculations, retrieval-augmented generation, and rule-based verification.

The two modules are intentionally decoupled. FMC-YOLO produces dead fish counts, which can be passed to AquaticRisk-LLM together with other scenario-specific variables, such as mean fish weight, water volume, unit price, and regional information. No joint visual–language feature training is required.

This repository provides the project structure and core experimental code. Larger datasets, model weights, complete predictions, and experimental logs will be distributed through Baidu Netdisk.

## Main Components

### 1. FMC-YOLO

FMC-YOLO is developed from the YOLO11n baseline for dead fish detection and image-level counting. Its development is intended to balance detection accuracy, computational cost, and inference efficiency.

The module includes:

- Model configuration and lightweight architectural modifications;
- Channel and spatial attention recalibration;
- Partial-convolution-based feature processing;
- Auxiliary-box corner regression for object localization;
- Training and evaluation across repeated random data splits;
- Density-stratified evaluation for sparse, moderate, and dense scenes;
- Attention-mechanism and backbone ablation experiments;
- Confidence-threshold and non-maximum-suppression analyses;
- Parameter, FLOP, network-depth, and inference-time measurements;
- Scripts for comparative experiments with other detection baselines.

The detection task is defined as **visible dead fish detection and counting within confirmed mortality events**. It should not be interpreted as a general alive-versus-dead fish classification task.

### 2. AquaticRisk-LLM

AquaticRisk-LLM converts visual counts and scenario-specific inputs into structured, auditable assessment reports. Its design separates language generation from numerical computation and rule verification.

The module includes:

- QLoRA adaptation of instruction-tuned language models;
- Deterministic calculation of dead biomass, direct loss, remediation cost, total loss, and bioload density;
- Metadata-based evidence filtering and BM25 retrieval;
- Rule-guided structured reasoning (RGSR);
- Independent verification and deterministic repair of generated reports;
- Fixed JSON output schemas with explicit numerical and evidence fields;
- Clarification, fallback, and human-review pathways for incomplete or conflicting inputs;
- Candidate-backbone comparison, component ablation, reasoning-strategy comparison, and stress testing;
- Structured evaluation of numerical fidelity, evidence quality, output status, and rule compliance.

The supported candidate backbones include Qwen3-8B, Mistral-7B-Instruct-v0.3, and Meta-Llama-3.1-8B-Instruct.

## Repository Structure

```text
Dead-fish-counting/
│
├── FMC-YOLO/
│   ├── data/
│   │   └── Data configurations, dataset indices, and related files
│   │
│   ├── runs/
│   │   └── Training, validation, testing, and ablation outputs
│   │
│   ├── auto_loss_20folds.py
│   ├── calc_yolo_baselines.py
│   ├── calculate_metrics.py
│   ├── evaluate_yolo.py
│   ├── extract_all_attention_5fold.py
│   ├── get_params_flops.py
│   ├── grid_search_nms_conf.py
│   ├── measure_inference_time.py
│   ├── run_backbone_ablation.py
│   ├── run_baselines.py
│   │
│   ├── conv.py
│   ├── tasks.py
│   ├── inject_cbam.py
│   │
│   ├── yolo11n-cbam.yaml
│   ├── yolo11n-cbam-pconv.yaml
│   ├── yolo11n-ggca.yaml
│   ├── Other model-configuration files
│   │
│   └── requirements.txt
│
└── AquaticRisk-LLM/
    ├── AquaticRisk-LLM/
    │   │
    │   ├── AquaticRisk-Challenge-Experiment/
    │   │   └── Challenge-data construction and related experiments
    │   │
    │   ├── challenge/
    │   │   └── Challenge-set inference and evaluation programs
    │   │
    │   ├── challenge_results/
    │   │   ├── predictions/
    │   │   │   └── Complete per-sample prediction files
    │   │   ├── smoke_predictions/
    │   │   │   └── Small-scale debugging outputs
    │   │   └── Other aggregated evaluation results
    │   │
    │   ├── data/
    │   │   └── SFT samples, scenario data, and data indices
    │   │
    │   ├── logs/
    │   │   └── Training, inference, and evaluation logs
    │   │
    │   ├── outputs/
    │   │   └── QLoRA adapters and checkpoint-specific outputs
    │   │
    │   ├── train_lora.py
    │   ├── evaluate_mistral_structured.py
    │   ├── evaluate_llama_structured.py
    │   ├── generate_check.py
    │   └── python_packages_freeze.txt
    │
    ├── Note.txt
    ├── README.md
    └── requirements.txt
```

## Data and Experimental Resources

The experimental resources are organized around the following datasets and materials.

### FMC-YOLO Resources

- Aquaculture water-surface images and bounding-box annotations;
- Image-level density categories and counting labels;
- Repeated random train–validation–test split indices;
- Training-only image-augmentation configurations;
- Model-configuration files and trained weights;
- Baseline-comparison and ablation results;
- Per-image predictions, counting results, and inference-time records;
- Scripts for calculating detection and counting metrics.

Only the training partition is augmented. Validation and test images are not augmented for performance reporting.

### AquaticRisk-LLM Resources

- Synthetic English SFT scenario samples;
- Training, validation, and held-out test partitions;
- A separate 300-sample synthetic challenge development set covering ten scenario families;
- Retrieval records containing price information, risk rules, and disposal documents;
- Current, expired, region-mismatched, species-mismatched, and conflicting evidence records;
- QLoRA adapters and selected checkpoints;
- Per-sample raw model outputs and post-verification reports;
- Component-ablation and reasoning-strategy results;
- Structured automatic-evaluation outputs and runtime logs.

The challenge development set is used for development-stage backbone selection, ablation, reasoning-strategy comparison, and stress testing. It should not be confused with an untouched final test partition.

## Downloading the Complete Package

Because of their size, the complete datasets, model weights, and experimental outputs will be provided through Baidu Netdisk:

- **Baidu Netdisk link**: https://pan.baidu.com/s/1XW2F_A9sGUTXiYfFzp96_A?pwd=3d3a
- **Access code**: 3d3a

The complete package is expected to contain:

1. Images, annotations, and data-split indices;
2. Core training and evaluation code;
3. Model configurations and trained weights;
4. Synthetic SFT scenarios and retrieval records;
5. QLoRA adapters and selected checkpoints;
6. Complete per-sample prediction files;
7. Ablation, robustness, and structured-evaluation results;
8. Runtime logs and environment snapshots;
9. Additional instructions for reproducing the reported experiments.

After downloading, place the files in the corresponding directories according to the included instructions. Do not overwrite the original data-split indices or mix debugging outputs with complete experimental results.

## Environment Setup

It is recommended to create separate Python environments for the two modules.

### Clone the Repository

```bash
git clone https://github.com/joho-fish21/Dead-fish-counting.git
cd Dead-fish-counting
```

### Install FMC-YOLO Dependencies

```bash
cd FMC-YOLO
pip install -r requirements.txt
```

### Install AquaticRisk-LLM Dependencies

```bash
cd AquaticRisk-LLM
pip install -r requirements.txt
```

The exact Python, PyTorch, CUDA, Transformers, PEFT, bitsandbytes, and Ultralytics versions should follow the environment files supplied with the complete package. GPU-related dependencies may require installation commands specific to the local CUDA version.

## Reproduction Workflow

### FMC-YOLO

A typical reproduction workflow is:

1. Download the images, annotations, and split indices.
2. Check the dataset paths in the relevant YAML configuration files.
3. Verify that training, validation, and test images follow the provided split indices.
4. Run the baseline or FMC-YOLO training scripts.
5. Evaluate the trained model on the corresponding test partition.
6. Run the density-stratified, ablation, threshold-sensitivity, and inference-time analyses as required.
7. Compare the generated outputs with the reference logs and aggregated results.

Training and evaluation configurations should be kept consistent when comparing different models. Inference-time measurements should also use consistent hardware, image size, batch size, and timing procedures.

### AquaticRisk-LLM

A typical reproduction workflow is:

1. Prepare the SFT samples and confirm the training, validation, and test partitions.
2. Configure the base model and QLoRA training parameters.
3. Train the adapter and select checkpoints using validation performance.
4. Prepare the challenge development samples and retrieval records.
5. Run inference using the selected adapter and decoding configuration.
6. Preserve the raw model outputs before deterministic verification and repair.
7. Run structured evaluation for numerical, evidence, status, and rule-compliance metrics.
8. Compare the complete prediction logs with the aggregated result files.

The files under `smoke_predictions` are intended for debugging and small-scale checks. Complete experimental conclusions should be based on the full prediction files under `predictions`.

## Output Files and Logs

Important experimental outputs include:

- **FMC-YOLO `runs/`**: detector checkpoints, training curves, validation results, and test outputs.
- **AquaticRisk-LLM `outputs/`**: trained adapters and checkpoint-specific results.
- **AquaticRisk-LLM `challenge_results/predictions/`**: complete per-sample prediction records.
- **AquaticRisk-LLM `logs/`**: training, inference, and evaluation logs.
- **Structured metrics files**: numerical fidelity, evidence F1, status accuracy, rule compliance, full-report agreement, and response-time summaries.

Per-sample JSONL prediction files are particularly important for recalculating means, sample standard deviations, scenario-specific results, and error cases without rerunning the models.

## Reproducibility and Data Integrity

To support reproducible experiments:

- Retain the original random-split and data-partition indices;
- Do not move samples between training, validation, and test partitions;
- Do not use augmented images for final evaluation;
- Preserve raw model outputs before RGSR verification and repair;
- Keep model-selection and final-evaluation data roles clearly separated;
- Record decoding settings, retrieval parameters, checkpoint names, and software versions;
- Do not remove anomalous samples or adjust thresholds merely to obtain more favorable results;
- Distinguish complete 300-sample prediction logs from small-scale debugging logs.

## Scope of the Results

FMC-YOLO is evaluated for visible dead fish detection and counting in the collected aquaculture scenarios. Its outputs should not be interpreted as a complete diagnosis of mortality causes or a direct measurement of the total number of dead fish throughout an entire pond.

AquaticRisk-LLM is evaluated primarily using synthetic scenarios. Its economic-loss and risk outputs are intended for methodological research and decision-support prototyping, rather than automatic settlement, definitive veterinary diagnosis, or comprehensive ecological-risk certification.

## License

Licensing terms for the following resources will be specified separately:

- Source code;
- Model configurations and weights;
- Image and annotation datasets;
- Synthetic scenario data and retrieval records;
- Experimental predictions and evaluation materials.

Until the corresponding license files are released, these materials should not be assumed to be unrestricted for redistribution or commercial use.

## Citation

If you use this repository, its datasets, or its experimental materials in academic work, please cite the associated manuscript:

&gt; *A decoupled vision–language framework with rule-guided structured reasoning for dead fish counting and loss assessment in aquaculture.*

Complete citation information will be added when the publication details are finalized.

## Issues and Feedback

If you encounter problems with environment configuration, data preparation, model loading, or result reproduction, please open an issue in this repository.

When reporting a reproduction issue, please include:

- The module and script being used;
- Your operating system and Python environment;
- The relevant package and CUDA versions;
- The model or checkpoint name;
- The complete error message;
- The corresponding configuration or data-split information, where applicable.
