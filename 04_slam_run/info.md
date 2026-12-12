# Run SLAM on top of the EKF

**Goal:** Fix the frame name in the config, add `slam_toolbox` to your launch, and get the first map and the first `map -> odom`. Check that each TF link has one publisher.

---

## 1. Simple explanation

We now join the pieces. The lidar gives scans. The EKF gives `odom -> base_link`. SLAM reads both, builds a map, and publishes `map -> odom`.

Only two edits are needed: one line in `slam_params.yaml`, and one block in the launch file. We keep the EKF as it is. This is the point of the whole topic: SLAM sits on top.

---

## 2. Concept: what changes in the tree

Before SLAM your tree has `odom` as the root. After SLAM, `map` becomes the root.

```text
map                      <- new root
 └── odom                <- SLAM publishes this link
      └── base_link      <- EKF publishes this link (unchanged)
           ├── imu_link
           ├── lidar_link
           └── wheels, caster, camera links
```

| TF link              | Publisher           | Rule                                    |
|----------------------|---------------------|-----------------------------------------|
| `odom -> base_link`  | `ekf_filter_node`   | Smooth. Must stay the only publisher    |
| `map -> odom`        | SLAM node           | Can jump a little when it corrects      |

### Why the config line matters

The default config says `base_frame: base_footprint`. Your robot has `base_link` and no `base_footprint`. SLAM would wait for a frame that never exists. We change this one line to `base_link`. Everything else in the default file stays for now. We tune it in pass 2.

### Why we include the package launch file

The package ships `online_async_launch.py`. It takes `slam_params_file` and `use_sim_time`, as your `--show-args` output showed. I am not sure how the node starts inside (it may need extra start steps), so we reuse the package launch instead of starting the node by hand. The reason: it already does the start-up right. We copy it into your folder, so it is part of your project.

### The EKF has `map_frame: map`. Is that a conflict?

No. The EKF has `world_frame: odom`. So it publishes only `odom -> base_link`. The `map_frame` name is only a label it knows. SLAM owns `map -> odom`.

### What SLAM does when you start

It waits for a scan, looks up TF at the scan time stamp, and makes the first map patch. I expect it to add a new scan only after the robot moves a bit. So the first map can look tiny or empty until you drive. I am not sure of the exact limits. Check them with:

```bash
grep -n "minimum_travel" slam_params.yaml
```

### The map topic and RViz2

The map is a big message that does not change often. I expect it to be published with *transient local* durability. This means a late subscriber still gets the last map. If RViz2 shows nothing, set the Map display durability to match. We check with `ros2 topic info /map -v`.

---

## 3. Launch-file components (before the practical)

| Component                                                  | Status | Note                                            |
|------------------------------------------------------------|--------|-------------------------------------------------|
| `gz sim`, bridge, `robot_state_publisher`, `create`        | Keep   | Same as now                                     |
| spawners, `ekf_node`, `rviz2`, teleop                      | Keep   | Same as now                                     |
| `IncludeLaunchDescription` of `online_async_launch.py`     | New    | Starts SLAM with your `slam_params.yaml`        |
| `slam_node` variable                                       | New    | Holds the include, like `rviz_node`             |
| `TimerAction(period=6.0)` (existing)                       | Keep   | Now holds `rviz_node` and `slam_node`           |
| `SLAM` path variable                                       | New    | Points to `slam_params.yaml` in `HERE`          |
| `SLAM_LAUNCH` path variable                                | New    | Points to your copy of `online_async_launch.py` |
| `online_async_launch.py` (copy)                            | New    | Copied from the package into your folder        |
| Anything to drop                                           | Drop   | None                                            |

---

## 4. Practical

**Step 1. Make the folder.** From `/mnt/ubuntu_data/ROS2/SLAM`:

```bash
mkdir 04_slam_run
cp 03_slam_package/{bringup.launch.py,myWorld.sdf,robot.urdf,controllers.yaml,ekf.yaml,bridge.yaml,robot.rviz,teleop_params.yaml,slam_params.yaml} 04_slam_run/
cd 04_slam_run
cp $(ros2 pkg prefix slam_toolbox)/share/slam_toolbox/launch/online_async_launch.py .
```

The last line copies the package launch file into your folder. Open it and read it. I am not sure if it uses any path relative to its own folder. If it does, fix those lines. Why copy? You see exactly what starts, and you can edit it later.

Change the `controllers.yaml` path in `robot.urdf`, as you always do.

**Step 2. Fix the frame in `slam_params.yaml`.**

```bash
sed -i 's/base_frame: base_footprint/base_frame: base_link/' slam_params.yaml
grep -nE "odom_frame|map_frame|base_frame|scan_topic|mode:" slam_params.yaml
```

You should see `base_frame: base_link`.

**Step 3. Edit `bringup.launch.py`.** Change the imports and add two path variables:

```python
from launch.actions import ExecuteProcess, TimerAction, IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource

SLAM        = os.path.join(HERE, 'slam_params.yaml')
SLAM_LAUNCH = os.path.join(HERE, 'online_async_launch.py')
```

Inside `generate_launch_description()`, next to `rviz_node`, define the SLAM include as a variable:

```python
    slam_node = IncludeLaunchDescription(
        PythonLaunchDescriptionSource(SLAM_LAUNCH),
        launch_arguments={
            'slam_params_file': SLAM,
            'use_sim_time': 'true',
        }.items(),
    )
```

Do not add a second timer. Change your existing RViz2 timer, so one timer starts both:

```python
        TimerAction(
            period=6.0,
            actions=[rviz_node, slam_node]
        ),
```

`period` is one number (seconds), not a list. `actions` is the list. Every action in it starts at the same time. If you want different delays, use two timers.

Why the timer? SLAM waits for TF by itself, so it is optional. It only removes the TF warnings in the first seconds. The timer counts launch time, not sim time. With your slow sim, raise `period` if the warnings stay.

**Step 4. Start clean.** Make sure no test from session 1 is still running (the `static_transform_publisher`). Then launch:

```bash
ros2 launch ./bringup.launch.py
```

**Step 5. Set up RViz2.**

1. Set `Fixed Frame` to `map`. It appears in the list once SLAM publishes.
2. Add a `Map` display. Set its topic to `/map`.
3. In the `LaserScan` display, set `Decay Time` back to 0. The map now keeps the old data, so decay would only confuse you.
4. Save with `Ctrl+S`.

**Step 6. Check the pieces.**

```bash
ros2 node list | grep -i slam
ros2 topic list | grep -E "^/map"
ros2 topic info /map -v
ros2 run tf2_ros tf2_echo map odom
```

Then draw the tree:

```bash
ros2 run tf2_tools view_frames -o frames_s4
```

In the PDF, `map` is the root, `odom` is below it, and `base_link` below that.

**Step 7. Drive slowly.** Use teleop. Go along one wall, then turn slowly. Use the speed keys listed in the teleop terminal to lower the speed. Fast turns make scan matching harder.

**Step 8. Watch `map -> odom`.** Keep `tf2_echo map odom` running while you drive. At first it is close to zero. Over time the numbers change a little. That change is the correction SLAM adds to the drift.

---

## 5. What you should see in RViz2

| Action                              | What you see (Fixed Frame `map`)                              | Reason                                              |
|-------------------------------------|---------------------------------------------------------------|-----------------------------------------------------|
| SLAM starts, robot still            | Grid and robot. Map tiny or empty                             | It adds scans only after some motion (check limits) |
| Drive forward                       | Map grows. Free space grey, walls black, unknown darker grey  | The grid has three states                           |
| Turn slowly                         | Walls stay in place. The robot turns                          | `map` is the fixed world                            |
| Switch Fixed Frame to `odom`        | Robot motion is smooth. The map may shift a little over time  | `odom` is smooth. The correction moves the map      |
| Spin fast                           | Walls may double or bend                                      | Scan matching lost track                            |

Colors are the usual RViz2 map scheme. If yours differ, the display Color Scheme setting is the cause.

---

## 6. Common traps

| Trap                                              | Why it happens                                                 | What to do                                                    |
|---------------------------------------------------|----------------------------------------------------------------|---------------------------------------------------------------|
| No `map` frame                                    | Wrong `base_frame`, or no scan, or SLAM did not start          | Check `grep base_frame`, `ros2 topic hz /scan`, node list     |
| `map -> odom` flickers or jumps wildly            | Two publishers (old static test still running)                 | Stop all other nodes. Restart the launch                      |
| Map topic exists, RViz2 shows nothing             | Durability mismatch, or Fixed Frame is not `map`               | Compare `ros2 topic info /map -v` with the display settings   |
| Map stays empty                                   | Robot has not moved far enough                                 | Drive about a meter and turn. Check `minimum_travel` lines    |
| Walls doubled                                     | Fast spin, wheel slip                                          | Drive slow. Restart the launch to clear the map and try again |
| Sim gets slower (below 0.7)                       | Scan + SLAM + RViz2 all cost time                              | Expected. Close extra displays                                |
| SLAM and EKF both publish `odom -> base_link`     | A wrong config in one of them                                  | `view_frames` and `tf2_echo`. Never trust `topic info /tf -v` |

---
