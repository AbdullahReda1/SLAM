# `04_slam_run`

This document contains the extra explanations, architectural breakdowns, and setup updates from Session 4 that go beyond `info_4.md`.

---

## 1. ROS 2 Lifecycle Nodes & Why We Reuse `online_async_launch.py`

### What is a Lifecycle Node?

A **ROS 2 Lifecycle Node** (`rclcpp_lifecycle::LifecycleNode`) follows a deterministic state machine instead of running immediately when started:

1. **Unconfigured:** Initial boot state; parameters are not loaded and topics/TF are inactive.
2. **Inactive:** Node has read its parameters and set up publishers/subscribers (`configure`), but does not process data yet.
3. **Active:** Node is actively processing `/scan` and publishing `/map` and `map -> odom` (`activate`).

### Why Not Start `async_slam_toolbox_node` by Hand?

If you start `async_slam_toolbox_node` directly (`ros2 run` or a plain `Node(...)`), it stays asleep in `unconfigured` until you manually trigger transitions in a terminal:

```bash
ros2 lifecycle set /slam_toolbox configure
ros2 lifecycle set /slam_toolbox activate
```

Reusing `online_async_launch.py` automates this via a 4-step assembly line:

1. **Declare Input Slots (`LaunchConfiguration` & `DeclareLaunchArgument`):** Sets defaults for `autostart`, `use_lifecycle_manager`, `use_sim_time`, and `slam_params_file`.
2. **Spawn Node (`LifecycleNode`):** Starts `async_slam_toolbox_node` in `unconfigured`.
3. **Auto-Wake Triggers (`configure_event` & `activate_event`):**
   * `matches_action(start_async_slam_toolbox_node)`: Targets only the SLAM node so signals don't hit other lifecycle nodes.
   * `condition=IfCondition(AndSubstitution(autostart, NotSubstitution(use_lifecycle_manager)))`: Runs auto-wake only when `autostart:=true` and no external Nav2 `lifecycle_manager` is controlling startup.
   * `configure_event` sends `TRANSITION_CONFIGURE` → `activate_event` (`OnStateTransition` from `configuring` to `inactive`) sends `TRANSITION_ACTIVATE`.
4. **Pack (`LaunchDescription`):** Bundles all arguments, the node, and both events into one launch action.

---

## 2. Launch File & Startup Timing Updates (`bringup.launch.py`)

* **Using a Local Copy of `online_async_launch.py`:**
  * Copying `online_async_launch.py` into `04_slam_run` requires no path fixes because its internal default uses `get_package_share_directory("slam_toolbox")`, and passing `'slam_params_file': SLAM` overrides it anyway.
  * Point `SLAM_LAUNCH` to `os.path.join(HERE, 'online_async_launch.py')` (removing `get_package_share_directory` from `bringup.launch.py`).
* **Startup Ordering & Combined `TimerAction`:**
  * `slam_toolbox` handles late EKF startup automatically by buffering TF (`tf_buffer_duration: 30.0`, `transform_timeout: 0.2`) and skipping early scans until `odom -> base_link` exists.
  * To avoid early TF warnings cleanly, define `slam_node = IncludeLaunchDescription(...)` next to `rviz_node` and start both inside a single `TimerAction` (`period` is a single float in seconds, `actions` is a list):

    ```python
    TimerAction(
        period=6.0,
        actions=[rviz_node, slam_node]
    ),
    ```

---

## 3. Matching `slam_toolbox` Launch Files, Configs & Nodes

| Workflow / Mode | Launch File (`launch/`) | Config File (`config/`) | Executable Node | When to Use |
| :--- | :--- | :--- | :--- | :--- |
| **Online Async** *(Current)* | `online_async_launch.py` | `mapper_params_online_async.yaml` | `async_slam_toolbox_node` | Real-time mapping on live robots or slow sims (drops old scans if CPU lags). |
| **Online Sync** | `online_sync_launch.py` | `mapper_params_online_sync.yaml` | `sync_slam_toolbox_node` | Real-time mapping on fast CPUs where every single scan must be processed. |
| **Localization** | `localization_launch.py` | `mapper_params_localization.yaml` | `localization_slam_toolbox_node` | Navigating on a saved map (no map updates, publishes `map -> odom`). |
| **Lifelong** | `lifelong_launch.py` | `mapper_params_lifelong.yaml` | `lifelong_slam_toolbox_node` | Long-term operation where the map adapts to changing environments. |
| **Offline** | `offline_launch.py` | `mapper_params_offline.yaml` | `sync_slam_toolbox_node` | Building a map from a recorded `.bag` file faster than real time. |
| **Map Merging** | `merge_maps_kinematic_launch.py` | *(Interactive / RViz plugin)* | `merge_maps_kinematic` | Manually stitching two separate saved map sessions together. |

---

## 4. `slam_params.yaml` Organized as a 5-Stage Pipeline & Robotics Algorithms

### Stage 1: Inputs & Identity (Sensor & Frame Setup)

Defines the TF chain (`map -> odom -> base_link`), scan topic, and operating mode.

```yaml
    odom_frame: odom                              # Odometry coordinate frame, frame name
    map_frame: map                                # Map coordinate frame, frame name
    base_frame: base_link                         # Robot base coordinate frame, frame name
    scan_topic: /scan                             # Laser scan input topic, topic name
    mode: mapping                                 # SLAM operating mode, mode name
```

### Stage 2: Gatekeepers — Keyframe Selection (When to Process a Scan)

Filters raw rays and drops scans while stationary or moving below motion thresholds to keep the pose graph compact.

```yaml
    throttle_scans: 1                             # Process every Nth laser scan, scans
    min_laser_range: 0.0                          # Ignore scan returns below this range, m
    max_laser_range: 20.0                         # Ignore scan returns above this range, m
    minimum_time_interval: 0.5                    # Minimum time between processed scans, s
    transform_timeout: 0.2                        # Wait time for transforms, s
    tf_buffer_duration: 30.0                      # Transform history kept in buffer, s
    minimum_travel_distance: 0.5                  # Translation before adding a scan, m
    minimum_travel_heading: 0.5                   # Rotation before adding a scan, rad
    check_min_dist_and_heading_precisely: false   # Check motion thresholds precisely, boolean
```

### Stage 3: Local Scan Matching — SLAM Front-End (Correlative Scan Matching)

Snaps each new scan onto recent local scans inside a search window around the EKF's pose estimate to correct short-term drift.

```yaml
    use_scan_matching: true                       # Align scans against the map, boolean
    use_scan_barycenter: true                     # Use scan center for pose estimation, boolean
    scan_buffer_size: 10                          # Scans retained for matching, scans
    scan_buffer_maximum_scan_distance: 10.0       # Maximum buffer scan separation, m
    link_match_minimum_response_fine: 0.1         # Minimum fine-match score for links, unitless
    link_scan_maximum_distance: 1.5               # Maximum distance for linked scans, m

    correlation_search_space_dimension: 0.5       # Local matching search width, m
    correlation_search_space_resolution: 0.01     # Local search step size, m
    correlation_search_space_smear_deviation: 0.1 # Local response smoothing deviation, m

    distance_variance_penalty: 0.5                # Penalty for distance uncertainty, unitless
    angle_variance_penalty: 1.0                   # Penalty for angle uncertainty, unitless
    fine_search_angle_offset: 0.00349             # Fine angular search half-width, rad
    coarse_search_angle_offset: 0.349             # Coarse angular search half-width, rad
    coarse_angle_resolution: 0.0349               # Coarse angular search step, rad
    minimum_angle_penalty: 0.9                    # Minimum angular penalty weight, unitless
    minimum_distance_penalty: 0.5                 # Minimum distance penalty weight, unitless
    use_response_expansion: true                  # Expand search when match score is low, boolean
```

### Stage 4: Loop Closure & Pose-Graph Optimization — SLAM Back-End

* **What:** **Pose-Graph Optimization (PGO)** models robot poses as nodes connected by spring-like relative constraints. **Ceres Solver** uses **Non-Linear Least Squares** and **Levenberg-Marquardt** optimization to minimize total graph error.
* **Why & How:** Small local errors accumulate over long paths. When Loop Closure recognizes a revisited area (`loop_search_maximum_distance`), it adds a constraint linking the start and end poses, and Ceres Solver bends the entire trajectory backward so walls align globally.

```yaml
    solver_plugin: solver_plugins::CeresSolver    # Nonlinear solver implementation, unitless
    ceres_linear_solver: SPARSE_NORMAL_CHOLESKY   # Linear system solver, unitless
    ceres_preconditioner: SCHUR_JACOBI            # Linear solver preconditioner, unitless
    ceres_trust_strategy: LEVENBERG_MARQUARDT     # Optimization step strategy, unitless
    ceres_dogleg_type: TRADITIONAL_DOGLEG         # Dogleg step method, unitless
    ceres_loss_function: None                     # Robust loss function, unitless

    loop_search_maximum_distance: 3.0             # Maximum range for loop search, m
    do_loop_closing: true                         # Enable loop closure, boolean
    loop_match_minimum_chain_size: 10             # Minimum scans in a loop candidate, scans
    loop_match_maximum_variance_coarse: 3.0       # Maximum coarse-match variance, unitless
    loop_match_minimum_response_coarse: 0.35      # Minimum coarse-match score, unitless
    loop_match_minimum_response_fine: 0.45        # Minimum fine-match score, unitless

    loop_search_space_dimension: 8.0              # Loop-closure search width, m
    loop_search_space_resolution: 0.05            # Loop-closure search step size, m
    loop_search_space_smear_deviation: 0.03       # Loop response smoothing deviation, m
```

### Stage 5: Outputs — Occupancy Grid Mapping & TF Broadcast

Publishes `map -> odom` at `50 Hz` (`0.02 s`) and converts optimized scans into a `0.05 m` occupancy grid (`/map`) every `5.0 s`.

```yaml
    use_map_saver: true                           # Enable map saving service, boolean
    transform_publish_period: 0.02                # Transform publication interval, s
    map_update_interval: 5.0                      # Map publication interval, s
    resolution: 0.05                              # Map cell size, m/cell
    min_pass_through: 2                           # Minimum scan hits for occupied cell, scans
    occupancy_threshold: 0.1                      # Occupancy probability threshold, ratio
```

---

## 5. QoS Durability & Map Saving Quick Reference

* **RViz2 Map Display QoS:** Set `Durability Policy` to **`Transient Local`** (instead of `Volatile`) so RViz2 receives the cached `/map` message even if opened after SLAM already published it.
* **Saving Maps via CLI (Preview of Session 6):**

  ```bash
  ros2 run nav2_map_server map_saver_cli -f my_map --ros-args -p use_sim_time:=true
  ```

  Generates `my_map.pgm` (occupancy image) and `my_map.yaml` (resolution and origin metadata).
