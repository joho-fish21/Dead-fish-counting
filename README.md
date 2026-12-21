# A Decoupled Vision–Language Framework with Rule-Guided Structured Reasoning for Dead Fish Counting and Loss Assessment in Aquaculture

Official implementation, synthetic challenge benchmark, split indices, and evaluation scripts for the manuscript submitted to *Computers and Electronics in Agriculture*:

> **A decoupled vision–language framework with rule-guided structured reasoning for dead fish counting and loss assessment in aquaculture**  
> Jihao Wang, Xiaochan Wang*, Yinyan Shi, Lei Wang, Bo Jia, Yanxin Wang, Jian Jia, Xiaolei Zhang  
> College of Engineering, Nanjing Agricultural University, Nanjing 210031, China

---

## Overview

This repository provides a reproducible algorithmic and software-workflow validation of a decoupled vision–language pipeline for acute aquaculture mortality events:

1. **FMC-YOLO (Visual Perception):** Lightweight dead fish detector built on YOLO11n with backbone `C3k2-PConv`, `CBAM` recalibration (replacing `C2PSA`), and `Inner-MPDIoU` regression loss, achieving **96.67% mAP@0.5** and **56.67% mAP@0.5:0.95** across five within-event splits while reducing depth from 182 to 148 layers and pure forward latency by 32.2% (**5.84 ms/image**; **7.27 ms/image** end-to-end).
2. **Deterministic Accounting & End-to-End Error Propagation:** Standardized middleware linearly propagating real FMC-YOLO counts to dead biomass, direct market loss, scenario remediation cost, and normalized bioload index ($\eta = B / (V\rho)$), paired with density-stratified out-of-sample 90% count-interval calibration (**11.89% overall relative loss error**, **6.32% moderate**, **88.92% reference-loss coverage**).
3. **AquaticRisk-LLM & RGSR (Audit & Canonicalization):** QLoRA-adapted instruction models (Mistral-7B-Instruct-v0.3, Qwen3-8B, Meta-Llama-3.1-8B-Instruct) paired with two-stage metadata-filtered BM25 retrieval and **Rule-Guided Structured Reasoning (RGSR)**—implemented as LLM-assisted drafting with independent deterministic post-generation audit and canonicalization ($R = R_{\text{det}}$).

---

## Repository Structure

```text
Dead-fish-counting/
├── vision/
│   ├── configs/
│   │   ├── fmc_yolo.yaml              # FMC-YOLO architecture definition (148 layers)
│   │   └── ggca_module.py             # Custom GGCA attention module (Supplementary Section S2)
│   ├── splits/
│   │   ├── test_samples_and_density.csv
│   │   ├── image_metrics_all_groups.csv
│   │   └── dense_paired_image_metrics.csv
│   └── train_fmc_yolo.py              # Scratch training (seed=0, 150 epochs, Albumentations 1.4.18)
├── llm_rgsr/
│   ├── aquatic_challenge.py           # Deterministic middleware, BM25 retriever, and RGSR audit/canonicalization
│   ├── train_lora.py                  # 4-bit NF4 QLoRA SFT script (completion-only loss)
│   ├── run_model.py                   # Inference & evaluation runner (standard / CoT / RGSR)
│   ├── generate_challenge_data.py     # Programmatic generator for 300-case challenge set & 2,670-doc corpus
│   └── data/
│       ├── aquatic_risk_1500.jsonl    # 1,500-sample event-level SFT dataset (1,200/150/150)
│       ├── challenge_300.jsonl        # 300-sample independent diagnostic challenge benchmark
│       └── retrieval_corpus_2670.jsonl
├── e2e_validation/
│   ├── e2e_90imgs_audit.csv           # Stratified 90 real test images (Split 1: 30/30/30)
│   ├── e2e_batch4_data.jsonl          # 4 aggregated inspection batch events
│   ├── e2e_batch4_corpus.jsonl        # Corresponding scenario retrieval corpus
│   └── e2e_batch4_template_rgsr.jsonl # Verified end-to-end deterministic outputs
├── logs/                              # Pre-repair & post-repair JSONL audit logs and blinded expert ratings
├── requirements_vision.txt
├── requirements_llm.txt
└── LICENSE
