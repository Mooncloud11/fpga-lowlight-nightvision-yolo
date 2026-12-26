# Training — FP32 Baselines (İP1)

> **Zero-Budget Milestone:** Runs entirely on a free GPU (e.g., Google Colab / Kaggle) before any FPGA hardware is acquired.

To avoid **train-test distribution mismatch**, two independent FP32 YOLOv5n baselines are trained with hardware-friendly **ReLU** activations (replacing SiLU):

- **Model A (Raw):** Trained on unprocessed low-light images.
- **Model B (CLAHE):** Trained / fine-tuned on software CLAHE-enhanced images (Y-channel in YCbCr space).

## Checklist
- [ ] Replace `SiLU` activations with `ReLU` across the YOLOv5n architecture definition
- [ ] Configure `256x256` input resolution and 2 output classes (`vehicle`, `pedestrian`)
- [ ] Train **Model A** (raw) and save best checkpoint + training curves
- [ ] Train **Model B** (CLAHE-enhanced) and save best checkpoint + training curves
- [ ] Evaluate both models on ExDark test (20%) and BDD100K night val (`mAP@0.5`, `mAP@0.5:0.95`, Pedestrian AP)
- [ ] Export ONNX/PyTorch artifacts for INT8 quantization (`quantization_fpga/`)
- [ ] Log baseline numbers into `benchmarks/README.md`
