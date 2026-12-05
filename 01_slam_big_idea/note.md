# Notes (Not in `info_1.md`)

This file captures the additional math, exact observations, and empirical findings discovered during Session 1 that are not written in `info_1.md`.

---

## 1. Full Derivation & 2D Matrix Math Behind `map -> odom`

`info_1.md` states the formula $T_{\text{map} \to \text{odom}} = T_{\text{map} \to \text{base\_link}} \cdot T_{\text{odom} \to \text{base\_link}}^{-1}$ without showing why it works or how rotation affects it.

### Derivation from the TF2 Chain

1. TF2 chains transforms in order:
   $$T_{\text{map} \to \text{base\_link}} = T_{\text{map} \to \text{odom}} \cdot T_{\text{odom} \to \text{base\_link}}$$
2. Multiply both sides on the right by $T_{\text{odom} \to \text{base\_link}}^{-1}$ to isolate $T_{\text{map} \to \text{odom}}$:
   $$T_{\text{map} \to \text{odom}} = T_{\text{map} \to \text{base\_link}} \cdot T_{\text{odom} \to \text{base\_link}}^{-1}$$

### Why You Cannot Simply Subtract `(x, y)` in 2D

For a 2D homogeneous transform $T = \begin{bmatrix} R & p \\ 0 & 1 \end{bmatrix}$, the inverse is:
$$T^{-1} = \begin{bmatrix} R^T & -R^T p \\ 0 & 1 \end{bmatrix}$$
Because of the $-R^T p$ term, any yaw drift in `odom -> base_link` rotates the translation vector before subtraction.

### Concrete 2D Numerical Example

* **True SLAM pose (`map -> base_link`):** $x = 2.0\text{ m},\ y = 1.0\text{ m},\ \theta = 90^\circ$
* **Drifted EKF pose (`odom -> base_link`):** $x = 1.8\text{ m},\ y = 0.9\text{ m},\ \theta = 80^\circ$
* **Resulting correction (`map -> odom`):** $x = 0.384\text{ m},\ y = -0.199\text{ m},\ \theta = 10^\circ$

---

## 2. Empirical CLI & TF2 Findings from the Session 1 Lab

### A. Static Transform Publisher Flag Syntax

* `static_transform_publisher` does not require specifying zeroed arguments (`--y 0 --z 0 --roll 0 --pitch 0 --yaw 0`). Running with only the non-zero offset works identically:

```bash
ros2 run tf2_ros static_transform_publisher --x 1 --frame-id map --child-frame-id odom
```

### B. `view_frames` CLI Behavior in ROS 2 Jazzy

* Confirmed via `ros2 run tf2_tools view_frames --help` that `-o` (`--output`) is supported in Jazzy and outputs a `.pdf` file directly (e.g., `-o frames_s1` generates `frames_s1.pdf`).
* **Static vs. Dynamic Transform Rates in `view_frames`:**
  * Static transforms (`map -> odom`, `caster_wheel_link`, `imu_link`, `lidar_link`) are published on `/tf_static` (Transient Local) and report `rate: 10000.000`, `most_recent_transform: 0.000000`, and `buffer_length: 0.000`.
  * Dynamic transforms report actual sim-time rates: `odom -> base_link` at `30.311 Hz` (from `ekf_filter_node`) and continuous wheel joints at `19.897 Hz`.

### C. TF2 Startup Buffer Delay

* Both `tf2_echo odom base_link` and `tf2_echo map base_link` initially print `Invalid frame ID "..." passed to canTransform argument target_frame - frame does not exist` for ~1–2 seconds until the TF buffer receives its first transform messages.
