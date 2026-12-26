# Datasets (İP1 — Data Preparation)

Raw images and annotations are excluded from version control via `.gitignore`. Place downloaded datasets locally under `data/raw/` and generated YOLO-format splits under `data/processed/`.

## Source Datasets
1. **ExDark (Exclusively Dark)** — Loh & Chan (2019)
   - Split: **80% train / 20% test**
   - Classes mapped via [`../configs/class_mapping.yaml`](../configs/class_mapping.yaml):
     - `Car`, `Bus`, `Motorbike`, `Bicycle` → `vehicle` (`0`)
     - `People` → `pedestrian` (`1`)
2. **BDD100K (Night Validation Subset)** — Yu et al. (2020)
   - Role: Public evaluation set (official test labels are closed)
   - Filter: `timeofday == "night"`
   - Classes mapped via [`../configs/class_mapping.yaml`](../configs/class_mapping.yaml):
     - `car`, `bus`, `truck`, `motorcycle`, `bicycle` → `vehicle` (`0`)
     - `pedestrian`, `rider` → `pedestrian` (`1`)

## Checklist
- [ ] Download ExDark and BDD100K validation images/labels into `data/raw/`
- [ ] Filter target classes and convert annotations to normalized YOLO format (`256x256` input pipeline)
- [ ] Generate deterministic 80/20 ExDark train/test split
- [ ] Pre-compute software CLAHE (Y-channel in YCbCr) copies for Model B training & cross-evaluation
- [ ] Verify label counts, class balance, and bounding-box integrity
