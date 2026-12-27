# SSL_3D_OccupancyMAE

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `representation.feature_embedding` |
| Learning paradigm (method) | self_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI object LiDAR scans (16384 points) |
| Verdict | **pass** - converged, above the random-weight reference |
| Metric | linear probe point mIoU (background, vehicle, pedestrian, cyclist) = **0.3047** (reference: chance / trivial baseline = 0.2745) |
| Training loss, first 10 % → last 10 % | 0.20682 → 0.11354 |
| Compute | 0.368 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

Occupancy-MAE (Min et al. 2023): range-aware random masking (90 / 70 / 50 % at 0-20 / 20-35 / > 35 m), 3D occupancy prediction with a balanced binary loss; class IoU [0.941, 0.196, 0.082, 0.0]; 12000 steps, batch 8, 3000 scans; peak VRAM 4.0 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/ptssl_scene.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/ptssl_scene.py --model occupancy_mae
python - <<'EOF'
import json; print(json.load(open("runs/pt4s_occupancy_mae/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
