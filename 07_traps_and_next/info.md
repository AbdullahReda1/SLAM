# Traps, sim time, and what pass 2 will cover

**Goal:** Close pass 1. See how SLAM fails on purpose, measure what the sim costs you, and get a clear list for pass 2.

---

## 1. Simple explanation

You can now run SLAM and save a map. Good. The last step of pass 1 is to learn how it breaks. A tool you only know in good conditions is a tool you do not know.

SLAM breaks in a few clear ways. Most of them come from the same cause: the scan does not give enough information, or the motion guess is too wrong. If you can name the cause, you can fix it.

---

## 2. Concept: the full picture of pass 1

| Session | Piece you added                       | Result                                  |
|---------|---------------------------------------|-----------------------------------------|
| 1       | The idea of `map -> odom`             | SLAM adds one TF link on top of the EKF |
| 2       | Walls and the `scan` bridge           | The lidar has shapes to see             |
| 3       | `slam_toolbox` and its config         | Frames and topics checked               |
| 4       | SLAM in the launch                    | `map -> odom` and `/map` appear         |
| 5       | Driving and the truth check           | Pose errors below 2 cm in your sim      |
| 6       | Saving                                | Image map and pose graph on disk        |

### Where errors come from, and who fixes them

| Error source                    | What it does                          | EKF helps?    | SLAM helps?                      |
|---------------------------------|---------------------------------------|-------------- |----------------------------------|
| Wheel slip                      | Wrong distance                        | A little      | Yes, if the scan has shapes      |
| Wrong wheel separation          | Wrong turn angle                      | Yes (IMU yaw) | Yes                              |
| Small errors that add up (drift)| Pose slowly leaves the truth          | No            | Yes, mostly at loop closure      |
| Empty or very plain scene       | Scan gives no clue                    | No            | No. It is the weak point         |

### How SLAM fails

| Failure                          | What you see in RViz2                                  | Reason                                                   |
|----------------------------------|--------------------------------------------------------|----------------------------------------------------------|
| Fast spin                        | Walls doubled or bent                                  | Scan changes a lot between two scans. Matching fails     |
| Long plain corridor              | The robot slides along the wall in the map             | The scan looks the same at every point                   |
| Symmetric room                   | Map folds on itself                                    | Two places look the same                                 |
| Moving objects(`blue_box`dynamic)| A ghost box in the old place and a new one             | SLAM treats the box as a wall. It cannot know it moved   |
| Two `map -> odom` publishers     | The map jumps                                          | Seen in session 1. One publisher per link                |
| Wrong frame names                | No map at all                                          | We fixed `base_frame` in session 4                       |

SLAM has no undo. A bad match stays in the pose graph. When a map is bad, restart and drive again, slower.

### Sim time and your slow PC

Your sim runs at about 0.5 real time. All nodes use the `/clock` from Gazebo. So when the sim is slow, *everything* is slow in the same way. A scan every 0.1 s in sim time may take 0.2 s of wall time. The order of events is kept. This is why slow sim does not break SLAM, only makes the work longer.

What costs speed:

| Part                    | Cost                                                       |
|-------------------------|------------------------------------------------------------|
| `gpu_lidar` + bridge    | Rendering the scan every 10 Hz                             |
| SLAM node               | Scan matching and loop search                              |
| RViz2                   | Map, graph markers, and the covariance shapes              |

From your earlier tests: about 1.0 without `scan`, about 0.7 with `scan`, and about 0.5 now with `scan`, SLAM and RViz2. Test B in this session gave about 0.55 for both setups, so the cost of scan and SLAM is small next to the rest.

---

## 3. Launch-file components (before the practical)

No permanent change. Test B in the practical turns two parts off for a short time. Restore them after.

| Component                          | Status | Note                                                     |
|------------------------------------|--------|----------------------------------------------------------|
| All parts of `bringup.launch.py`   | Keep   | Same as session 6                                        |
| `slam_node` in the timer           | Keep   | Comment it out only for test B                           |
| `scan` entry in `bridge.yaml`      | Keep   | Comment it out only for test B                           |
| New parts                          | New    | None                                                     |
| Anything to drop                   | Drop   | None                                                     |

---

## 4. Practical

**Step 1. Make the folder.** From `/mnt/ubuntu_data/ROS2/SLAM`:

```bash
mkdir 07_traps_and_next
cp 06_save_map/{bringup.launch.py,online_async_launch.py,myWorld.sdf,robot.urdf,controllers.yaml,ekf.yaml,bridge.yaml,robot.rviz,teleop_params.yaml,slam_params.yaml} 07_traps_and_next/
cd 07_traps_and_next
```

Change the `controllers.yaml` path in `robot.urdf`, as you always do.

**Step 2. Test A: measure the speed of the full setup.** Launch:

```bash
ros2 launch ./bringup.launch.py
```

In a second terminal, find the stats topic and read it once:

```bash
gz topic -l | grep -i stats
gz topic -e -t /world/myWorld/stats -n 1
```

Do not trust one `real_time_factor` value. It jumps a lot between messages (your readings went from 0.29 to 0.84). Read `sim_time` and `real_time` twice, about 60 s apart:

```bash
gz topic -e -t /world/myWorld/stats -n 1 | head -n 8
```

Then divide: real time factor = (change in `sim_time`) / (change in `real_time`).

**Step 3. Break it on purpose.** Drive to the middle of the room. Hold the turn key for about three fast full turns. Wait 5 s. Look at the map and at the graph. You should see walls doubled or bent. Then drive slowly along one wall and watch whether the map recovers. It usually does not fully. This is the lesson: bad matches stay.

**Step 4. Optional: push the dynamic box.** Drive into `blue_box` so it moves. Look at the map. You may see the box in its old place and its new place.

**Step 5. Test B: measure the cost without scan and SLAM.** Close the launch. In `bridge.yaml`, put `#` before every line of the `scan` entry. In `bringup.launch.py`, take `slam_node` out of the timer list:

```python
        TimerAction(
            period=6.0,
            actions=[rviz_node]
        ),
```

Launch again and measure as in step 2.

| Setup                                | Real time factor                   |
|--------------------------------------|----------------------------------- |
| A: scan + SLAM + RViz2               | 0.57 (21.77 sim s / 38.46 real s)  |
| B: no scan, no SLAM                  | 0.55 (59.27 sim s / 107.18 real s) |

Each number is `sim_time` divided by `real_time` at one reading, taken from its own launch (A before the file changes, B after). They are the same within noise. So scan and SLAM are not the main cost on your PC. Gazebo physics and rendering, or RViz2, cost more. The earlier note (about 1.0 without `scan`) did not repeat in this test.

**Step 6. Restore.** Remove the `#` lines in `bridge.yaml`. Put `slam_node` back in the timer: `actions=[rviz_node, slam_node]`. Keep the `07` folder in this good state.

To clear a bad map without a restart, SLAM has a `/slam_toolbox/reset` service. Check its type with `ros2 service type /slam_toolbox/reset`.

---

## 5. Common traps

| Trap                                               | Why it happens                                               | What to do                                              |
|----------------------------------------------------|--------------------------------------------------------------|---------------------------------------------------------|
| You judge speed by `ros2 topic hz`                 | It counts wall time                                          | Use `real_time_factor` from Gazebo                      |
| Test B leaves `scan` off and you forget            | SLAM later has no input                                      | Do step 6                                               |
| Map stays bad after a fast spin                    | Bad matches stay in the pose graph                           | Restart and drive slower                                |
| You save a bad map                                 | Saving is a snapshot of what you have                        | Check the map in RViz2 before saving                    |
| You use SLAM for every topic                       | It costs speed                                               | Turn off `scan` and SLAM when you do not need them      |
| Moving objects in the world                        | SLAM assumes the world is fixed                              | Keep the world still while mapping                      |

---
