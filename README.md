# MoWalCT RTMPose Trajectory Extraction

Jupyter notebook pipeline for **MoWalCT** (*Motion and Walking Corsi Test*): estimate body pose from trial videos with **RTMPose-x**, extract the foot/ankle walking path on the Walking Corsi board, clean outliers, apply Kalman smoothing and perspective correction, and export publication-ready trajectory plots and metre-scale CSV coordinates.

**Author:** Mobina Zibandehpoor

## Features

- **Pose estimation** — RTMPose-x (`384×288`) with 12 COCO body keypoints (face/head excluded)
- **Person tracking** — keeps the target participant when multiple people appear
- **Trajectory extraction** — left/right ankle average as the walking path
- **Cleaning** — spatial filter to the test mat, start-of-path filter, outlier interpolation
- **Smoothing** — Kalman filter on the foot trajectory
- **Perspective correction** — image pixels → top-down metres (mat ≈ 3.00 × 2.40 m)
- **Outputs** — trajectory plot (PNG) + coordinates CSV (`*_m` columns in metres)

## Repository layout

```
MoWalCT-RTMPose-trajectory-extraction/
├── MoWalCT_RTMPose_trajectory_extraction.ipynb   # Main notebook (Part 1 + Part 2)
├── requirements.txt
├── LICENSE
├── README.md
└── configs/
    └── rtmpose-x_8xb256-700e_coco-384x288.py
```

## Requirements

- Python 3.10+ recommended
- GPU strongly recommended (CUDA); CPU works but is slow
- Jupyter / JupyterLab to open the notebook

```bash
pip install -r requirements.txt
```

If PyTorch is CPU-only and you have an NVIDIA GPU:

```bash
pip install torch==2.1.0+cu118 torchvision==0.16.0+cu118 --index-url https://download.pytorch.org/whl/cu118
```

On first run, model weights download automatically from OpenMMLab.

## Quick start

Open the notebook from this folder:

```bash
jupyter notebook MoWalCT_RTMPose_trajectory_extraction.ipynb
```

The notebook has two parts:


| Part       | Content                                                                            |
| ---------- | ---------------------------------------------------------------------------------- |
| **Part 1** | General settings + RTMPose-x keypoint extraction                                   |
| **Part 2** | MoWalCT-specific cleaning (board geometry, perspective correction, Kalman, export) |


1. Set `VIDEO_PATH` in Part 1 to your trial video (e.g. `../Data/P01/camera/1.mp4`).
2. Run Part 1 to write keypoints under `output/<video_name>/`.
3. Run Part 2 to produce the trajectory plot and CSV.

Results under `output/<video_name>/`:


| Path                                  | Content                                    |
| ------------------------------------- | ------------------------------------------ |
| `predictions/<video>.json`            | Per-frame body keypoints                   |
| `analysis/trajectory_plot.png`        | Publication-quality path figure            |
| `analysis/trajectory_coordinates.csv` | Raw, transformed, and smoothed coordinates |


## Trajectory pipeline stages


| Stage                      | Description                                               |
| -------------------------- | --------------------------------------------------------- |
| 1. Pose detection          | RTMPose-x body keypoints                                  |
| 2. Target person tracking  | Stable person across frames                               |
| 3. Ankle extraction        | Left/right ankles and their average                       |
| 4. Test-area filter        | Keep frames whose mean ankle is inside the mat (Square 0) |
| 5. Trajectory start filter | Begin path from the top of the mat                        |
| 6. Outlier interpolation   | Fill jumps / low confidence                               |
| 7. Kalman smoothing        | Smooth foot trajectory                                    |
| 8. Perspective correction  | Map to top-down metres                                    |
| 9. Export                  | PNG plot + CSV                                            |


## Citation

If you use this pipeline, please cite:

```bibtex
@inproceedings{zibandehpoor2026multimodal,
  title={Multimodal Classification of Sense-of-Direction in Healthy Individuals Using Trajectory and Head Motion During a Walking-Based Spatial Task},
  author={Zibandehpoor, Mobina and Delrobaei, Mehdi},
  booktitle={2026 12th International Conference on Web Research (ICWR)},
  pages={64--69},
  year={2026},
  organization={IEEE}
}

@inproceedings{zibandehpoor2024objective,
  title={Objective Assessment of Navigation Trajectory in Walking Corsi Test Using Pose Estimation Algorithms},
  author={Zibandehpoor, Mobina and Delrobaei, Mehdi},
  booktitle={2024 12th RSI International Conference on Robotics and Mechatronics (ICRoM)},
  pages={307--312},
  year={2024},
  organization={IEEE}
}
```

## License

Copyright (c) 2026 Mobina Zibandehpoor. Code is released under the MIT License (see `LICENSE`).