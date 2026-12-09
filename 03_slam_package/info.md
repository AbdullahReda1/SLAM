# Pick the SLAM package and read what it needs

**Goal:** Know why we use `slam_toolbox`, confirm it is installed for Jazzy, and read its default config so that session 4 (the first run) has no surprises. Nothing is launched in this session.

---

## 1. Simple explanation

A SLAM package is **mandatory**. ROS 2 itself has no SLAM inside. You must install one.

We use `slam_toolbox`. The reasons: it does 2D lidar SLAM, it publishes `map -> odom` (exactly what we want), it can save maps, and the Nav2 docs use it as their standard SLAM. So what you learn now carries over to the later Nav2 chat.

You already ran the install. This session checks it, so that we do not guess names later.

---

## 2. Concept: what the package is and what it needs

### Does a package exist for Jazzy?

Packages in apt are named `ros-<distro>-<package>`. If the name with `jazzy` exists, it exists for Jazzy. You can search all SLAM-like names with one command (see the practical). I am not sure which other SLAM packages exist for Jazzy, so check them with that command instead of trusting me.

### Why `slam_toolbox` for us

| Need                               | `slam_toolbox`                         |
|------------------------------------|----------------------------------------|
| 2D lidar input                     | Yes, reads `LaserScan`                 |
| Publishes `map -> odom`            | Yes (we confirm in session 4)          |
| Works on top of an existing EKF    | Yes, reads `odom -> base_link` from TF |
| Saves the map                      | Yes (session 6)                        |
| Simple first run                   | Yes, default config exists             |

### Online async and online sync

The package has two ways to run online. I expect them to be two nodes in the same package. Check with `ros2 pkg executables` in the practical.

| Mode            | What it does                                                | Fit for your PC                         |
|-----------------|-------------------------------------------------------------|-----------------------------------------|
| async           | Takes the newest scan. Skips scans if it is busy            | Better. Your sim is already slow        |
| sync            | Processes every scan, in order. Can fall behind and lag     | Use when you must not lose scans        |

The reason to prefer async: if the computer is late, async drops old scans and stays current. Sync keeps trying to process every one and gets slower.

### What it needs from the rest of your system

| Input                                  | From                                        | Status now                    |
|----------------------------------------|---------------------------------------------|-------------------------------|
| `scan` with `frame_id: lidar_link`     | Bridge                                      | Done in session 2             |
| TF `odom -> base_link`                 | EKF                                         | Works                         |
| TF `base_link -> lidar_link`           | `robot_state_publisher`                     | Works                         |
| Sim time everywhere                    | `SetParameter(use_sim_time=True)` in launch | Works                         |
| The correct frame names in its config  | Its YAML file                               | **Must check** (next section) |

### The most likely trap: frame names

Many default SLAM configs use `base_footprint` as the robot frame. Your robot has `base_link` and no `base_footprint`. If the config says `base_footprint`, SLAM will wait for a frame that never appears, and nothing will work. I am not sure what the default is in your version. We read the file and see.

SLAM also needs the TF at the exact time stamp of each scan. The scan comes at 10 Hz and the EKF at about 30 Hz. TF can fill the gap between two messages. This works because all nodes use sim time.

### What I expect it to publish (we confirm in session 4)

| Output              | Kind                                  |
|---------------------|---------------------------------------|
| The map             | A topic with an occupancy grid        |
| `map -> odom`       | TF                                    |
| Save and serialize  | Services (used in session 6)          |

---

## 3. Launch-file components (before the practical)

No launch in this session. In session 4 we add SLAM to the launch.

| Component                                | Status | Note                                        |
|------------------------------------------|--------|---------------------------------------------|
| Everything in `bringup.launch.py`        | Keep   | Not run in this session                     |
| SLAM node                                | New    | Session 4                                   |
| `slam_params.yaml` (copy of the default) | New    | Created today as a file, not yet used       |
| Anything to drop                         | Drop   | None                                        |

---

## 4. Practical

**Step 1. Make the folder.** From `/mnt/ubuntu_data/ROS2/SLAM`:

```bash
mkdir 03_slam_package
cp 02_walls_and_scan/{bringup.launch.py,myWorld.sdf,robot.urdf,controllers.yaml,ekf.yaml,bridge.yaml,robot.rviz,teleop_params.yaml} 03_slam_package/
cd 03_slam_package
```

Then change the `controllers.yaml` path in `robot.urdf`, as you always do.

**Step 2. Confirm the install.**

```bash
apt-cache policy ros-jazzy-slam-toolbox
ros2 pkg prefix slam_toolbox
ros2 pkg executables slam_toolbox
```

`Installed:` must show a version, not `(none)`. The last command lists the node names. Note them.

**Step 3. See what other SLAM packages exist for Jazzy.** Optional, for your knowledge:

```bash
apt-cache search ros-jazzy | grep -i -E "slam|cartographer|gmapping"
```

**Step 4. See the files the package ships.**

```bash
ls $(ros2 pkg prefix slam_toolbox)/share/slam_toolbox/config
ls $(ros2 pkg prefix slam_toolbox)/share/slam_toolbox/launch
```

**Step 5. Copy the default config into your folder.** The name below is what I expect for async mode. If `ls` shows a different name, use that name:

```bash
cp $(ros2 pkg prefix slam_toolbox)/share/slam_toolbox/config/mapper_params_online_async.yaml slam_params.yaml
```

Why copy? You never edit files in `/opt/ros`. A copy in your folder is yours to change and to keep in the tree.

**Step 6. Read the key lines.**

```bash
grep -nE "frame|topic|mode|resolution|range|loop|sim_time" slam_params.yaml
```

Look for the robot frame name, the map and odom frame names, and the scan topic.

**Step 7. See how its own launch takes a config file.**

```bash
ros2 launch slam_toolbox online_async_launch.py --show-args
```

This lists the launch arguments. Find the one that takes a params file. We use it in session 4.

**Step 8. Check the map saver exists.**

```bash
ros2 pkg executables nav2_map_server
```

**Before session 4:** paste the output of step 2 (`executables`), step 6 and step 7 in your first message. Then I do not need to guess names.

---

## 5. Common traps

| Trap                                              | Why it happens                                                | What to do                                                        |
|---------------------------------------------------|---------------------------------------------------------------|-------------------------------------------------------------------|
| `ros2 pkg prefix` says package not found          | Terminal has not sourced ROS, or the install failed           | `source /opt/ros/jazzy/setup.bash`, then check `apt-cache policy` |
| Config says `base_footprint`                      | Many defaults assume that frame. Your robot has `base_link`   | Change it to `base_link` in session 4                             |
| Package launch ignores your `slam_params.yaml`    | The launch uses its own default file unless you pass yours    | Use the launch argument from step 7                               |
| Editing the file in `/opt/ros`                    | It looks handy                                                | Edit only your copy                                               |
| Two SLAM nodes at once later                      | An old terminal is still running                              | One node. Two nodes means two `map -> odom` writers               |
| Using sync mode on a slow PC                      | It tries to process every scan                                | Start with async                                                  |

---
