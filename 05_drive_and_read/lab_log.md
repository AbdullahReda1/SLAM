# Drive, Read the Map, and Compare with Gazebo Truth

**Workspace:** `/mnt/ubuntu_data/ROS2/SLAM/05_drive_and_read`  
**Date:** December 13, 2026  

---

## 1. Objective

Drive a closed loop around the simulation room, inspect the live occupancy grid and pose graph (`MarkerArray`) in RViz2, and verify SLAM accuracy numerically against Gazebo ground truth and EKF-only odometry.

---

## 2. Ground Truth & Map Dimensions Check

### Initial State (Before Driving)

- **Gazebo Truth Start Pose (`/world/myWorld/pose/info`):**
  - `x`: `-1.39e-08 m` (~`0.000 m`)
  - `y`: `-3.96e-10 m` (~`0.000 m`)
  - `z`: `0.070 m`
  - `orientation (xyzw)`: `[0.000, 0.000, 0.000, 1.000]` (`yaw = 0.00°`)
- **Initial `/map` Metadata (`ros2 topic echo /map --once --field info`):**
  - `resolution`: `0.05 m/cell`
  - `width`: `158` cells (`7.90 m`)
  - `height`: `119` cells (`5.95 m`)
  - `origin`: `x = -3.961 m`, `y = -2.963 m`

### Final Map Dimensions (After Driving)

- **Final `/map` Metadata:**
  - `resolution`: `0.05 m/cell`
  - `width`: `159` cells (`7.95 m`)
  - `height`: `119` cells (`5.95 m`)
  - `origin`: `x = -3.979 m`, `y = -2.983 m`

---

## 3. Pose Accuracy Comparison (At Stop Point)

| Source | Command / Topic | x (m) | y (m) | yaw (deg) | Position Error vs. Truth |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Gazebo truth** | `gz topic -e -t /world/myWorld/pose/info -n 1` | `-2.026` | `1.218` | `92.60°` | — |
| **EKF only (`odom -> base_link`)** | `ros2 run tf2_ros tf2_echo odom base_link` | `-2.018` | `1.225` | `92.36°` | `Δx = +8 mm`, `Δy = +7 mm` |
| **SLAM (`map -> base_link`)** | `ros2 run tf2_ros tf2_echo map base_link` | `-2.023` | `1.215` | `92.76°` | `Δx = +3 mm`, `Δy = -3 mm` |

---

## 4. Visual Observations in RViz2

- **Pose Graph (`/slam_toolbox/graph_visualization`):**
  - **Red spheres:** Accepted keyframe scan nodes placed every `0.5 m` or `0.5 rad`.
  - **Sequential blue lines:** Odometry links connecting consecutive keyframes.
  - **Diagonal / triangular blue cross-links:** Loop-closure constraints formed at the center path crossing ("bowtie" triangles) and near the bottom-left start/return area.
- **Occupancy Grid (`/map`):**
  - Cleanly mapped the outer perimeter walls (~`8 m × 6 m`), the inner partition wall (`x = -1.5`), the rectangular obstacle (`2, 1`), and the cylindrical post (`1.2, -1`) with no double walls.

---

## 5. Key Takeaways

1. Because the robot spawns at `(0, 0, 0)` in Gazebo and `slam_toolbox` initializes the `map` frame at the robot's starting pose, `map -> base_link` can be compared directly against Gazebo world coordinates.
2. SLAM (`map -> base_link`) reduced positional drift from ~`10.6 mm` (EKF-only) down to ~`4.2 mm` relative to Gazebo ground truth.
3. Loop closures are visually identifiable in `/slam_toolbox/graph_visualization` as extra blue edges forming triangles/shortcuts across non-consecutive red nodes.
