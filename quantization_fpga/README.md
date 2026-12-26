# INT8 Quantization & FPGA Integration (İP3)

Converts FP32 ReLU-YOLOv5n models (Model A & Model B) to **INT8** integer arithmetic, synthesizes a pipelined convolution accelerator for Zynq-7000 (`XC7Z020` class: ~53k LUT, 220 DSP), and chains it directly behind the streaming HLS CLAHE core.

## Quantitative Target
- Keep INT8 `mAP@0.5` degradation within **≤ 3.0 percentage points** of the FP32 reference.

## Checklist
- [ ] Run **Post-Training Quantization (PTQ)** to INT8 on Model A and Model B *(zero-budget milestone)*
- [ ] Measure `mAP@0.5` and `mAP@0.5:0.95` drop vs FP32 reference
- [ ] If drop exceeds **3.0 pp**, run **Quantization-Aware Training (QAT)** fine-tuning
- [ ] Synthesize pipelined INT8 convolution accelerator blocks in Vivado HLS
- [ ] Connect HLS CLAHE output stream directly to the accelerator input (single sequential hardware pipeline)
- [ ] Verify resource utilization fits Zynq-7000 (`LUT`, `BRAM`, `DSP`) and meets timing closure
- [ ] **Fallback plans (if constraints hit):** channel pruning, input downscaling (`224x224` / `192x192`), `FINN` low-bit (`W4A4`/`W2A2`) streaming architecture, or Tiny-YOLO equivalent
