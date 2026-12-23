# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

CFEAR-Teach-and-Repeat (ICRA 2026, arXiv 2603.06501): localization with one spinning radar and nothing else. A teach pass
builds a pose graph of oriented surface points (CFEAR odometry, optionally with the loop closures of TBV SLAM); a repeat
pass registers every scan jointly to the nearest map keyframes and to the last live keyframes. ROS 2 Jazzy, C++17, Ceres.
The programs read the Boreas PNG images directly; ROS is only used for parameters and for publishing to RViz.

## Packages

- `cfear_radarodometry/`: preprocessing (`radar_driver.cpp` with azimuth encoder and range resolution, `radar_filters.cpp`
  with k-strongest and the -0.31 m range offset, `utils.cpp` with motion and Doppler compensation), registration
  (`n_scan_normal.cpp`), odometry and keyframes (`odometrykeyframefuser.cpp`), data readers (`data_io.cpp`).
- `coral_alignment_quality/` (package `alignment_checker`): alignment classifier, calls scikit-learn through pybind11.
- `place_recognition_radar/`: Scan Context for radar.
- `tbv_slam/`: `tbv_slam_online` (teach pass), `topometric_localization` (repeat pass), configs, scripts, Docker.
- `radar_kitti_benchmark/` (package `kitti-odom-eval`): KITTI odometry metrics in Python.

## Build and run

`tbv_slam/docker/Dockerfile` only installs dependencies; the workspace is mounted at `/colcon_ws` and the data at
`/rosbags`. In the container: `colcon build ... -GNinja`, then `tbv_slam/script/boreas/run_mapping.sh [sequence]` and
`run_localization.sh [sequence]`, then the two pyboreas commands of the README.

- Graphs: `/rosbags/TBV_Eval/boreas/graphs/<sequence>/{simple_graph.sgh,full_graph.pgh}` (without/with loop closure).
- Results in Boreas format: `/rosbags/boreas_results/{odometry,localization}/<sequence>.txt`.
- `config/boreas_localization.yaml`: `localization_window_size` is the paper's s_m (map frames, 5), `submap_scan_size` is
  s_l (live frames, 3). `range_res` is overridden for Boreas by the date of the scan.
- Both programs need `applanix/radar_poses.csv`: the reader stops when the poses end, and localization takes its first pose
  from it. The Boreas test sequences do not publish this file.

## Docker demo (replication)

`docker/Dockerfile.demo` is self-contained (dependencies with pinned Python packages + built workspace) and
`docker/demo/run_demo.sh` runs both passes and the evaluation with the unmodified scripts; `check_localization.py` compares
the RMSE with fixed limits. `docker/demo/fetch_boreas.py` downloads the 3.0 GB of data. CPU only.
