# FPGA-Accelerated Digital Night Vision & Real-Time Object Detection

![Status](https://img.shields.io/badge/Status-Proposal_Under_Evaluation_%C2%B7_Starting_After_Finals-blue?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Zynq--7000_SoC_FPGA-0071C5?style=flat-square)
![Stack](https://img.shields.io/badge/Stack-PyTorch_%C2%B7_Vivado_HLS_%C2%B7_INT8-EE4C2C?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

An undergraduate research project combining a pixel-streaming **Vivado HLS CLAHE** (Contrast Limited Adaptive Histogram Equalization) preprocessing core with an **INT8-quantized ReLU-YOLOv5n** object detector in a single hardware-accelerated pipeline on a **Zynq-7000 SoC FPGA**.

> **Note:** Submitted to the **TÜBİTAK 2209-A** undergraduate research program (**currently under evaluation**). Implementation starts after final exams, beginning with the zero-budget software/simulation milestones (`İP1`–`İP2`). All benchmark tables currently mark unmeasured metrics as `TBD`.

---

## Overview & Research Question

Object detection in night and low-light environments suffers from weak contrast and high sensor noise. Running classical image enhancement and deep neural detectors sequentially on embedded CPUs introduces latency and power bottlenecks.

**Core Research Question:**  
*How does integrating a streaming HLS CLAHE hardware block with an INT8-quantized YOLOv5n detector in a single Zynq-7000 SoC pipeline affect low-light vehicle and pedestrian detection accuracy (`mAP@0.5`, `mAP@0.5:0.95`), and what is the exact hardware cost in latency, power consumption, and FPGA resource utilization compared to an ARM Cortex-A9 CPU baseline?*

To eliminate **train-test distribution mismatch**, both raw-image (**Model A**) and CLAHE-enhanced (**Model B**) models are trained independently using hardware-friendly **ReLU** activations (replacing SiLU). Even if CLAHE yields neutral or limited `mAP` gains in certain regimes, those findings will be reported objectively alongside the measured hardware trade-offs.

---

## System Pipeline

```mermaid
flowchart LR
    A["RGB Frame (256x256)"] --> B["RGB to YCbCr"]
    B --> C["HLS CLAHE (Y-Channel)"]
    C --> D["YCbCr to RGB"]
    D --> E["INT8 ReLU-YOLOv5n Accelerator"]
    E --> F["Vehicle / Pedestrian Detections"]
```

---

## Target Engineering Benchmarks

| Target | Metric | Goal |
| :--- | :--- | :--- |
| **Hardware Acceleration** | HLS CLAHE speedup vs ARM Cortex-A9 OpenCV (incl. DMA) | **≥ 3×** *(+ PSNR / SSIM)* |
| **Quantization Fidelity** | INT8 `mAP@0.5` drop vs FP32 reference | **≤ 3.0 pp** |
| **End-to-End Throughput** | Integrated pipeline speed at `256×256` | **≥ 8 FPS** *(+ ms, W, FPS/W, LUT/BRAM/DSP)* |

---

## Experimental Design — 4-Way Ablation Matrix (Planned)

| Config | Preprocessing | Compute Platform & Precision | Model | mAP@0.5 | mAP@0.5:0.95 | Ped. AP | FPS | Latency (ms) | Power (W) | FPS/W |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1 — Raw SW Baseline** | None | ARM Cortex-A9 (`FP32`) | Model A | TBD | TBD | TBD | TBD | TBD | TBD | TBD |
| **2 — Enhanced SW** | OpenCV CLAHE | ARM Cortex-A9 (`FP32`) | Model B | TBD | TBD | TBD | TBD | TBD | TBD | TBD |
| **3 — Raw HW** | None | FPGA HLS (`INT8`) | Model A | TBD | TBD | TBD | TBD | TBD | TBD | TBD |
| **4 — Integrated Pipeline** | HLS CLAHE | FPGA HLS (`INT8`) | Model B | TBD | TBD | TBD | TBD | TBD | TBD | TBD |

Evaluation runs on **ExDark** (20% held-out test split) and the public **BDD100K night validation subset** mapped to two unified classes: `vehicle` and `pedestrian`. See [`configs/class_mapping.yaml`](configs/class_mapping.yaml).

---

## Roadmap & Zero-Budget Pre-Hardware Milestones

Parts of the project run with **zero hardware budget** (free Colab/Kaggle GPU + free academic Vivado/Vitis HLS) while awaiting evaluation results and board availability.

- **İP1 — Data & FP32 Baselines** *(Zero-budget · Months 1–3)*
  - [ ] Curate ExDark (80/20 split) and BDD100K night val subsets (`vehicle`, `pedestrian`)
  - [ ] Replace `SiLU` with `ReLU` in YOLOv5n (`256×256`)
  - [ ] Train **Model A** (raw) and **Model B** (CLAHE) and log FP32 ablation baselines
- **İP2 — Vivado HLS CLAHE Core** *(Zero-budget C-Sim/C-Synth · Months 2–4)*
  - [ ] Implement streaming RGB→YCbCr → Y-channel CLAHE → YCbCr→RGB in C++/HLS
  - [ ] Verify C-Sim output fidelity (`PSNR` / `SSIM`) against OpenCV CLAHE
  - [ ] Run C-Synth for `XC7Z020` class (`LUT`, `BRAM`, `DSP`, latency)
  - [ ] Benchmark on-board ARM Cortex-A9 OpenCV vs HLS CLAHE (incl. DMA, `≥ 3×` target)
- **İP3 — INT8 Quantization & FPGA Integration** *(PTQ/QAT zero-budget · Months 4–7)*
  - [ ] Quantize Model A & Model B to INT8 via PTQ (run QAT if drop `> 3.0 pp`)
  - [ ] Synthesize pipelined INT8 convolution accelerator and stream HLS CLAHE directly into it
- **İP4 — System Benchmarking & Publication** *(Months 7–9)*
  - [ ] Run full 4-way ablation matrix (`mAP`, `FPS`, `ms`, external USB power meter `W`, `FPS/W`, `LUT/BRAM/DSP`)
  - [ ] Release open-source code/reproducibility scripts and draft conference paper (e.g., SIU)

---

## Risk Mitigation & Engineering Fallbacks

- **Quantization Accuracy Drop:** Escalate from PTQ to Quantization-Aware Training (QAT) if `mAP@0.5` loss exceeds `3.0 pp`.
- **FPGA Resource / Timing Constraints:** Channel pruning, gradual input scaling (`224×224` / `192×192`), or fallback to low-bit (`W4A4`/`W2A2`) streaming via `FINN`.
- **HLS Operator Compatibility:** Simplify unsupported YOLOv5n layers into standard conv/pool blocks or migrate to a verified Tiny-YOLO baseline.
- **Data Scarcity in Low Light:** Expand ExDark training data with BDD100K night scenes and brightness/noise augmentations.

---

## Scope

- **In Scope:** Visible-spectrum optical cameras in night/low-light scenes detecting `vehicle` and `pedestrian` classes.
- **Out of Scope:** Infrared/thermal imaging and adverse weather conditions (fog, heavy rain).

---

## Repository Structure

```text
fpga-lowlight-nightvision-yolo/
├── configs/
│   └── class_mapping.yaml      # Unified class mappings, resolution, activation & targets
├── data/
│   └── README.md               # ExDark & BDD100K preparation guide (datasets gitignored)
├── training/
│   └── README.md               # İP1: ReLU-YOLOv5n Model A / Model B training checklist
├── hls_clahe/
│   └── README.md               # İP2: Streaming Vivado HLS CLAHE core checklist
├── quantization_fpga/
│   └── README.md               # İP3: INT8 PTQ/QAT & Zynq-7000 integration checklist
├── benchmarks/
│   └── README.md               # İP4: 4-way ablation matrix & utilization log template
├── .gitignore
├── LICENSE
└── README.md
```

---

## Key References

1. Zuiderveld, K. (1994). *Contrast limited adaptive histogram equalization.* Graphics Gems IV, 474–485.
2. Redmon, J. et al. (2016). *You only look once: Unified, real-time object detection.* CVPR.
3. Jacob, B. et al. (2018). *Quantization and training of neural networks for efficient integer-arithmetic-only inference.* CVPR.
4. Krishnamoorthi, R. (2018). *Quantizing deep convolutional networks for efficient inference: A whitepaper.* arXiv:1806.08342.
5. Loh, Y. P., & Chan, C. S. (2019). *Getting to know low-light images with the Exclusively Dark dataset.* CVIU.
6. Yu, F. et al. (2020). *BDD100K: A diverse driving dataset for heterogeneous multitask learning.* CVPR.
7. Kryjak, T. et al. (2022). *Real-time CLAHE algorithm implementation in SoC FPGA device for 4K UHD video stream.* Electronics, 11(14), 2248.
8. Li, C. et al. (2023). *Edge real-time object detection and DPU-based hardware implementation for optical remote sensing images.* Remote Sensing, 15(16), 3975.
9. Wu, X. et al. (2024). *Low-light enhancement effect on classification and detection: An empirical study.* arXiv:2409.14461.
