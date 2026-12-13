# Extra Notes & Insights

*Additional explanations, mathematical derivations, and practical insights from Session 5 not covered in `info.md`.*

---

## 1. Pose Graph Links (Nodes & Edges)

In `slam_toolbox`, the pose graph is a mathematical network of **nodes** and **links (edges)**:

- **Nodes (Red Spheres):** Accepted robot scan poses saved whenever the robot travels `0.5 m` or turns `0.5 rad`.
- **Sequential Links (Blue Chain):** Relative 2D transformations $(\Delta x, \Delta y, \Delta \theta)$ connecting consecutive nodes ($T_1 \to T_2 \to T_3$).
- **Loop-Closure Links (Blue Cross-Links / Triangles):** Extra mathematical constraints added when SLAM recognizes previously visited walls from a non-consecutive node (e.g., connecting Node 20 back to Node 2). Each link includes a covariance (confidence) matrix $\Omega_{ij}$.

---

## 2. Loop-Closure Mathematics & 2D Matrix Example

### The Optimization Formula

When SLAM detects a loop closure between pose $x_i$ and pose $x_j$ with scan-match alignment $z_{ij}$:

1. **Predicted offset** from current graph coordinates:
   $$\hat{z}_{ij} = T(x_i)^{-1} \cdot T(x_j)$$
2. **Loop error** between scan match and prediction:
   $$e_{ij} = z_{ij} - \hat{z}_{ij} = \begin{bmatrix} \Delta x \\ \Delta y \\ \Delta \theta \end{bmatrix}$$
3. **Global Graph Optimization (Ceres Solver):**
   $$\min_{x} \sum e_{ij}^T \Omega_{ij} e_{ij}$$
   Instead of applying a sudden jump to a single pose, Ceres Solver distributes small corrections across all intermediate nodes in the loop so the walls align smoothly.

### Quick 2D Matrix Example

- **Pose 2 ($T_2$):** At origin $(0.0, 0.0, 0^\circ)$ $\implies T_2 = I$.
- **Pose 20 ($T_{20}$):** Drifted to $(0.25\,\text{m}, 0.10\,\text{m}, 0^\circ)$.
- **Scan Match ($Z_{2,20}$):** Sees the exact same wall, confirming true offset is $(0.0, 0.0, 0^\circ)$ $\implies Z_{2,20} = I$.
- **Predicted Offset ($\hat{Z}_{2,20} = T_2^{-1} \cdot T_{20}$):**
  $$\hat{Z}_{2,20} = \begin{bmatrix} 1 & 0 & 0.25 \\ 0 & 1 & 0.10 \\ 0 & 0 & 1 \end{bmatrix}$$
- **Error Matrix ($E = Z_{2,20}^{-1} \cdot \hat{Z}_{2,20}$):**
  $$E = \begin{bmatrix} 1 & 0 & 0.25 \\ 0 & 1 & 0.10 \\ 0 & 0 & 1 \end{bmatrix} \implies e = \begin{bmatrix} 0.25\,\text{m} \\ 0.10\,\text{m} \\ 0^\circ \end{bmatrix}$$
- **Result:** The solver distributes $(-0.25\,\text{m}, -0.10\,\text{m})$ backward across Poses 3 through 20 (~$-0.014\,\text{m}$ per step in $x$).

---

## 3. Reading Gazebo Ground Truth (`gz topic`)

```bash
gz topic -e -t /world/myWorld/pose/info -n 1 | grep -A 12 'name: "myrobot"'
```

- `gz topic -e`: Echoes messages directly from Gazebo transport (no ROS 2 bridge needed).
- `-t /world/myWorld/pose/info`: Targets Gazebo's internal world pose topic.
- `-n 1`: Captures a single message and exits automatically.
- `grep -A 12 'name: "myrobot"'`: Prints the robot's block plus the next 12 lines (`position` and `orientation` quaternion).
- **Quaternion to Yaw Conversion:**
  $$\text{yaw} = 2 \cdot \text{atan2}(z, w)$$
  *(For example: $z = 0.72294$, $w = 0.69091 \implies \text{yaw} = 92.60^\circ$).*

---

## 4. Three-Way Pose Comparison Mapping

| Table Row | Source Command | Fields Extracted |
| :--- | :--- | :--- |
| **Gazebo truth** | `gz topic -e -t /world/myWorld/pose/info -n 1` | `position` (`x`, `y`) & quaternion `orientation` |
| **EKF only (`odom -> base_link`)** | `ros2 run tf2_ros tf2_echo odom base_link` | `Translation` (`x`, `y`) & `RPY (degree)` (`yaw`) |
| **SLAM (`map -> base_link`)** | `ros2 run tf2_ros tf2_echo map base_link` | `Translation` (`x`, `y`) & `RPY (degree)` (`yaw`) |

---

## 5. Identifying Loop Closures Visually in RViz2

- **Normal Driving:** Produces a single continuous blue chain connecting red spheres one after another.
- **Loop Closures:** Appear as **extra blue cross-links forming triangles or shortcuts** across non-consecutive red nodes (observed both at the center crossing "bowtie" and near the bottom-left start/return zone).
