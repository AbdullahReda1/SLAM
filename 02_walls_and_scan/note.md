# Session 2 Extra Notes — Not in `info_2.md`

## 1. Why `Decay Time > 0` Shows Wall Lines and Smearing

* **Wall lines (`Decay Time = 5`):** Normally (`Decay Time = 0`), RViz2 clears previous `/scan` points every time a new message arrives. With `Decay Time > 0`, RViz2 freezes each scan's points in `odom` coordinates using the `odom -> base_link` transform at that scan's exact timestamp. As the robot moves, new points paint alongside old ones, forming wall outlines.
* **Smearing during fast spins:** During rapid rotation, the EKF heading estimate (`odom -> base_link`) lags or drifts slightly behind Gazebo's true angle. RViz2 places the incoming scan at that slightly offset angle, drawing the same physical wall rotated on top of previous points—creating a fan/smear effect.

---

## 2. Driving Speed Rule for Mapping

* **Drive slowly when building a map—especially during turns.**
* **Reasons:**
  1. Keeps the EKF's initial pose guess close to reality for **scan matching**.
  2. Maintains high overlap between consecutive `10 Hz` LiDAR frames.
  3. Reduces motion distortion while the 2D LiDAR sweeps rays across a scan cycle.
* Once the map is built and saved, higher speeds are safe during pure localization.

---

## 3. Verified `/scan` Topic Details (from Lab Run)

| Property | Verified Value | Notes |
| :--- | :--- | :--- |
| **Publisher** | `ros_gz_bridge` | `sensor_msgs/msg/LaserScan` |
| **QoS Reliability** | `RELIABLE` | Must match on subscriber (`rviz` / SLAM) |
| **QoS Durability** | `VOLATILE` | Standard live sensor stream |
| **Frame ID** | `lidar_link` | Matches URDF `gz_frame_id` |
| **Angle Increment** | `0.017501894384622574` rad | $\approx 1.0028^\circ$ (`2 * pi / 359` spacing across 360 rays) |
