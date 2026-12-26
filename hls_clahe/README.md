# Vivado HLS CLAHE Core (İP2)

> **Zero-Budget Milestone (Design & Synthesis):** C-Simulation and C-Synthesis run in the free academic edition of AMD Vivado / Vitis HLS without physical FPGA hardware.

Pixel-streaming hardware accelerator for **CLAHE (Contrast Limited Adaptive Histogram Equalization)** operating strictly on the **Y (luminance)** channel in YCbCr space to avoid color distortion.

## Target Design
- `RGB → YCbCr` fixed-point conversion
- Tile-based regional histogram computation (at least one frame of latency expected due to tile accumulation — measure explicitly)
- Contrast clipping & redistribution
- Bilinear interpolation across neighboring tiles
- `YCbCr → RGB` conversion and AXI4-Stream interface

## Checklist
- [ ] Implement reference OpenCV CLAHE baseline (for PSNR/SSIM and ARM Cortex-A9 timing comparison)
- [ ] Write streaming C++ HLS implementation of RGB→YCbCr → Y-channel CLAHE → YCbCr→RGB
- [ ] Run HLS C-Simulation and verify output fidelity against OpenCV CLAHE (`PSNR`, `SSIM`)
- [ ] Run HLS C-Synthesis targeting Zynq-7000 (`XC7Z020` class) and log `LUT`, `BRAM`, `DSP`, and cycle latency
- [ ] Export RTL/IP block and verify AXI4-Stream compatibility
- [ ] Once hardware is available: benchmark on-board ARM Cortex-A9 OpenCV vs HLS CLAHE (incl. DMA transfer) targeting **≥ 3× speedup**
