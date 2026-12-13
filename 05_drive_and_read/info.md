# Drive, read the map, and compare with Gazebo truth

**Goal:** Drive a planned path, read the map in RViz2 (what each display shows), and check how close `map -> base_link` is to the true pose from Gazebo. No new packages. No new launch parts.

---

## 1. Simple explanation

SLAM is running. Now we learn to *read* what it gives us. The map is a grid of cells. Each cell is free, occupied, or unknown. The robot pose in the map is `map -> odom` combined with `odom -> base_link`.

How do we know if SLAM is right? Gazebo knows the true pose. We compare three numbers: the truth, the EKF-only pose, and the SLAM pose. The reason: a map can look nice and still be wrong. A number check is better than a look.

---

## 2. Concept: reading the map

### The grid

| Item              | Meaning                                                          | How to see it                               |
|-------------------|------------------------------------------------------------------|---------------------------------------------|
| `resolution`      | Size of one cell in meters (your config: 0.05)                   | `ros2 topic echo /map --once --field info`  |
| `width`, `height` | Number of cells in x and y                                       | same command                                |
| `origin`          | Pose of cell (0,0) in `map`                                      | same command                                |
| `data`            | One number per cell: -1 unknown, 0 free, up to 100 occupied      | RViz2 Map display                           |

Cells = meters divided by resolution. Your room is about 8 m wide, so expect about 160 cells in x, plus some margin. The map grows as the robot sees more.

### Where the map origin is

SLAM puts the `map` origin at the robot start pose. Your robot spawns at x 0, y 0, yaw 0 in Gazebo. So the `map` frame and the Gazebo world frame are the same, as long as you do not restart SLAM later. This is why we can compare directly with the truth.

### What each RViz2 display shows (Fixed Frame `map`)

| Display                                  | What it shows                                    | Behavior to expect                                         |
|------------------------------------------|--------------------------------------------------|------------------------------------------------------------|
| `Map` on `/map`                          | The grid                                         | Updates in steps (every 5 s in your config), not smoothly  |
| `LaserScan` on `/scan`                   | The newest scan only (Decay Time 0)              | Moves smoothly with the robot. Lines up with map walls     |
| `TF`                                     | Frames `map`, `odom`, `base_link`, ...           | `odom` shifts a little when SLAM corrects                  |
| `RobotModel`                             | The robot at `map -> base_link`                  | Smooth                                                     |
| `Odometry` on `/diff_dr..ontroller/odom` | Raw wheel odometry arrows                        | Drifts away from the walls over time                       |
| `Odometry` on `/odometry/filtered`       | EKF arrows                                       | Smooth, small drift                                        |
| `MarkerArray`on`/sla...box/graph_v..tion`| The pose graph: accepted scans and links         |A new node after one accepted scan.A loop closure add a link|

The two `Odometry` displays draw in `odom` and RViz2 moves them into `map` with the TF. So the gap between their arrows and the true path is the gap SLAM corrects.

I am not sure exactly how the graph markers look. Check what you see, and tell me.

### A first look at loop closure

When the robot comes back to a place it saw before, SLAM can find a match with old scans. It adds a link in the graph and may shift the map. Your config has `do_loop_closing: true`. We go deep in pass 2.

### Why the map updates in steps

SLAM adds a scan only after 0.5 m of travel or 0.5 rad of turn. Then the map is published every 5 s. So after you stop, wait 5 s before you judge the map.

---

## 3. Launch-file components (before the practical)

Nothing changes in the launch file.

| Component                                | Status | Note                                                    |
|------------------------------------------|--------|---------------------------------------------------------|
| All parts of `bringup.launch.py`         | Keep   | Timer holds `rviz_node` and `slam_node`                 |
| `online_async_launch.py` copy            | Keep   | Same as session 4                                       |
| New launch parts                         | New    | None                                                    |
| Anything to drop                         | Drop   | None                                                    |

---

## 4. Practical

**Step 1. Make the folder.** From `/mnt/ubuntu_data/ROS2/SLAM`:

```bash
mkdir 05_drive_and_read
cp 04_slam_run/{bringup.launch.py,online_async_launch.py,myWorld.sdf,robot.urdf,controllers.yaml,ekf.yaml,bridge.yaml,robot.rviz,teleop_params.yaml,slam_params.yaml} 05_drive_and_read/
cd 05_drive_and_read
```

Change the `controllers.yaml` path in `robot.urdf`, as you always do. Then launch:

```bash
ros2 launch ./bringup.launch.py
```

**Step 2. Add the graph display in RViz2.** Add display type `MarkerArray`, topic `/slam_toolbox/graph_visualization`. Save with `Ctrl+S`.

**Step 3. Read the true start pose from Gazebo.** This uses the `gz` tool, not a bridge:

```bash
gz topic -e -t /world/myWorld/pose/info -n 1 | grep -A 12 'name: "myrobot"'
```

It should show x and y near 0. I am not sure of the exact text layout, so if `grep` shows too little or too much, change the number after `-A`. If `-n 1` is not accepted, check `gz topic --help`.

**Step 4. Read the map size.**

```bash
ros2 topic echo /map --once --field info
```

Note `width` and `height`. You will read them again at the end.

**Step 5. Drive the path.** Drive slowly. Stop for 5 s at every corner and watch the map. Use the grid in RViz2 to judge distance.

| Leg | Move                                  | Stop and look at                                  |
|-----|---------------------------------------|---------------------------------------------------|
| 1   | Straight east, about 3 m              | Map starts to show the south and east walls       |
| 2   | Turn left, go north to about y = 2    | East wall grows. The blue box appears             |
| 3   | Turn left, go west to about x = -0.5  | The inner wall (x = -1.5) comes into view         |
| 4   | Turn left, go south to y = 0          | The loop closes around the blue box               |
| 5   | Turn left, go east back to the start  | Watch the graph. A loop link may appear           |

The path stays clear of the box (at 2, 1) and the post (at 1.2, -1). If you hit something, restart. A hit makes wheel slip, and that spoils the test.

**Step 6. Compare with the truth.** Stop at the start place. Then read the three poses. For the two TF commands, press `Ctrl+C` after the first block:

```bash
gz topic -e -t /world/myWorld/pose/info -n 1 | grep -A 12 'name: "myrobot"'
ros2 run tf2_ros tf2_echo odom base_link
ros2 run tf2_ros tf2_echo map base_link
```

Fill this table. Yaw is in the RPY lines of `tf2_echo`. For the truth, convert the quaternion to yaw. Your own run gave:

| Source                         | x (m)  | y (m) | yaw (deg) |
|--------------------------------|--------|-------|-----------|
| Gazebo truth                   | -2.026 | 1.218 | 92.60     |
| EKF only (`odom -> base_link`) | -2.018 | 1.225 | 92.36     |
| SLAM (`map -> base_link`)      | -2.023 | 1.215 | 92.76     |

Error against the truth: position about 1.1 cm (EKF) and 0.4 cm (SLAM); yaw 0.24 deg (EKF) and 0.16 deg (SLAM). SLAM is a little closer, but both are very good.

Sim wheels have no noise, and your EKF is good. So do not expect a big gap between EKF and SLAM. If both are close to the truth, that is a good result. The SLAM pose may sometimes be a little *worse* than the EKF, because scan matching has its own small errors.

**Step 7. Read the map size again.**

```bash
ros2 topic echo /map --once --field info
```

Compare `width` and `height` with step 4. The map must have grown. Check that the room is about 8 m by 6 m in cells.

---

## 5. Common traps

| Trap                                              | Why it happens                                                     | What to do                                                  |
|---------------------------------------------------|--------------------------------------------------------------------|-------------------------------------------------------------|
| Map looks empty or old after you stop             | The map updates only every 5s, and scans only after 0.5m or 0.5rad | Wait 5 s. Move a little more                                |
| Walls doubled                                     | Fast turn, wheel slip, or a hit on an object                       | Slow down. Restart the launch and redo                      |
|Truth and`map -> base_link`differ by a fixed amount| SLAM was restarted mid-run, so the map origin moved                | Compare only in a fresh run, started at the origin          |
| `tf2_echo` prints forever                         | It has no stop by itself                                           | Press `Ctrl+C` after the first block                        |
| `grep` finds no `myrobot`                         | The pose list uses another layout, or the model is not spawned yet | Run it without `grep` once and read the names               |
| Odometry arrows hide the map                      | Two Odometry displays draw big arrows                              | Turn one off while you read the map                         |
| Sim very slow while driving                       | Scan + SLAM + RViz2 + graph markers                                | Expected. Turn off displays you do not need                 |
| Judging only by eye                               | A nice map can still be shifted                                    | Use the three-number table                                  |

---
