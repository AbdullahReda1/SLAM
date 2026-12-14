# Traps, Sim Time, and What Pass 2 Will Cover

**Workspace:** `/mnt/ubuntu_data/ROS2/SLAM/07_traps_and_next`  
**Date:** December 15, 2026  

---

## 1. Objective

Close Pass 1 by reproducing intentional SLAM failure modes in RViz2, benchmarking simulation real-time performance (`Test A` with scan + SLAM vs. `Test B` without scan + SLAM), verifying live reset/deserialization services, and restoring the clean workspace state.

---

## 2. Simulation Speed Benchmark (`Test A` vs. `Test B`)

### Observations on `real_time_factor` vs. Cumulative Ratio (`sim_time / real_time`)

- Instantaneous `real_time_factor` samples from `/world/myWorld/stats` fluctuate heavily per message:
  - **Test A (scan + SLAM + RViz2):** `0.29` to `0.84` (`0.324`, `0.526`, `0.287`, `0.840`, `0.779`).
  - **Test B (no scan, no SLAM):** `0.43` to `1.31` (`1.309`, `0.458`, `0.425`).
- Computing the cumulative average since launch (`sim_time / real_time`) gives a stable comparison across runs:

| Setup | Cumulative Reading 1 (`sim / real`) | Cumulative Reading 2 (`sim / real`) | Average RTF |
| :--- | :---: | :---: | :---: |
| **A: scan + SLAM + RViz2** | `21.772 s / 38.463 s = 0.57` | `154.831 s / 202.963 s = 0.76` | **~0.57 – 0.76** |
| **B: no scan, no SLAM** | `59.267 s / 107.175 s = 0.55` | `71.935 s / 121.053 s = 0.59` | **~0.55 – 0.59** |

- **Finding:** Both setups run at nearly the same real-time factor (~`0.55–0.57` in the controlled window). Removing `gpu_lidar` and `slam_toolbox` did not noticeably speed up the simulation, showing that Gazebo and RViz2 3D rendering—not SLAM—are the primary compute bottleneck on this machine.

---

## 3. Intentional Failure Mode Tests (RViz2 Visual Results)

1. **`hitting_the_wall` (Wheel Slip Against East Wall):**
   - Driving into the east wall caused the wheels to slip while odometry continued advancing, placing the robot model ~`0.3 m` outside the drawn wall.
   - Because the LiDAR scan profile barely changed while pressed against the flat wall, SLAM could not correct the longitudinal slip.
2. **`after_hitting_the_wall` (Persistent Pose & Map Distortion):**
   - After backing away, red `/scan` rays sat ~`0.2 m` offset from the black west and north walls, confirming that bad matches remain locked in the pose graph unless cleared.
3. **`After_high_speed` (Fast Rotation & Recovery):**
   - Rapid spinning smeared/doubled wall lines; slowing down allowed scan matching to re-align the live `/scan` rays back onto the walls, though the pose graph was shortened.
4. **`hitting_the_blue_box` (Dynamic Obstacle Ghosting):**
   - Pushing the dynamic `blue_box` left black obstacle artifacts at its original position and broken black fragments along its new location because SLAM assumes a static environment.
5. **Occluded Top-Left Region:**
   - The dark gray block in the top-left corner is expected unexplored (`-1` unknown) space blocked from the LiDAR's line of sight by the inner wall (`x = -1.5`).

---

## 4. Verified `slam_toolbox` Services & Restoration

- **Command:** `ros2 service list | grep slam`
- **Key Services Confirmed:**
  - `/slam_toolbox/reset` — Clears the live pose graph and map without restarting Gazebo.
  - `/slam_toolbox/deserialize_map` — Loads a saved `.posegraph` + `.data` map (for Pass 2 localization/continued mapping).
  - `/slam_toolbox/manual_loop_closure` — Triggers manual loop-closure optimization.
  - `/slam_toolbox/pause_new_measurements` — Pauses scan ingestion.
  - `/slam_toolbox/serialize_map` & `/slam_toolbox/save_map` — Saves SLAM state and occupancy map.
- **Restoration:** Re-enabled the `scan` entry in `bridge.yaml` and restored `actions=[rviz_node, slam_node]` inside the `6.0 s` `TimerAction` in `bringup.launch.py`.

---
