# Pick the SLAM Package and Read What It Needs

**Date:** 2026-12-10  
**Workspace:** `/mnt/ubuntu_data/ROS2/SLAM/03_slam_package`  
**Status:** Completed & Verified

---

## 1. Package Installation Verification

| Check | Command | Verified Result |
| :--- | :--- | :--- |
| **APT Package** | `apt-cache policy ros-jazzy-slam-toolbox` | Installed: `2.8.5-1noble.20261105.115130` |
| **Package Prefix** | `ros2 pkg prefix slam_toolbox` | `/opt/ros/jazzy` |
| **Map Saver Check** | `ros2 pkg executables nav2_map_server` | `map_saver_cli`, `map_saver_server`, `map_server`, `costmap_filter_info_server` |

---

## 2. Verified `slam_toolbox` Executables (`ros2 pkg executables slam_toolbox`)

* `slam_toolbox async_slam_toolbox_node` *(Selected for Session 4)*
* `slam_toolbox lifelong_slam_toolbox_node`
* `slam_toolbox localization_slam_toolbox_node`
* `slam_toolbox map_and_localization_slam_toolbox_node`
* `slam_toolbox merge_maps_kinematic`

---

## 3. Package Directory Inspection (`/opt/ros/jazzy/share/slam_toolbox`)

* **`config/`:** `mapper_params_online_async.yaml`, `mapper_params_online_sync.yaml`, `mapper_params_localization.yaml`, `mapper_params_lifelong.yaml`, `mapper_params_offline.yaml`, `slam_toolbox_default.rviz`
* **`launch/`:** `online_async_launch.py`, `online_sync_launch.py`, `localization_launch.py`, `lifelong_launch.py`, `offline_launch.py`, `merge_maps_kinematic_launch.py`

---

## 4. Parameter Audit (`slam_params.yaml`)

Copied from `/opt/ros/jazzy/share/slam_toolbox/config/mapper_params_online_async.yaml` into `03_slam_package/slam_params.yaml`.

| Line | Parameter | Default Value | Action Needed for Session 4 |
| :--- | :--- | :--- | :--- |
| `13` | `odom_frame` | `odom` | Keep (matches EKF `odom_frame`) |
| `14` | `map_frame` | `map` | Keep (matches EKF `map_frame`) |
| `15` | `base_frame` | `base_footprint` | **CHANGE to `base_link`** (robot has no `base_footprint`) |
| `16` | `scan_topic` | `/scan` | Keep (matches bridged LiDAR topic) |
| `18` | `mode` | `mapping` | Keep |
| `31` | `resolution` | `0.05` | Keep (`5 cm` per grid cell) |
| `33` | `min_laser_range` | `0.0` | Keep (or set to `0.1` to match `robot.urdf`) |
| `34` | `max_laser_range` | `20.0` | Optional: set to `10.0` to match `robot.urdf` (`gpu_lidar`) |
| `52` | `do_loop_closing` | `true` | Keep |

---

## 5. Launch Arguments (`ros2 launch slam_toolbox online_async_launch.py --show-args`)

* `slam_params_file` — Full path to the ROS 2 parameters YAML file (default: `/opt/ros/jazzy/share/slam_toolbox/config/mapper_params_online_async.yaml`).
* `use_sim_time` — Use simulation/Gazebo clock (default: `'true'`).
* `autostart` — Automatically startup `slam_toolbox` lifecycle node (default: `'true'`).
* `use_lifecycle_manager` — Enable bond connection during node activation (default: `'false'`).
