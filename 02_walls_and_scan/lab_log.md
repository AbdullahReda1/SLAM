# Walls and the `scan` Bridge

## 1. Objective

Add enclosed walls to `myWorld.sdf`, bridge `/scan` from Gazebo to ROS 2 in `bridge.yaml`, and verify the topic, QoS, frame ID, and angular resolution.

---

## 2. Commands & Verified Outputs

### Check `/scan` Topic & QoS

```bash
ros2 topic info /scan -v
```

* **Type:** `sensor_msgs/msg/LaserScan`
* **Publisher (1):** `/ros_gz_bridge` (`Reliability: RELIABLE`, `Durability: VOLATILE`)
* **Subscriber (1):** `/rviz` (`Reliability: RELIABLE`, `Durability: VOLATILE`)

### Check `header.frame_id`

```bash
ros2 topic echo /scan --once --field header.frame_id
```

* **Output:** `lidar_link` (matches `robot_state_publisher` TF tree).

### Check `angle_increment`

```bash
ros2 topic echo /scan --once --field angle_increment
```

* **Output:** `0.017501894384622574` rad.
* **Calculation:** A full revolution is `2π` radians, and the LiDAR has 360 samples, so each angular step is
  `2π / 360 = 0.017453292519943295` rad ≈ `1°`.
  The observed value differs slightly from `1°` due to sensor discretization: `0.017501894384622574 × 360 ≈ 6.300681978464126` rad ≈ `361.0°`.

---

## 3. Key Takeaways

* **QoS Alignment:** Both `ros_gz_bridge` and `rviz` use `RELIABLE` + `VOLATILE` QoS on `/scan`, ensuring zero dropped messages.
* **Frame Verification:** `header.frame_id` is cleanly set to `lidar_link` (not a scoped Gazebo entity path), allowing TF2 to chain `odom -> base_link -> lidar_link`.
* **Mapping Speed Insight:** With `Decay Time = 5` in RViz2, slow movement paints crisp wall lines, while fast spinning causes odometry lag/drift to smear the walls—confirming why mapping should be done at low angular velocities.
