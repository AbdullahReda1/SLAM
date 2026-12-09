# `slam_toolbox` Internals & TF2 Timing

*(Contains extra technical details from Session 3 not included in `info_3.md`)*

---

## 1. Why `base_footprint` Fails on Your Robot

* **`slam_toolbox` TF Chain:** Requires a valid transform chain `odom -> base_frame -> lidar_link` to project `/scan` rays onto the map.
* **Your Robot's Tree:** Your `robot.urdf` and `ekf.yaml` use `base_link` (`odom -> base_link`), and `base_footprint` does not exist.
* **Failure Mode:** Leaving `base_frame: base_footprint` causes TF2 lookup failures on every incoming scan, silently dropping all LiDAR data. Changing line 15 of `slam_params.yaml` to `base_link` resolves the chain.

---

## 2. How TF2 Fills the Gap Between 10 Hz LiDAR and 30 Hz EKF

* **Independent Clocks:** `/scan` arrives at `10 Hz` (`0.10 s`), while the EKF publishes `odom -> base_link` at `30 Hz` (`0.033 s`). Their timestamps rarely align to the exact millisecond.
* **TF2 Interpolation:** TF2 buffers recent transforms (~10 seconds) and interpolates between the two surrounding EKF poses (linear interpolation for position, SLERP for rotation).
* **Quick Example:**
  * EKF publishes `x = 1.0 m` at `t = 10.100 s` and `x = 2.0 m` at `t = 10.133 s`.
  * Scan arrives at `t = 10.120 s` (60% of the way between the two timestamps).
  * TF2 calculates `x = 1.6 m` so the scan lands at the exact right position.

---

## 3. Compiled `slam_toolbox` Executables (`ros2 pkg executables slam_toolbox`)

| Executable | Purpose |
| :--- | :--- |
| `async_slam_toolbox_node` | Builds a map in real time, dropping old scans if the CPU falls behind (best for slow sims). |
| `sync_slam_toolbox_node` | Processes every scan in strict order without skipping (best for rosbag playback or fast CPUs). |
| `localization_slam_toolbox_node` | Localizes the robot on an already saved map without modifying it. |
| `map_and_localization_slam_toolbox_node` | Combines mapping and localization modes in one node. |
| `lifelong_slam_toolbox_node` | Continuously updates an existing map over time as the environment changes. |
| `merge_maps_kinematic` | Utility node to manually align and stitch two saved maps together. |

---

## 4. Exploring Apt-Installed ROS 2 Packages in Root (`/opt/ros/jazzy`)

* **Shared Assets (`config/`, `launch/`, `srv/`):** `/opt/ros/jazzy/share/slam_toolbox`
* **Compiled C++ Binaries:** `/opt/ros/jazzy/lib/slam_toolbox`
* **Rule:** Never edit files inside `/opt/ros/jazzy` with `sudo`; always copy templates to your workspace first.

---

## 5. Additional Parameter & Launch Findings from Your System

* **`slam_params.yaml` (`max_laser_range`):** Defaults to `20.0` m, whereas your `robot.urdf` `gpu_lidar` max range is `10.0` m.
* **`online_async_launch.py` Arguments:**
  * `slam_params_file`: Path to your custom YAML config.
  * `use_sim_time`: Defaults to `'true'`.
  * `autostart`: Defaults to `'true'` (automatically transitions the lifecycle node to `active`).
  * `use_lifecycle_manager`: Defaults to `'false'` (set to `'true'` only when Nav2's `lifecycle_manager` manages the node).
