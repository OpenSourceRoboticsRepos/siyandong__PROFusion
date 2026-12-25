# CLAUDE.md

## What it is
PROFusion (ICRA 2026, arXiv 2509.24236): dense RGB-D reconstruction with single-frame tracking. A DUSt3R-style network
regresses the metric relative pose of consecutive frames; a randomized optimization on the GPU refines it against the
TSDF volume. No bundle adjustment, no loop closure.

## Build and run
- Upstream: conda + OpenCV 4.12 with CUDA from source (`assets/install_from_source.md`), `bash build.sh`,
  `python run_profusion.py configs/data_config/<x>.yaml [controller.yaml]`.
- Docker: see the header of `Dockerfile`. `docker/demo/fetch_data.py <data> [--tum]` gets weights and sequences.
- Other runs: append `python docker/demo/run_demo.py --sequences fr1_desk --modes full pr ro --runs 1` to `docker run`.

## Architecture
- `run_profusion.py`: loads all frames, regresses all relative poses first, then optimizes and fuses frame by frame.
  The data loader is chosen by a substring of `data_root` (`femtobolt`, `fastcamo`, `eth3d`).
- `data_loader/`: frames in mm (`depth / depth_ratio`); network input is 224x224 around the principal point.
- `pose_regression/`: network; weights from Hugging Face `siyan824/profusion_pr` (a local folder of that name wins).
- `randomized_optimization/`: C++/CUDA (`pose_estimation.cpp` search loop, `cuda/pose_estimation.cu` particle scoring,
  `cuda/surface_reconstruction.cu` TSDF update), pybind11 module `optimization_fusion`; `cam_pose_templates/` holds the
  pre-sampled particles, so the search has no run-time randomness.
- Output: `camera_poses.txt` (`index tx ty tz qx qy qz qw`, metres, relative to frame 0) and `scene_points.ply`.

## Docker section
- Two stages: CUDA 12.4 builder, plain Ubuntu 22.04 runtime. `CUDA_ARCH` sets the architecture for OpenCV, curope and
  `CMakeLists.txt` (changed only inside the image).
- `docker/demo/run_demo.py` calls the authors' script unchanged and compares the ATE with Tables III and IV;
  `evaluate.py` is the metric; `run_ro_only.py` is the ablation without the network.
  One run per sequence by default (`RUNS=3`); the exit code covers complete trajectories and `camera_shake_2` (`STRICT=1`: all criteria).
