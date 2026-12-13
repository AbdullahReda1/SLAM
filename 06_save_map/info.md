# Save the map

**Goal:** Save the map as an image with `map_saver_cli`, save the SLAM state with a service, and know what each file is for. No launch changes.

---

## 1. Simple explanation

Right now your map lives only in the running SLAM node. If you close the launch, it is gone. Saving makes a copy on disk.

There are two kinds of saved map, and they do different jobs. One is a **picture of the map** (an image and a small text file). Nav2 will load this later. The other is the **SLAM state** (the pose graph). Only SLAM can load it, to continue mapping later. The reason for two: the picture is simple and shared by many tools, but it cannot be turned back into a pose graph.

---

## 2. Concept: what each save gives you

| Way                           | Command / tool                          | Files                                   | Used for                                        |
|-------------------------------|-----------------------------------------|-----------------------------------------|-------------------------------------------------|
| Map image                     | `map_saver_cli` (from `nav2_map_server`)| `<name>.pgm` and `<name>.yaml`          | Nav2 later, viewing, sharing                    |
| SLAM state                    | Service `/slam_toolbox/serialize_map`   | `<name>.posegraph` and `<name>.data`    | Continue mapping or localize with SLAM          |
| Map image through SLAM        | Service `/slam_toolbox/save_map`        | Same kind as the first row              | Not used here (it is the `use_map_saver` path)  |

Your `slam_params.yaml` has two commented lines, `map_file_name` and `map_start_pose`. They load a saved pose graph at start. This is how the SLAM state is used later. We do not use it in pass 1.

### What is inside the image files

| File        | Content                                                                                                 |
|-------------|-------------------------------------------------------------------------------------------------------- |
| `.pgm`      | The grid as a gray image. One pixel per cell. Usually white is free, black is occupied, gray is unknown |
| `.yaml`     | `image` (file name), `resolution`, `origin`, `negate`, `occupied_thresh`, `free_thresh`                 |

The `resolution` and `origin` in the `.yaml` are the same numbers you read from `/map` in session 5. Without them, the image is only pixels. With them, a pixel becomes a place in meters.

The `image` name in the `.yaml` is relative to the `.yaml` file. So keep the two files together in one folder.

### What RViz2 does

The Map display shows what SLAM has *now*. A saved file is a snapshot. If you keep driving, the files do not change. If you restart SLAM, the live map is empty again, and the saved files stay.

### Why we name the output

`-f maps/room_map` sets the name prefix. The tool adds the extensions by itself. So never write `.pgm` in the name.

---

## 3. Launch-file components (before the practical)

Nothing changes in the launch file.

| Component                                | Status | Note                                         |
|------------------------------------------|--------|----------------------------------------------|
| All parts of `bringup.launch.py`         | Keep   | Same as session 5                            |
| `online_async_launch.py` copy            | Keep   | Same                                         |
| New launch parts                         | New    | None                                         |
| Anything to drop                         | Drop   | None                                         |

---

## 4. Practical

**Step 1. Make the folder and launch.** From `/mnt/ubuntu_data/ROS2/SLAM`:

```bash
mkdir 06_save_map
cp 05_drive_and_read/{bringup.launch.py,online_async_launch.py,myWorld.sdf,robot.urdf,controllers.yaml,ekf.yaml,bridge.yaml,robot.rviz,teleop_params.yaml,slam_params.yaml} 06_save_map/
cd 06_save_map
mkdir maps
```

Change the `controllers.yaml` path in `robot.urdf`, as you always do. Then:

```bash
ros2 launch ./bringup.launch.py
```

**Step 2. Build a map.** Drive the path from session 5, or any path along the walls. Stop and wait 5 s so the last update is published.

**Step 3. Save the map image.** In a second terminal, from `06_save_map`:

```bash
ros2 run nav2_map_server map_saver_cli -f maps/room_map
```

To see its other options, try `-h` or `--help`. I expect options for topic, image format and mode, but I am not sure of their names.

**Step 4. Check the files.**

```bash
ls -l maps
cat maps/room_map.yaml
file maps/room_map.pgm
```

Look at the `.yaml`. `resolution` should be 0.05. `origin` should be close to the numbers you saw in `/map` (about -3.96 and -2.96 in session 5). The `file` command shows the size in pixels, which should match `width` and `height` of the map.

**Step 5. Open the image.** Open `maps/room_map.pgm` in your file manager or an image viewer. Compare it with RViz2.

**Step 6. Save the SLAM state.** First check the field name of the service:

```bash
ros2 interface show slam_toolbox/srv/SerializePoseGraph
```

Then call it. Use a full path, so you know where it writes:

```bash
ros2 service call /slam_toolbox/serialize_map slam_toolbox/srv/SerializePoseGraph "{filename: '$PWD/maps/room_graph'}"
```

If the field name from the first command is not `filename`, use the name you see. Then check:

```bash
ls -l maps
```

You should see `room_graph.posegraph` and `room_graph.data` next to the image files.

---

## 5. Common traps

| Trap                                               | Why it happens                                                   | What to do                                             |
|----------------------------------------------------|------------------------------------------------------------------|--------------------------------------------------------|
| Saved map has holes or is small                    | You saved before enough driving, or before the 5 s update        | Drive more. Wait 5 s. Save again                       |
| `map_saver_cli` waits and does not finish          | No `/map` is published (SLAM not running or not active)          | Check `ros2 topic list` and the SLAM node              |
| Files appear in an odd folder                      | A name with no folder is relative to where you run the command   | Always use `maps/name` from your session folder        |
| Name ends with `.pgm.pgm`                          | You typed the extension in `-f`                                  | Give only the name prefix                              |
| Serialize writes somewhere else                    | A relative name is relative to the SLAM node, not your terminal  | Use `$PWD/maps/...` as in step 6                       |
| Map in Nav2 later looks shifted or "not found"     | `.pgm` and `.yaml` were moved apart                              | Keep them together                                     |
| Same name saved twice                              | The old files are overwritten                                    | Use new names, for example `room_map_v2`               |
| You close the launch and then try to save          | The live map is gone with the node                               | Save first, then close                                 |

---
