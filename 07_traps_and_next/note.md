# Extra Notes & Insights

*Additional practical findings, service details, and diagnostics from Session 7 beyond the core concept summary in `info_7.md`.*

---

## 1. Measuring Simulation Speed Accurately (`sim_time / real_time`)

- **Why single `real_time_factor` readings mislead:** Individual messages from `/world/myWorld/stats` fluctuate wildly between frames (`0.29` to `0.84` with SLAM; `0.43` to `1.31` without SLAM).
- **Accurate Method:** Read `sim_time` and `real_time` twice (about 60 s apart) or divide cumulative `sim_time` by `real_time` since launch:

  ```bash
  gz topic -e -t /world/myWorld/stats -n 1 | head -n 8
  ```

- **Hardware Bottleneck Insight:** Both Test A (`~0.57`) and Test B (`~0.55`) yielded nearly identical real-time factors on this machine, confirming that Gazebo and RViz2 3D rendering—not `gpu_lidar` or `slam_toolbox`—consume the majority of compute time.

---

## 2. Live Recovery & Map Loading Services (`slam_toolbox`)

Checking `ros2 service list | grep slam` confirmed two critical operational services for recovery and Pass 2 workflows:

- **`/slam_toolbox/reset`**: Wipes the current live pose graph and occupancy map cleanly without needing to close and relaunch Gazebo.
- **`/slam_toolbox/deserialize_map`**: Loads a previously saved `.posegraph` and `.data` pair back into `slam_toolbox` at runtime (alternative to setting `map_file_name` in `slam_params.yaml`).
- **`/slam_toolbox/pause_new_measurements`**: Temporarily freezes scan processing (useful if you need to move dynamic obstacles or reposition without corrupting the graph).

---

## 3. Visual Diagnostics of SLAM Failure Modes in RViz2

- **Wall Collision Slip (`hitting_the_wall`):** Pressing against a flat wall causes wheels to spin while `/scan` sees nearly identical wall distances; odometry pushes the robot model ~`0.3 m` outside the map boundary because LiDAR lacks longitudinal features along the wall to resist the slip.
- **Persistent Graph Corruption (`after_hitting_the_wall`):** Once wheel slip shifts the pose estimate (~`0.2 m`), subsequent scans attach to the wrong coordinates—confirming why `slam_toolbox` cannot "self-heal" without a loop closure or `/slam_toolbox/reset`.
- **Dynamic Obstacle Ghosting (`hitting_the_blue_box`):** Moving objects create duplicate/broken obstacle contours (old position + new position) because 2D occupancy mapping assumes a static environment.
- **Occluded Unknown Space:** Solid dark-gray regions behind walls (such as the top-left corner behind `x = -1.5`) represent unvisited `-1` (unknown) cells rather than mapping errors.
