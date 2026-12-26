# Benchmarks & 4-Way Ablation Matrix (İP4)

Central log for experimental measurements comparing accuracy, latency, throughput, power consumption, energy efficiency, and FPGA resource usage at `256x256`.

## Planned Measurements
- **Accuracy:** `mAP@0.5`, `mAP@0.5:0.95`, `Pedestrian AP` (ExDark 20% test & BDD100K night val)
- **Performance:** End-to-end `FPS` (**≥ 8 FPS** target) and per-frame latency (`ms`)
- **Power / Efficiency:** Board power (`W`) via external USB power meter, `FPS/W`
- **Hardware Cost:** `LUT`, `BRAM`, `DSP` utilization and CLAHE speedup vs ARM Cortex-A9 OpenCV (incl. DMA, **≥ 3×** target)

## Results Table (To Be Populated)

| Config | Preprocessing | Platform & Precision | Model | ExDark mAP@0.5 | BDD100K mAP@0.5 | mAP@0.5:0.95 | Ped. AP | FPS | Latency (ms) | Power (W) | FPS/W |
| :--- | :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1 — Raw SW Baseline** | None | ARM Cortex-A9 (FP32) | Model A | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |
| **2 — Enhanced SW** | OpenCV CLAHE | ARM Cortex-A9 (FP32) | Model B | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |
| **3 — Raw HW** | None | FPGA HLS (INT8) | Model A | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |
| **4 — Integrated Pipeline** | HLS CLAHE | FPGA HLS (INT8) | Model B | TBD | TBD | TBD | TBD | TBD | TBD | TBD | TBD |

## FPGA Utilization & CLAHE Fidelity

| Metric | Target | Measured |
| :--- | :---: | :---: |
| CLAHE Speedup vs ARM OpenCV (incl. DMA) | ≥ 3.0× | TBD |
| HLS CLAHE vs OpenCV PSNR / SSIM | Report | TBD |
| INT8 mAP@0.5 Drop vs FP32 | ≤ 3.0 pp | TBD |
| LUT / BRAM / DSP Utilization | Fit XC7Z020 | TBD |

> Store raw CSV logs and plot generation scripts in this folder as experiments complete.
