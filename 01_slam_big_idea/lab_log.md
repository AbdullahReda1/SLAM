# `map -> odom` Transform & TF Tree Verification

## 1. Objective

Verify how a `map -> odom` transform shifts the robot's pose in the `map` frame without altering the continuous `odom -> base_link` odometry published by the EKF (`ekf_filter_node`), and confirm a single broadcaster per TF link.

---

## 2. Commands Executed & Observations

### A. Check `odom -> base_link` (from EKF)

```bash
ros2 run tf2_ros tf2_echo odom base_link
```

* **Initial state:** Waited briefly until `ekf_filter_node` came online and started publishing `odom -> base_link`.
* **Observed values (`t = 104.13 s`):**
  * **Translation:** `[0.474, 0.113, 0.000]` m
  * **Yaw:** `0.466 rad` (`26.712 deg`)

---

### B. Publish Static `map -> odom` Transform

```bash
ros2 run tf2_ros static_transform_publisher --x 1 --frame-id map --child-frame-id odom
```

* **Effect:** Broadcasts a static offset of `x = +1.0 m` (`y = 0, z = 0`, zero rotation) from `map` to `odom`.

---

### C. Check `map -> base_link` (Combined Chain)

```bash
ros2 run tf2_ros tf2_echo map base_link
```

* **Observed values at `t = 429.40 s` (before further driving):**
  * **Translation:** `[1.474, 0.113, 0.000]` m (`0.474 + 1.000 = 1.474 m` on x, `0.113 m` on y)
  * **Yaw:** `0.941 rad` (`53.917 deg`, after additional rotation between `t = 104.13 s` and `t = 429.40 s`)
* **Continued driving (`t = 429.40 s` to `t = 433.83 s`):**
  * Pose updated smoothly up to `[1.597, 0.594, 0.000]` m and `81.857 deg`.

---

### D. Export TF Tree Diagram

```bash
ros2 run tf2_tools view_frames -o frames_s1
```

* **Output file:** `frames_s1.pdf`
* **Verified TF Tree & Rates:**

| Child Frame | Parent Frame | Rate (Hz) | Source / Node |
| :--- | :--- | :--- | :--- |
| `odom` | `map` | Static (`10000.0`) | `static_transform_publisher` |
| `base_link` | `odom` | `30.311` | `ekf_filter_node` |
| `left_wheel_link` | `base_link` | `19.897` | `robot_state_publisher` (`joint_states`) |
| `right_wheel_link` | `base_link` | `19.897` | `robot_state_publisher` (`joint_states`) |
| `caster_wheel_link` | `base_link` | Static (`10000.0`) | `robot_state_publisher` |
| `imu_link` | `base_link` | Static (`10000.0`) | `robot_state_publisher` |
| `lidar_link` | `base_link` | Static (`10000.0`) | `robot_state_publisher` |

---

## 3. Key Takeaways

1. **Exact Math Confirmation:** With zero rotation in `map -> odom`, `x` in `map` (`1.474 m`) equaled `x` in `odom` (`0.474 m`) plus the `1.000 m` static offset.
2. **Smooth Motion Preserved:** Driving the robot while `map` was the active reference frame produced smooth trajectory updates (`1.474 -> 1.597 m`), confirming that `map -> odom` shifts the reference frame underneath `odom` rather than disrupting local control.
3. **Clean TF Tree:** `view_frames` confirmed a single parent-child chain (`map -> odom -> base_link -> sensors/wheels`) with no duplicate TF broadcasters.
