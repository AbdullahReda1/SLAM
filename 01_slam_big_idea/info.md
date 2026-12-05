
# The big idea of SLAM and `map -> odom`

**Goal:** Understand what SLAM does, why it adds only `map -> odom` on top of your EKF, and see that rule with your own robot using one test.

---

## 1. Simple explanation

SLAM means *Simultaneous Localization And Mapping*. The robot builds a map and finds itself in that map at the same time.

Why at the same time? To place the robot, you need a map. To build the map, you need to know where the robot is. Each one needs the other. SLAM solves both together, step by step.

Your EKF already gives a smooth pose, but it drifts. Wheels slip. Small errors add up. The lidar can fix this. It sees walls. If the robot sees the same wall again, SLAM knows how far the odometry is off, and it corrects the error.

The key point: SLAM does **not** replace your EKF. It sits on top of it and adds one TF link, `map -> odom`.

---

## 2. Concept: how SLAM uses your robot

SLAM needs two inputs and gives two outputs.

| Direction | What            | Where it comes from / goes to                                   |
| --------- | --------------- | --------------------------------------------------------------- |
| In        | Laser scan      | `scan` topic (from the lidar, 10 Hz)                            |
| In        | Motion guess    | TF `odom -> base_link` (from your EKF)                          |
| In        | Sensor position | TF `base_link -> lidar_link` (from `robot_state_publisher`)     |
| Out       | The map         | A topic with an occupancy grid (we check the name in session 4) |
| Out       | The correction  | TF `map -> odom`                                                |

The EKF gives a first guess of how the robot moved. SLAM then adjusts this guess by matching the new scan to the map. This step is called **scan matching**. It tries small shifts and turns of the scan, and keeps the one that fits the map best.

### Why `map -> odom` and not `map -> base_link`?

TF is a tree. Each frame has only one parent. `base_link` already has a parent: `odom` (from the EKF). So SLAM cannot publish `map -> base_link`.

Instead, SLAM finds where the robot is in the map, then subtracts the EKF motion:

```text
T(map->odom) = T(map->base_link) * inverse( T(odom->base_link) )
```

The result is the *correction*. The tree becomes:

```text
map
 └── odom                 <- SLAM publishes this (jumps when it corrects)
      └── base_link       <- EKF publishes this (always smooth)
           ├── imu_link
           ├── lidar_link
           ├── camera_link -> camera_optical_frame
           ├── wheels
           └── caster
```

The reason for this split: a controller needs smooth motion, but a map needs the truth. Two frames give you both.

| Frame    | Behavior                         | Good for             | Published by |
| -------- | -------------------------------- | -------------------- | ------------ |
| `odom`   | Smooth, but drifts slowly        | Control, short moves | EKF          |
| `map`    | No long-term drift, but can jump | Long goals, the map  | SLAM         |

When SLAM fixes an error, the *robot does not jump*. The `odom` frame moves under it. This is exactly what you saw with the static test in the last chat.

### Why your world needs walls

Scan matching needs features. Your lidar range is 10 m. In your world there are only a box and a post. For most of the scan, the lidar sees nothing. Nothing to match means no correction. In session 2 we add walls.

### Sim time

Your computer runs Gazebo at 0.5 to 1.0 real time. This is fine. SLAM uses message time stamps, not wall time. All nodes run with `use_sim_time: true`, so scan and TF stay in the same time. Think in sim time.

---

## 3. Launch-file components (before the practical)

This session changes nothing in the launch file.

| Component                                                 | Status | Note                                                    |
| --------------------------------------------------------- | ------ | ------------------------------------------------------- |
| `gz sim`, bridge, `robot_state_publisher`, `create`       | Keep   | Same as now                                             |
| `controller_manager` spawners                             | Keep   | Same as now                                             |
| `ekf_node` (`ekf_filter_node`)                            | Keep   | Still owns `odom -> base_link`                          |
| `rviz2`, teleop                                           | Keep   | Same as now                                             |
| `static_transform_publisher`                              | New    | Run **by hand** in a terminal, only for this test       |
| Anything for SLAM                                         | New    | Not yet. Starts in session 3 and 4                      |
| Anything to drop                                          | Drop   | None                                                    |

---

## 4. Practical: see `map -> odom` shift the world

The idea: pretend to be SLAM. Publish a fixed `map -> odom` by hand, then check that the math works.

**Terminal 1.** Start your normal bringup launch (the one with the EKF).

**Terminal 2.** Look at what the EKF publishes:

```bash
ros2 run tf2_ros tf2_echo odom base_link
```

Leave it running and note the `x` value.

**Terminal 3.** Publish a fake correction. It says: `odom` sits 1 m ahead of `map` on the x axis.

```bash
ros2 run tf2_ros static_transform_publisher --x 1 --y 0 --z 0 --roll 0 --pitch 0 --yaw 0 --frame-id map --child-frame-id odom
```

**Terminal 4.** Ask for the robot pose in `map`:

```bash
ros2 run tf2_ros tf2_echo map base_link
```

The `x` here should be exactly the `odom base_link` x plus 1. The reason: no rotation, so the two transforms just add.

**RViz2.** Change `Fixed Frame` from `odom` to `map`. The whole scene moves 1 m. Now drive with teleop. The robot still moves smoothly. Only the frame under it was shifted.

**Optional, draw the tree.** Not sure the `-o` option exists in your version. Check first:

```bash
ros2 run tf2_tools view_frames --help
```

If `-o` is listed, use it to name the output, for example `-o frames_s1`.

**Clean up.** Stop Terminal 3 with Ctrl+C, then restart the whole launch. Read the trap table below to see why.

---

## 5. Common traps

| Trap                                            | Why it happens                                                 | What to do                                            |
| ----------------------------------------------- | -------------------------------------------------------------- | ----------------------------------------------------- |
| Two nodes publish `map -> odom`                 | The static test is still running when SLAM starts              | Stop the test and restart the launch                  |
| Static test seems to stay after Ctrl+C          | Nodes that already listened keep the old value in their buffer | Restart the launch to clear it                        |
| `map` frame missing in RViz2 Fixed Frame list   | Nothing publishes `map` yet                                    | Run the static test, or wait for SLAM                 |
| SLAM publishes `odom -> base_link` too          | Wrong settings in a SLAM package                               | We check this in session 4. One publisher per TF link |
| Trusting `ros2 topic info /tf --verbose`        | It lists nodes that *could* publish, not who really does       | Use `tf2_echo` or `view_frames` instead               |
| Expecting the robot to jump when SLAM corrects  | Confusing `odom` and `map`                                     | The `odom` frame moves. The robot stays smooth        |

---
