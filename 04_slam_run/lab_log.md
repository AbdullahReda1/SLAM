# Lab Log (`04_slam_run`)

## 1. Configuration Verification (`slam_params.yaml`)

Verified that `base_frame` was updated to `base_link` and confirmed active settings:

```yaml
odom_frame: odom
map_frame: map
base_frame: base_link
scan_topic: /scan
mode: mapping
enable_interactive_mode: true
```

---

## 2. Node, Topics & Services Inspection

* **Active Node:** `/slam_toolbox`
* **Map Topics:**
  * `/map` (`nav_msgs/msg/OccupancyGrid`)
  * `/map_metadata`
  * `/map_updates`
* **SLAM Visualization & Event Topics:**
  * `/slam_toolbox/feedback`
  * `/slam_toolbox/graph_visualization`
  * `/slam_toolbox/scan_visualization`
  * `/slam_toolbox/transition_event`
  * `/slam_toolbox/update`
* **Key Services:** `/slam_toolbox/save_map`, `/slam_toolbox/serialize_map`, `/slam_toolbox/manual_loop_closure`, `/slam_toolbox/pause_new_measurements`, `/slam_toolbox/reset`
* **Actions:** None

---

## 3. QoS Profile Check (`/map`)

* **Publisher (`/slam_toolbox`):** `Reliability: RELIABLE`, `Durability: TRANSIENT_LOCAL`
* **Subscriber (`/rviz`):** `Reliability: RELIABLE`, `Durability: TRANSIENT_LOCAL` (updated from `Volatile` to match publisher so late RViz2 connections receive cached maps).
* **Subscriber (`/slam_toolbox` internal):** `Reliability: RELIABLE`, `Durability: VOLATILE`

---

## 4. TF Tree & Broadcast Rates (`view_frames -o frames_s4`)

Confirmed single publisher per dynamic TF link with `map` as the new root:

| Child Frame | Parent Frame | Rate (Hz) | Type |
| :--- | :--- | :--- | :--- |
| `odom` | `map` | `10.370` | Dynamic (`slam_toolbox`) |
| `base_link` | `odom` | `30.435` | Dynamic (`ekf_filter_node`) |
| `left_wheel_link` | `base_link` | `19.533` | Dynamic (`joint_state_broadcaster`) |
| `right_wheel_link` | `base_link` | `19.533` | Dynamic (`joint_state_broadcaster`) |
| `lidar_link` | `base_link` | `10000.000` | Static (`robot_state_publisher`) |
| `imu_link` | `base_link` | `10000.000` | Static (`robot_state_publisher`) |
| `caster_wheel_link` | `base_link` | `10000.000` | Static (`robot_state_publisher`) |

---

## 5. Drift Correction Tracking (`tf2_echo map odom`)

Tracked how `slam_toolbox` updated `map -> odom` over simulation time while driving:

| Sim Time (s) | Translation `[x, y, z]` (m) | Yaw (deg) | Observation |
| :--- | :--- | :--- | :--- |
| `651.1` – `656.4` | `[0.000, -0.000, 0.000]` | `0.000°` | Initial identity transform before motion thresholds (`0.5 m` / `0.5 rad`) were crossed. |
| `656.8` – `659.7` | `[0.009, -0.007, 0.000]` | `-0.200°` | First scan-matching correction applied (`~1.1 cm`, `-0.2°`). |
| `660.1` – `663.8` | `[0.019, -0.007, 0.000]` | `-0.200°` | X-axis drift correction stepped to `+1.9 cm`. |
| `664.1` – `672.7` | `[0.009, -0.007, 0.000]` | `-0.200°` | Adjusted back to `+0.9 cm`. |
| `673.0` – `674.5` | `[-0.011, 0.003, 0.000]` | `-0.200°` | Reversed direction; correction shifted to `[-1.1 cm, +0.3 cm]`. |
| `674.8` – `678.1` | `[-0.011, -0.007, 0.000]` | `-0.200°` | Y-axis correction adjusted to `-0.7 cm`. |
| `678.4` – `679.8` | `[-0.022, -0.038, 0.000]` | `-0.000°` | Correction grew to `[-2.2 cm, -3.8 cm]`, yaw realigned to `0.0°`. |
| `680.1` – `681.7` | `[-0.032, -0.038, 0.000]` | `0.000°` | X-axis correction stepped to `-3.2 cm`. |
| `683.7` – `686.7` | `[-0.031, -0.036, 0.000]` | `-0.200°` | Fine adjustment to `[-3.1 cm, -3.6 cm]`, `-0.2°`. |
| `688.7` – `690.3` | `[0.048, -0.045, 0.000]` | `0.000°` | Scan match shifted X offset to `+4.8 cm`. |
| `690.6` – `697.5` | `[0.138, -0.043, 0.000]` | `-0.200°` | Cumulative X drift correction reached `+13.8 cm`. |
| `697.8` – `700.8` | `[0.108, 0.057, 0.000]` | `-0.200°` | Settled at `[+10.8 cm, +5.7 cm]` (`~12.2 cm` total offset). |

---
