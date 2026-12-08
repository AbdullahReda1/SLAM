# Prepare the sim: walls and the `scan` bridge

**Goal:** Give the lidar something to see, bring `scan` into ROS 2, and read it in RViz2. After this session you know what a laser scan is, and why odometry alone cannot build a map.

---

## 1. Simple explanation

SLAM needs two things before it can start. It needs a scan to read, and it needs shapes in that scan.

Right now your world has a box and a post. The rest is empty ground, so most lidar rays hit nothing. Also, `scan` is not bridged to ROS 2 at the moment. So we do two small changes: add walls to `myWorld.sdf`, and add `scan` back to `bridge.yaml`.

Why now? If we change the sim first and test it alone, then any SLAM error later is a SLAM problem, not a sim problem. One change at a time.

---

## 2. Concept: the laser scan

A 2D lidar sends 360 rays in a flat circle. Each ray returns one distance. ROS 2 packs all of them in one message, `sensor_msgs/msg/LaserScan`.

| Field                      | Meaning                       | Your lidar                                    |
| -------------------------- | ----------------------------- | --------------------------------------------- |
| `header.frame_id`          | Frame the scan is measured in | should be `lidar_link`                        |
| `header.stamp`             | Time of the scan (sim time)   | 10 Hz                                         |
| `angle_min`, `angle_max`   | First and last ray angle      | about -3.14159 to 3.14159 rad                 |
| `angle_increment`          | Angle step between rays       | about 1 degree (check with the command below) |
| `range_min`, `range_max`   | Valid distance limits         | 0.1 m and 10 m                                |
| `ranges`                   | One distance per ray          | 360 values                                    |

When a ray hits nothing within 10 m, the value is `inf`. This is normal. SLAM ignores these rays. This is the reason walls matter: more hits mean more shape to match.

The scan is measured in `lidar_link`. To place it in the world, TF chains `odom -> base_link -> lidar_link`. The EKF gives the first link. `robot_state_publisher` gives the second. This is why the EKF must run before SLAM can work.

### What RViz2 shows, and why

| Change                        | What you see in RViz2 (Fixed Frame `odom`)   | Reason                                             |
| ----------------------------- | -------------------------------------------- | -------------------------------------------------- |
| Walls added, scan still off   | Walls in Gazebo only. Nothing in RViz2       | No scan reaches ROS 2 yet                          |
| `scan` bridged, display on    | A ring of points that follows the robot      | Each scan is drawn at the robot pose from TF       |
| Drive with `Decay Time` > 0   | Old scans stay on screen and form wall lines | The display keeps old points for that many seconds |
| Spin fast with decay on       | Wall lines smear a little                    | Odometry has small errors. Points land a bit off   |

The last two rows are the key idea. With decay on, you are building a "map" with odometry only. It works for a short time, then it smears. SLAM fixes the smear.

---

## 3. Launch-file components (before the practical)

The launch file does not change. It already loads `bridge.yaml`, `myWorld.sdf` and `robot.rviz` by name.

| Component                                 | Status | Note                                     |
| ----------------------------------------- | ------ | ---------------------------------------- |
| `gz sim` with `myWorld.sdf`               | Keep   | The file itself changes (walls)          |
| `parameter_bridge` with `bridge.yaml`     | Keep   | The file itself changes (`scan` entry)   |
| `robot_state_publisher`, `create`         | Keep   | Same as now                              |
| spawners, `ekf_node`, teleop              | Keep   | Same as now                              |
| `rviz2` with `robot.rviz`                 | Keep   | The file changes (LaserScan display on)  |
| Anything new in the launch file           | New    | None                                     |
| Anything to drop                          | Drop   | None                                     |

---

## 4. Practical

**Step 1. Make the folder.** Run this from `/mnt/ubuntu_data/ROS2/SLAM`:

```bash
mkdir 02_walls_and_scan
cp 01_slam_big_idea/{bringup.launch.py,myWorld.sdf,robot.urdf,controllers.yaml,ekf.yaml,bridge.yaml,robot.rviz,teleop_params.yaml} 02_walls_and_scan/
cd 02_walls_and_scan
```

Reminder: `robot.urdf` reads `controllers.yaml` from its fixed path, not from this folder.

**Step 2. Add `scan` to `bridge.yaml`.** Add this entry at the end of the file. Keep the leading dash and the two-space indent:

```yaml
- ros_topic_name: "scan"
  gz_topic_name: "scan"
  ros_type_name: "sensor_msgs/msg/LaserScan"
  gz_type_name: "gz.msgs.LaserScan"
  direction: GZ_TO_ROS
```

The camera stays off.

**Step 3. Add walls to `myWorld.sdf`.** Paste this block just before the closing `</world>` tag. It makes a room of about 8 m by 6 m. One short inner wall breaks the symmetry, so the scan is not the same in every direction:

```xml
<model name="walls">
  <static>true</static>

  <link name="wall_north">
    <pose>0 3 0.25 0 0 0</pose>
    <collision name="collision"><geometry><box><size>8.1 0.1 0.5</size></box></geometry></collision>
    <visual name="visual">
      <geometry><box><size>8.1 0.1 0.5</size></box></geometry>
      <material><ambient>0.8 0.8 0.8 1</ambient><diffuse>0.8 0.8 0.8 1</diffuse></material>
    </visual>
  </link>

  <link name="wall_south">
    <pose>0 -3 0.25 0 0 0</pose>
    <collision name="collision"><geometry><box><size>8.1 0.1 0.5</size></box></geometry></collision>
    <visual name="visual">
      <geometry><box><size>8.1 0.1 0.5</size></box></geometry>
      <material><ambient>0.8 0.8 0.8 1</ambient><diffuse>0.8 0.8 0.8 1</diffuse></material>
    </visual>
  </link>

  <link name="wall_east">
    <pose>4 0 0.25 0 0 0</pose>
    <collision name="collision"><geometry><box><size>0.1 6.1 0.5</size></box></geometry></collision>
    <visual name="visual">
      <geometry><box><size>0.1 6.1 0.5</size></box></geometry>
      <material><ambient>0.8 0.8 0.8 1</ambient><diffuse>0.8 0.8 0.8 1</diffuse></material>
    </visual>
  </link>

  <link name="wall_west">
    <pose>-4 0 0.25 0 0 0</pose>
    <collision name="collision"><geometry><box><size>0.1 6.1 0.5</size></box></geometry></collision>
    <visual name="visual">
      <geometry><box><size>0.1 6.1 0.5</size></box></geometry>
      <material><ambient>0.8 0.8 0.8 1</ambient><diffuse>0.8 0.8 0.8 1</diffuse></material>
    </visual>
  </link>

  <link name="wall_inner">
    <pose>-1.5 1.5 0.25 0 0 0</pose>
    <collision name="collision"><geometry><box><size>0.1 2.4 0.5</size></box></geometry></collision>
    <visual name="visual">
      <geometry><box><size>0.1 2.4 0.5</size></box></geometry>
      <material><ambient>0.6 0.6 0.9 1</ambient><diffuse>0.6 0.6 0.9 1</diffuse></material>
    </visual>
  </link>
</model>
```

Why one model with five links? A static model costs the physics engine almost nothing. Why a `collision` too? So the robot cannot drive through the wall. Why 0.5 m high? The lidar sits at about 0.17 m high, so it hits the wall.

**Step 4. Launch and check the scan.**

```bash
ros2 launch ./bringup.launch.py
```

In a second terminal:

```bash
ros2 topic info /scan -v
ros2 topic echo /scan --once --field header.frame_id
ros2 topic echo /scan --once --field angle_increment
```

The frame must be `lidar_link`. If it is a long name with slashes, see the traps table.

**Step 5. Read it in RViz2.** In the `LaserScan` display:

1. Tick the box to turn it on.
2. Set `Topic` to `/scan`.
3. Set `Decay Time` to 5.
4. Keep `Fixed Frame` as `odom`.

Drive with teleop. First drive straight to a wall and stop. You should see a clean wall line. Then spin in place for a few turns. Watch the wall lines. They may smear a little. That smear is the odometry error that SLAM will remove.

**Step 6. Save the RViz2 config.** Press `Ctrl+S` in RViz2. It writes to the `robot.rviz` this launch loaded, in your new folder.

**Speed note.** The scan bridge costs speed (about 0.7 real time instead of 1.0). This is normal. When you do other topics, remove the `scan` entry again.

---

## 5. Common traps

| Trap                                       | Why it happens                                                | What to do                                                                                 |
| ------------------------------------------ | ------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Nothing in RViz2, topic has data           | Display is off, or Reliability does not match the publisher   | Check `ros2 topic info /scan -v`, then set the display Reliability to match                |
| RViz2 says the frame does not exist        | `header.frame_id` is a long Gazebo name, not `lidar_link`     | Check the frame command in step 4. Check `gz_frame_id` in `robot.urdf -> lidar_sensor`     |
| Gazebo errors after editing the world      | Block pasted outside `</world>`, or a missing closing tag     | Paste inside the world, before `</world>`                                                  |
| Bridge fails to start                      | YAML indent or dash is wrong                                  | Compare with the block above. No tabs                                                      |
| Sim is slow                                | The scan costs rendering time                                 | Expected. Remove `scan` when you do not need it                                            |
| Walls look right but robot passes through  | A wall has no `collision` block                               | Each wall needs `collision` and `visual`                                                   |
| `ros2 topic hz /scan` shows less than 10   | `hz` counts wall time, not sim time                           | Ignore. Think in sim time                                                                  |
| Many `inf` values in `ranges`              | Rays that hit nothing within 10 m                             | Normal. SLAM skips them                                                                    |

---
