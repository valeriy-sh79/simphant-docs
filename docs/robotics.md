---
title: Robotics
sidebar_label: Robotics
---

# SimPhant Robotics & Inverse Kinematics Workbench

![](media/20261122_robotics_toolbar.png)

## 1. Introduction & Basic Robotics Terminology

The **Robotics & Inverse Kinematics Workbench** (launched via the **`Robotic_IK`** button alongside **`Import URDF`** in the **Robotic** toolbar tab) provides a complete kinematic, inverse-dynamics, and dynamic-balance workflow for articulated mechanisms and legged robots across three integrated tabs:

* **Tab 1 (`1. Chain, Joint Limits, FK & IK`):** Configure mechanical joint stroke limits, motor effort ratings, and compliant PD servo gains (`Servo Kp`, `Servo Kd` with 1-click inertia-matched **`Auto-Tune PD Gains`**), interactively pose the mechanism with real-time Forward Kinematics sliders, and solve 6D / 5D / 3D Inverse Kinematics for any target pose.
* **Tab 2 (`2. Trajectory Planner & Motions`):** Build multi-waypoint Cartesian and Joint-Space trajectories (for single chains or dual-support legged loops), preview the 3D path in real time, export **`JointMotion`** drivers either as stiff **`Kinematic Lock`** splines or realistic torque-limited **`Compliant PD Servo`** actuators, and inspect peak motor torques, torque clipping, and joint tracking errors.
* **Tab 3 (`3. CoM & ZMP Stability`):** Quantitatively evaluate **Whole-Body Center of Mass ($\text{CoM}$)**, **Zero Moment Point ($\text{ZMP}$)**, **Measured Contact Center of Pressure ($\text{CoP}$)**, **2D Convex Support Polygon ($\mathcal{P}(t)$)**, and **Signed Tipping Margins ($\text{mm}$)**—both *instantly before solving* (from a Tab 2 kinematic preview) and *after solving* (from a completed `MBSolver` kinematic or PD-servo simulation)—with synchronized 2D footprint maps, time-history charts, and live 3D viewport markers.

![](media/20261122_robotic_arm.png)

The core robotics concepts used throughout all three tabs:

* **Kinematic Chain:** A sequence of rigid bodies (*links*) connected one after another by mechanical *joints*—similar to how your shoulder, upper arm, forearm, and hand are connected by your shoulder, elbow, and wrist joints.
* **Base Body (Root Link):** The starting body of the kinematic chain (for example, the pedestal `base_link` of an industrial robot arm, or the `pelvis` / `torso` of a humanoid robot). During kinematic posing, the Base Body stays stationary while all downstream links move relative to it.
* **End-Effector (EE):** The last body at the tip of the selected kinematic chain (for example, a robot's wrist flange, gripper, welding torch, or foot).
* **TCP (Tool Center Point):** A specific **Reference Frame (RFrame)** attached to the End-Effector that defines the exact working point and coordinate axes of the tool (for example, the tip of a gripper or the center of a flange, commonly named `tool0` in industrial robots). If no separate TCP Reference Frame is selected, SimPhant uses the End-Effector body's own **Center of Gravity (CoG)** frame as the TCP.
* **DOF (Degrees of Freedom):** The number of independent, movable joint coordinates ($q_1, q_2, \dots, q_N$) along the active kinematic chain. Each **Revolute** joint adds 1 rotational DOF (measured in degrees, $^\circ$), and each **Prismatic** joint adds 1 translational DOF (measured in millimeters, $\text{mm}$).
* **FK (Forward Kinematics):** The *"forward"* problem: **given the joint angles/displacements** $(q_1, \dots, q_N)$, calculate the resulting 3D position and orientation of every body in the robot and of the TCP.
* **IK (Inverse Kinematics):** The *"inverse"* problem: **given a desired 3D target position and orientation for the TCP**, automatically solve for the joint angles/displacements $(q_1, \dots, q_N)$ that bring the TCP to that target without violating joint stroke limits.
* **Waypoint:** A key 3D pose (position + orientation) paired with an arrival timestamp $t_m$ along a planned motion—acting like checkpoints in space and time that define the robot's path.
* **Trajectory Planning:** Converting a sequence of discrete waypoints into smooth, continuous, time-dependent joint functions $\mathbf{q}(t)$ so the robot accelerates from rest, moves smoothly, and decelerates without sudden velocity jumps or infinite acceleration spikes.
* **`MOVEL` vs. `MOVEJ` (Motion Segment Types):** Standard industrial robotics motion commands:
  * **`Linear TCP (MOVEL)`:** Moves the TCP along a **straight 3D line** in Cartesian space while smoothly rotating the tool orientation. Essential for process paths such as welding, cutting, gluing, or part insertion.
  * **`Joint-Space (MOVEJ)`:** Interpolates every joint directly from its start angle to its end angle. The TCP traces a natural curved arc in 3D space, which is fast and avoids kinematic singularities during large point-to-point repositioning moves.
* **SLERP (Spherical Linear Interpolation):** A mathematical method using unit quaternions to rotate a 3D frame smoothly along the shortest arc between two orientations at a controlled angular rate, avoiding Euler-angle gimbal lock or unnatural twisting.
* **Inverse Dynamics & Actuator Effort ($\tau(t)$):** Once a kinematic trajectory $\mathbf{q}(t)$ drives SimPhant's dynamic multibody solver (`MBSolver`), **Inverse Dynamics** determines the exact physical **motor torques ($\text{Nm}$)** or **linear actuator forces ($\text{N}$)** required at every joint to overcome gravity, 3D link inertias, Coriolis/centrifugal forces, springs, and external loads/contacts.
* **Pinned Co-Support Body (*Dual-Support Kinematic Closure*):** An optional second stationary support body (for example, `right_ankle_roll_link` when `left_ankle_roll_link` is selected as the Base Body and `pelvis` is the End-Effector). SimPhant automatically discovers the second leg chain up to their shared junction body and solves closed-loop 6D Inverse Kinematics for **both legs simultaneously** during posing, trajectory planning, motion export, and Preview ZMP analysis.
* **Whole-Body Center of Mass ($\text{CoM}$):** The mass-weighted average 3D position $\mathbf{c}(t)$ of every moving rigid body in the robot. When a robot stands completely motionless (*static equilibrium*), its vertical CoM projection on the floor must lie inside the support footprint so it does not tip over.
* **Support Polygon ($\mathcal{P}(t)$):** The 2D convex hull on the ground plane enclosing all active foot-floor support points (spanning a single foot in single-stance or bridging across both feet in double-stance). Because ground contact is unilateral (the floor can push upward, $F_n \ge 0$, but cannot pull downward like glue), the resultant ground reaction wrench must act inside $\mathcal{P}(t)$.
* **Zero Moment Point ($\text{ZMP}$):** The fundamental dynamic-balance criterion for *moving* legged robots. The ZMP is the point on the ground plane where the horizontal tipping moments generated jointly by gravity, linear CoM acceleration ($\mathbf{a}_{\text{CoM}}$), and whole-body rotational angular-momentum rate ($\dot{\mathbf{L}}_G$) cancel identically to zero. A maneuver is **dynamically balanced (no foot edge tipping)** if and only if the **ZMP remains strictly inside the Support Polygon $\mathcal{P}(t)$** ($\text{Signed Margin} > 0\text{ mm}$).
* **Compliant Joint PD Servo ($K_p, K_d, \tau_{\max}$):** A realistic torque/force-driven actuator mode where each joint motor generates effort proportional to tracking error $K_p(q_{\text{des}} - q)$ plus velocity damping $K_d(\dot{q}_{\text{des}} - \dot{q})$, clipped to the motor's rated **`Max Effort`** $\pm\tau_{\max}$ and bounded by unilateral mechanical stroke stops. Unlike stiff `Kinematic Lock` constraints, PD servos yield naturally under external impacts, respect physical motor saturation, and introduce zero closed-loop KKT overconstraints.
* **Center of Pressure ($\text{CoP}$):** The normal-force-weighted average application point on the floor of all physical 3D foot-ground contact forces. Whenever the robot remains dynamically balanced without foot edge tipping ($m_{\text{ZMP}} > 0$), the measured **Contact CoP** coincides closely with the theoretical **ZMP**; if the robot begins tipping ($m_{\text{ZMP}} < 0$), CoP pins against the physical heel/toe edge while ZMP excursions outside $\mathcal{P}(t)$ quantify the tipping moment.

---

## 2. Model Requirements (Which SimPhant Models Can Use This Tool?)

The Robotics Workbench is **universal**—it does not require a special robot file format and works equally well on imported **URDF** robots (such as ABB industrial arms or the Unitree G1 humanoid) and on **custom multibody mechanisms** built directly inside SimPhant.

To use the tool, your SimPhant model must satisfy the following requirements:

1. **At Least Two Enabled Rigid Bodies:**
   The scene must contain at least two active (non-Ground, enabled) `RigidBody` components: one to serve as the **Base Body** and another as the **End-Effector Body**.
2. **A Connected Path of Supported Joints:**
   There must be a continuous chain of enabled joints connecting the Base Body to the End-Effector Body. Supported joint types along the chain are:
   * **Revolute Joint (`JointType.REVOLUTE`):** 1 rotational DOF around the joint's local Z-axis.
   * **Prismatic Joint (`JointType.PRISMATIC`):** 1 linear sliding DOF along the joint's local Z-axis.
   * **Fixed Joint (`JointType.FIXED`):** 0 DOF (rigidly locks two bodies together; useful when sensors or adapter plates are mounted between movable links).
   *(Note: Multi-DOF joints such as Spherical, Cylindrical, or Planar joints cannot be part of an active serial IK chain.)*
3. **Tree / Serial Topology Along the Active Path:**
   The path between the selected Base Body and End-Effector Body must form a single serial chain (no closed four-bar loops along the active path).
   * **Branched Robots (Humanoids & Dual-Arm Systems) Are Fully Supported:** If your model is a branched tree (for example, a humanoid where the left arm, right arm, head, and legs all branch off the torso/pelvis), you simply select the **Base Body** (e.g., `pelvis`) and the **End-Effector Body** of the limb you wish to move (e.g., `right_hand`). SimPhant automatically detects all **side-branch subtrees** (such as the left arm and head attached to the moving torso) and moves them rigidly along with their parent body so no joints ever separate.
4. **Recommended Degrees of Freedom (DOF) for IK Tasks:**
   * **6D Full Pose IK (3D Position + 3D Orientation):** Requires at least **6 DOF** (e.g., a 6-axis industrial robot arm) to reach arbitrary positions and orientations in space.
   * **5D Position + Tool Z-Axis Alignment:** Requires at least **5 DOF** (useful for cylindrical tools like drills, spindles, or laser heads where spin around the tool's Z-axis does not matter).
   * **3D Position-Only IK (X, Y, Z only):** Works on chains with **3 or more DOF** (or even 1–2 DOF for targets lying within the mechanism's reachable plane/arc).
   * **Redundant Chains ($N_{\text{dof}} > 6$):** Fully supported (e.g., 7-DOF arms or torso + arm chains); the solver uses the extra degrees of freedom to keep joints centered away from their mechanical limits.
5. **Active Non-Zero Gravity:**
   Gravity must be **enabled** (with a non-zero acceleration vector, e.g., `[0, 0, -9.81] m/s²` or `[0, -9.81, 0] m/s²`) in SimPhant's **Forces / Gravity** panel before opening the Robotics Workbench or running CoM & ZMP Stability Analysis. If Gravity is disabled when you click **`Robotic_IK`**, SimPhant displays an informational dialog reminding you to activate Gravity first.
6. **Constraining or Supporting the Robot on `Ground` for Dynamic Simulation (`MBSolver`):**
   During pure kinematic posing and trajectory preview inside `RoboticsWindow`, the **Base Body** (and any selected **`Pinned Co-Support`** body) is held stationary automatically. However, before running SimPhant's dynamic **`Solve`** with exported **`JointMotion`** spline drivers (especially after importing a standalone `.urdf` file), **the Base Body must be constrained to `Ground` using an enabled `Fixed Joint`**—or, for legged robots tested under physical ground contact, **supported on a static floor / `Ground` via enabled `ContactPair`s**. Otherwise, the entire robot is unconstrained in 3D space and will fall freely under gravity during dynamic simulation.

---

## 3. User Interface Reference (`RoboticsWindow`)

When you click **`Robotic_IK`** in the top **Robotic** toolbar tab, the **SimPhant™ — Robotics & Inverse Kinematics Workbench** window opens. It consists of a **shared Kinematic Chain header** at the top, **three main workbench tabs** (`1. Chain, Joint Limits, FK & IK`, `2. Trajectory Planner & Motions`, and `3. CoM & ZMP Stability`), and a **live performance telemetry bar** at the bottom:

---

### 3.1 Shared Top Section: Kinematic Chain Definition

This header bar defines which part of your multibody model acts as the active robot chain (and optional second grounded co-support limb) across Tabs 1, 2, and 3:

| UI Control | Type | Purpose & Function for the User |
| :--- | :---: | :--- |
| **`Base Body`** | Dropdown (`QComboBox`) | Selects the starting body of the kinematic chain (e.g., `base_link` on an arm, or `left_ankle_roll_link` / `pelvis` on a humanoid). This body remains fixed in space while you pose the chain. When the window opens, SimPhant automatically selects the root link of your model. |
| **`End-Effector`** | Dropdown (`QComboBox`) | Selects the tip body of the chain that you want to control (e.g., `link_6`, `right_hand`, or `pelvis`). SimPhant automatically defaults to the deepest leaf link in your model. |
| **`TCP Frame`** | Dropdown (`QComboBox`) | Selects which Reference Frame (`RFrame`) represents the **Tool Center Point (TCP)** to track and solve for. If your end-effector has a tool frame (such as `tool0` or `imu_in_pelvis`), it is selected automatically. You can also choose `<End-Effector CoG>` to control the End-Effector body's Center of Gravity directly, or pick any other custom Reference Frame in the scene. |
| **`Pinned Co-Support`** | Dropdown (`QComboBox`) | Defaults to `<None — Single Chain>` for standard serial manipulators. For bipedal / multi-legged maneuvers (such as a two-legged squat where `Base Body = left_ankle_roll_link` and `End-Effector = pelvis`), select the **second grounded foot** (e.g., `right_ankle_roll_link`). SimPhant automatically discovers the disjoint second leg chain up to their shared junction body (`pelvis`), keeps the second foot stationary on the floor, solves closed-loop 6D IK for **both legs simultaneously**, and exports `JointMotion`s for both legs in one click. |
| **`Rebuild Chain`** | Button (`QPushButton`) | Re-scans the model's joints, bodies, and Reference Frames to rebuild the kinematic chain (useful if you added, enabled, or disabled joints or Reference Frames in the main SimPhant window while the Robotics Workbench was open). |
| **`Dock Left` / `Float Window`** | Button (`QPushButton`) | Toggles the Robotics Workbench between a docked panel on the left side of the main SimPhant window and an independent, resizable floating window. |
| **`Active Chain (...)` Banner** | Status Label (`QLabel`) | Displays a word-wrapped live summary of the discovered primary chain—total movable Degrees of Freedom (`DOF`), active TCP name, and body path (`base_link → link_1 → ...`)—plus a second line showing the **`Pinned Co-Support`** chain path whenever dual-support closure is active. |

---

### 3.2 Tab 1 — Upper Panel: Active Chain Joints — Stroke Limits, FK Sliders, Effort Ratings & PD Servo Gains

![](media/20261122_robotics_window_tab1.png)

This panel gives you a compact 12-column spreadsheet (with two-line wrapped headers so all columns fit cleanly alongside the interactive pose slider) for every movable joint in the active chain:

#### Top Toolbar Controls (above the Joint Table)
* **`Check All Limits` / `Uncheck All Limits` (Buttons):**
  Enables or disables the **`Limit On`** checkboxes (and `Min`/`Max` spinboxes) across all joints in the active chain—as well as any active **`Pinned Co-Support`** chain—at once. Every joint whose **`Limit On`** box is checked is strictly bounded within `[Min, Max]` during FK posing, IK solving, Trajectory Planning, and PD Servo export.
* **`PD Gains:` Preset Dropdown (`Soft (3 Hz)` / `Medium (6 Hz)` / `Stiff (10 Hz)`) + `Auto-Tune PD Gains` (Button):**
  Automatically computes inertia- and effort-matched critically damped **`Servo Kp`** and **`Servo Kd`** gains across **all** movable joints of the robot assembly (including the active chain, any `Pinned Co-Support` leg, and upper-body joints), scaled to each joint's supported subtree inertia, URDF `Max Effort`, gravitational inverted-pendulum margin, and explicit-integrator time-step safety.
* **`Zero All (q = 0)` (Button):**
  Sets all joint coordinates in the active chain to $q = 0$ (clamped to active stroke limits if `0` lies outside a joint's allowed range) and updates the 3D robot immediately.
* **`Reset to Initial Pose` (Button):**
  Restores every body and Reference Frame in the scene back to the exact pose they had when the chain was initialized.

#### Joint Table Columns (`tblJoints` — Compact Two-Row Headers)
Each row in the table corresponds to one active joint (ordered from Base $\rightarrow$ End-Effector):

1. **`#`:** Sequential index ($1 \dots N_{\text{dof}}$) of the joint along the chain.
2. **`Joint Name`:** Name of the SimPhant `Joint` component (e.g., `joint_1` or `left_knee_joint`).
3. **`Child Body`:** Name of the link driven by this joint.
4. **`Type`:** `Revolute` (rotational, displayed in degrees `°`) or `Prismatic` (linear, displayed in millimeters `mm`).
5. **`Limit On` (Checkbox):** Enables or disables mechanical stroke limits for this individual joint (disabling its `Min`/`Max` spinboxes when unchecked). Automatically populated from URDF `<limit>` tags on import.
6. **`Min (deg/mm)` (Editable SpinBox):** Lower mechanical stroke limit ($q_{\min}$). Editing this value immediately updates the interactive slider range and is saved in `.mbd` files.
7. **`Max (deg/mm)` (Editable SpinBox):** Upper mechanical stroke limit ($q_{\max}$).
8. **`Current q (deg/mm)` (Editable SpinBox):** Displays and edits the exact current angle ($^\circ$) or linear displacement ($\text{mm}$) of the joint. Typing a value immediately moves the 3D robot via Forward Kinematics. *(Highlights in amber when a joint saturates during an IK solve.)*
9. **`Interactive Pose Slider` (`QSlider`):** Dragging this slider smoothly rotates or slides the joint in real time in the 3D viewport while continuously updating the **Current TCP Pose** readout below.
10. **`Max Effort (Nm / N)` (Editable SpinBox):** Maximum actuator torque ($\text{Nm}$ for Revolute) or force ($\text{N}$ for Prismatic) rating (`0` = unlimited), imported automatically from URDF `<limit effort="..."/>`. Used both for Inverse-Dynamics overload checks and as the torque/force saturation limit $\tau_{\max}$ in **Compliant PD Servo** mode.
11. **`Servo Kp (Nm/rad | N/m)` (Editable SpinBox):** Proportional servo stiffness gain $K_p$ in SI robotics units ($\text{Nm/rad}$ for Revolute, $\text{N/m}$ for Prismatic). Auto-initialized when the chain is built, tunable via **`Auto-Tune PD Gains`** or manual entry, persisted in `.mbd` files, and synchronized two-way with SimPhant's main **Motion (`pageMotion`)** panel.
12. **`Servo Kd (Nms/rad | Ns/m)` (Editable SpinBox):** Derivative servo damping gain $K_d$ in SI robotics units ($\text{Nms/rad}$ for Revolute, $\text{Ns/m}$ for Prismatic).

---

### 3.3 Tab 1 — Lower-Left Panel: End-Effector / TCP Pose & IK Target Coordinates

This side-by-side panel compares where the robot's TCP is **right now** against where you **want it to go**:

* **`Current TCP Pose` Column (Read-Only Readout Boxes):**
  Displays the real-time global position and orientation of the selected TCP Reference Frame as you drag FK sliders or solve IK:
  * **`X Position (mm)` / `Y Position (mm)` / `Z Position (mm)`:** Global Cartesian coordinates in millimeters.
  * **`Roll — X Angle (deg)` / `Pitch — Y Angle (deg)` / `Yaw — Z Angle (deg)`:** Global extrinsic Euler angles in degrees (matching SimPhant's Reference Frame angle convention).
* **`IK Target Pose` Column (Editable SpinBoxes):**
  Specify the desired global target coordinates (`X, Y, Z` in $\text{mm}$ and `Roll, Pitch, Yaw` in degrees) where the IK solver should place the TCP.
* **`Copy Current TCP → Target` (Button):**
  Copies the 6 current TCP coordinates directly into the `IK Target Pose` spinboxes. This is the easiest way to start: pose the robot roughly with sliders (or from its home pose), click **Copy Current TCP → Target**, and then adjust `X`, `Y`, `Z`, or angles by a specific offset (e.g., $+100\text{ mm}$ along $Z$).
* **`Create Visual Target RF at Target Pose` (Button):**
  Creates a visible 3D Reference Frame (`IK_Target_1`, `IK_Target_2`, ...) in the SimPhant viewport and Model Tree at the exact coordinates currently entered in `IK Target Pose`. This lets you visually inspect the target position and orientation triad in 3D before or after solving IK.
* **`Load Target from RFrame` (Dropdown + `Load RF Pose` Button):**
  Allows you to pick any existing Reference Frame in your SimPhant scene and load its 3D position and orientation into the `IK Target Pose` fields with one click.

---

### 3.4 Tab 1 — Lower-Right Panel: Inverse Kinematics (IK) Solver Controls

This panel configures how the numerical IK solver computes the joint angles:

* **`IK Task Mode` (Dropdown):**
  Selects which coordinates of the TCP are constrained by the IK solver:
  1. **`6D Full Pose (Position X,Y,Z + Orientation)`:** Matches both the 3D position $(X, Y, Z)$ and the full 3D orientation $(\text{Roll, Pitch, Yaw})$ of the target. Best for 6-DOF and 7-DOF arms.
  2. **`3D Position Only (X, Y, Z — Free Orientation)`:** Places the TCP point at the target $(X, Y, Z)$ without constraining its orientation (the Roll/Pitch/Yaw target boxes are disabled). Ideal for arms with fewer than 6 joints, point-to-point positioning, or when reaching targets near the edge of the workspace.
  3. **`5D Position + Tool Z-Axis Alignment`:** Matches the 3D position $(X, Y, Z)$ and aligns the TCP's blue **Z-axis arrow** with the target's Z-axis, leaving rotation around the Z-axis free. Ideal for axisymmetric tools (spindles, drills, grippers, laser pointers).
* **`Pos Tolerance` (`mm` SpinBox):**
  Maximum allowable distance error between the TCP and the target position for the IK solve to be considered converged (default: `0.100 mm`).
* **`Rot Tolerance` (`°` SpinBox):**
  Maximum allowable angular error between the TCP orientation and the target orientation (default: `0.100 °`).
* **`Max Iterations` (SpinBox):**
  Maximum number of Levenberg–Marquardt steps the solver may take per attempt (default: `150`).
* **`DLS Damping (λ)` (SpinBox):**
  Singularity damping factor $\lambda$ (default: `0.0500`). Smaller values give faster Newton-like steps when far from singularities; larger values provide smoother, more conservative steps near workspace boundaries.
* **`Live Interactive IK` (Checkbox):**
  When checked, the IK solver runs **automatically in real time** every time you increment or type into any of the `IK Target Pose` spinboxes (`X, Y, Z, Roll, Pitch, Yaw`), allowing you to "jog" the robot's tool in Cartesian space and watch the whole arm follow smoothly.
* **`Solve IK & Apply Pose to Robot` (Blue Action Button):**
  Executes the IK solver for the current `IK Target Pose`, updates all joint angles in the table, and moves the 3D robot in the viewport.
* **Status Banner (below the Solve button):**
  Displays the outcome of the solve:
  * **Green Banner (`[OK] IK Converged...`):** Shows the number of iterations used and the final achieved position error ($\text{mm}$) and orientation error ($\text{deg}$).
  * **Amber Warning Banner (`[WARN] Target not fully reached...`):** Indicates that the target is outside the robot's reachable workspace or blocked by joint stroke limits. The robot moves to the closest physically achievable pose, lists which joints saturated (`Limit reached: ...`), and highlights those joints in the table.

---

### 3.5 Tab 2 — Upper Panel: Cartesian / Joint Waypoint Sequence (`tblWaypoints`)

![](media/20261122_robotics_window_tab2.png)

Switching to **`2. Trajectory Planner & Motions`** turns the static IK solver from Tab 1 into a time-parameterized motion generator. The upper panel defines the ordered sequence of **Waypoints** that the robot's TCP must visit over time.

#### Waypoint Toolbar Controls (above the Waypoint Table)
* **`+ Add Current Pose` (Button):**
  Captures the robot's current 3D TCP position and orientation in the viewport and appends it as a new row in the waypoint table. The first waypoint defaults to $t = 0.000\text{ s}$, and each subsequent waypoint automatically increments the arrival time by $+1.5\text{ s}$ (which you can freely edit).
* **`Scene Reference Frame Selector` (`QComboBox`) + `+ Add RF` (Button):**
  Selects any existing Reference Frame in your SimPhant scene (such as `IK_Target_1`, `IK_Target_2` created on Tab 1, or imported CAD target frames) and appends its exact 3D position and orientation as a new trajectory waypoint with one click.
* **`Jump To` (Button):**
  Solves Inverse Kinematics for the currently selected waypoint row and immediately moves the 3D robot to that pose so you can visually verify reachability, link clearance, and arm posture before solving the full trajectory.
* **`↑` / `↓` (Reorder Buttons):**
  Moves the selected waypoint earlier or later in the sequence while keeping the arrival timestamps monotonically ordered down the table.
* **`Delete` (Button):**
  Removes the currently selected waypoint row from the table.
* **`Clear` (Button):**
  Clears all waypoints from the table and removes any 3D trajectory preview curve and waypoint markers from the viewport.
* **`Show 3D Path` (Checkbox):**
  When checked (default), displays the planned 3D TCP trajectory curve (cyan polyline) and waypoint markers (orange 3D spheres) directly inside SimPhant's 3D viewport.

#### Waypoint Table Columns (`tblWaypoints`)
Each row represents one timed target pose along the robot's path:

1. **`#`:** Sequential waypoint number ($1 \dots M$).
2. **`Time t (s)` (Editable SpinBox):** Exact timestamp (in seconds) when the TCP arrives at this waypoint. Waypoint timestamps must increase strictly down the table ($t_1 < t_2 < \dots < t_M$).
3. **`Segment Type` (Dropdown):** Controls the interpolation law used to travel *from the previous waypoint into this waypoint*:
   * **Row 1 (`Start Pose (t₀)`):** Marks the starting pose of the user waypoint sequence.
   * **`Linear TCP (MOVEL)`:** Moves the TCP along an exact **3D straight line** in Cartesian space while rotating the tool smoothly via quaternion **SLERP**. Ideal for linear process operations (welding, cutting, insertion, pick/place approach).
   * **`Joint-Space (MOVEJ)`:** Solves IK at the destination waypoint and interpolates smoothly directly in **joint coordinates**. Ideal for fast, singularity-free repositioning moves in free space. You can freely mix `MOVEL` and `MOVEJ` rows within the same trajectory (when using the Quintic Rest-to-Rest profile).
4. **`X (mm)`, `Y (mm)`, `Z (mm)` (Editable SpinBoxes):** Global Cartesian coordinates of the waypoint in millimeters. Editing any coordinate updates the 3D waypoint sphere in real time.
5. **`Roll (°)`, `Pitch (°)`, `Yaw (°)` (Editable SpinBoxes):** Global extrinsic Euler angles of the waypoint in degrees (matching SimPhant's Reference Frame convention).
6. **`IK Status` (Read-Only Cell):** Shows `Pending` before solving, and after solving displays either green **`OK (err mm)`** if the waypoint converged within tolerance or amber **`WARN (err mm)`** if the waypoint lies outside the reachable workspace or hits a joint limit.

---

### 3.6 Tab 2 — Lower-Left Panel: Trajectory Generation, Preview & Export to SimPhant

This panel computes the continuous joint trajectories, lets you scrub through the 3D animation kinematically, and exports the trajectory as physical `JointMotion` spline drivers:

* **`Timing Profile` (Dropdown):**
  Chooses the velocity/acceleration time-scaling law across your waypoints:
  1. **`Quintic Rest-to-Rest (Smooth Stop at Each Waypoint)`:** Uses a minimum-jerk 5th-order polynomial on every segment so the robot **starts from rest and comes to a smooth $C^2$ stop** (zero velocity and zero acceleration) at every waypoint. Supports arbitrary per-segment mixing of `MOVEL` and `MOVEJ`.
  2. **`Continuous C² Spline (Pass Through Waypoints)`:** Fits a globally smooth, $C^2$-continuous spline across all waypoints so the TCP **cruises smoothly through interior waypoints without stopping**, while still enforcing exact zero velocity and zero acceleration at the initial start and final stop.
* **`Sample Rate` (`Hz` SpinBox):**
  Sets the number of trajectory IK evaluations per second (default: `100 Hz`, range: `20–1000 Hz`) used both for 3D path preview and for writing the exported spline CSV tables. *(Note: Trajectory IK automatically honors the active **`IK Task Mode`**—6D, 3D, or 5D—and per-joint **`Limit On`** stroke bounds configured on Tab 1.)*
* **`1. Solve Trajectory IK & Preview 3D Path` (Blue Action Button):**
  Solves warm-started Inverse Kinematics sequentially across every sample of the timeline, renders the 3D TCP curve and waypoint spheres in the viewport, updates each row's `IK Status`, unlocks the preview controls, and plots the planned joint curves.
  * **Automatic Home (`q = 0`) Alignment:** Because SimPhant's dynamic `MBSolver` always initializes from the deterministic **`Zero All (q = 0)`** robot configuration, if your first waypoint is set at $t_1 > 0\text{ s}$ and is not already at `q = 0`, the planner automatically prepends a smooth approach ramp from `q = 0` (at $t = 0\text{ s}$) to Waypoint 1 (at $t = t_1$) so the dynamic simulation starts smoothly with zero initial jump.
* **Interactive Trajectory Preview Bar:**
  * **`▶ Play Preview` / `⏸ Pause` (Button):** Plays back the solved kinematic trajectory directly in the 3D viewport at real-time speed so you can check robot posture, wrist rotations, and obstacle clearance *before* running a full multibody dynamics solve.
  * **Timeline Scrubber (`QSlider`) & `t = ... / ... s` Readout:** Drag the slider to inspect the exact 3D robot configuration at any millisecond along the planned path.
* **`Sync Main Simulation Time (T_end) to Trajectory` (Checkbox):**
  When checked (default), exporting the trajectory automatically sets SimPhant's main **Simulation Time** field (`T_end`) to match the timestamp of your last waypoint.
* **`Hold Undriven Robot Joints (q = 0)` (Checkbox):**
  Designed for full-body branched robots such as humanoids (e.g., Unitree G1). When checked, exporting the trajectory also creates zero-displacement holding `JointMotion`s (`Hold_<JointName> = 0.0`) on all remaining undriven Revolute/Prismatic joints connected to the robot (such as waist, shoulder, elbow, and wrist joints) that do not already have a custom user motion. This prevents unactuated upper-body limbs from swinging freely like pendulums under gravity during `MBSolver` runs and disturbing whole-body ZMP balance.
* **`Actuation Mode` (Dropdown):**
  Selects the physical actuation law assigned to all exported `JointMotion`s (primary chain, `Pinned Co-Support` chain, and `Hold_...` upper-body joints):
  1. **`Kinematic Lock (Exact Spline — Inverse Dynamics)`:** Drives joints as infinitely stiff rheonomic KKT constraints (`MotionControlMode.KINEMATIC`), computing the exact theoretical actuator torques/forces required for zero-error trajectory tracking.
  2. **`Compliant PD Servo (Kp, Kd + Max Effort Limit)`:** Configures every exported `JointMotion` in **`PD Servo`** mode (`MotionControlMode.PD_SERVO`), copying each joint's **`Servo Kp`**, **`Servo Kd`**, **`Max Effort`**, **`Limit On`**, and **`[Min, Max]`** stroke bounds directly from Tab 1. In `MBSolver`, joints are driven purely by bounded motor torques/forces injected into $\mathbf{Q}$ (zero motion KKT rows, natural compliance on ground impact, and realistic motor saturation).
* **`2. Apply to Scene as JointMotions (Spline / PD Drivers)` (Green Action Button):**
  Transfers your planned trajectory into SimPhant's multibody dynamics engine in one click:
  1. Resets the 3D scene to the exact **`Zero All (q = 0)`** reference configuration (for both the primary chain and any active **`Pinned Co-Support`** chain).
  2. Writes high-precision relative displacement CSV files (`splines/<ProjectName>_IK/IK_Motion_<JointName>.csv`) in radians ($\text{rad}$) for Revolute joints and millimeters ($\text{mm}$) for Prismatic joints.
  3. Automatically creates (or updates) one enabled **`JointMotion`** component (`spline(...)`) per active joint across **both** the primary chain and any **`Pinned Co-Support`** chain (plus optional `Hold_...` motions if `Hold Undriven Robot Joints` is checked) in the chosen **`Actuation Mode`** (`Kinematic Lock` or `Compliant PD Servo`) under the **Motions** folder in SimPhant's Model Tree.
  4. **Automatic Ground-Support Safety Check:** Verifies whether the active **Base Body** is either rigidly connected to `Ground` via an enabled **`Fixed Joint`** or supported by an enabled **Floor `ContactPair`**, displaying a warning dialog and amber status message if neither support is configured yet.
* **Trajectory Status Banner (below the Export button):**
  Reports total sample count, duration, maximum TCP tracking error ($\text{mm}$), co-support closure error ($\text{mm}$), any saturated joint names, and confirmation when Kinematic or Compliant PD Servo `JointMotion` drivers have been created.

---

### 3.7 Tab 2 — Lower-Right Panel: Trajectory Curves, Actuator Effort & Servo Tracking Check

This panel provides an interactive scientific chart (`pyqtgraph`) for inspecting planned kinematics, dynamically solved motor torques/forces, and closed-loop PD servo tracking accuracy. *(Whenever a **`Pinned Co-Support`** chain is active, primary-chain joints are plotted as solid lines and co-support-chain joints are plotted alongside them as dashed lines.)*

* **`Plot` Mode Selector (Dropdown):**
  Switches the plot canvas between five multi-joint views:
  1. **`Planned Joint Positions q(t) [deg / mm]`:** Plots every active joint coordinate $q_k(t)$ over time.
  2. **`Planned Joint Velocities dq/dt [deg/s / mm/s]`:** Plots joint speeds $\dot{q}_k(t)$, allowing you to verify smooth bell-shaped velocity profiles and zero-velocity endpoints.
  3. **`Planned TCP Tracking Error [mm]`:** Plots the 3D Euclidean distance between the desired Cartesian path $\mathbf{p}_{\text{des}}(t)$ and the achieved TCP position $\mathbf{p}_{\text{tcp}}(t)$ at every sample.
  4. **`Solved Actuator Effort τ(t) from Last MBSolver Run [Nm / N]`:** Plots the physical **actuator torques ($\text{Nm}$)** and **forces ($\text{N}$)** computed by SimPhant's dynamic `MBSolver` during the most recent simulation run (revealing flat clipping plateaus at $\pm\tau_{\max}$ whenever a PD Servo motor saturates).
  5. **`Solved Joint Tracking Error (q_des − q_actual) [deg / mm]`:** Plots the real-time dynamic tracking lag $e_k(t) = q_{\text{des},k}(t) - q_{\text{act},k}(t)$ across all active joints from the last `MBSolver` run and reports each joint's peak dynamic tracking error in the summary banner below.
* **`Check Peak Torques (Last Solve)` (Button):**
  Extracts the actuator effort histories from the last `MBSolver` run, switches the plot to `Solved Actuator Effort τ(t)`, and compares every joint's peak effort $|\tau_k(t)|_{\max}$ against its **`Max Effort (Nm / N)`** rating from Tab 1.
* **Interactive Plot Canvas:**
  Supports mouse-wheel zoom, click-drag pan, and a color-coded joint legend.
* **Actuator Effort & Tracking Summary Banner (below the Plot):**
  * **Green (`[OK] Peak Actuator Efforts...`):** Lists each joint's peak torque/force and percentage of rated motor capacity when all motors operate below saturation (e.g., `right_knee_joint: 26.0 Nm (19%)`).
  * **Amber (`[CLIPPED] PD Servo Reached Max Effort Limit...`):** Indicates that one or more **`Compliant PD Servo`** motors reached `100%` of their `Max Effort` limit (`SATURATED`) and clipped output torque cleanly.
  * **Red (`[WARN] Peak Effort Exceeds Rating...`):** Highlights any `Kinematic Lock` driver whose required inverse-dynamics effort exceeded rated motor capacity (`OVER!`).

---

### 3.8 Tab 3 — Upper Panel: Whole-Body CoM & ZMP Stability Configuration & Pre-Flight Checklist

Switching to **`3. CoM & ZMP Stability`** provides a quantitative post-processor and pre-solve trajectory validator for legged robots (bipeds, quadrupeds) and mobile manipulators, answering a decisive physical question: ***Will the robot stay dynamically balanced on its feet throughout this motion, or would its feet tip / peel off the floor?***

![](media/20261219_robotics_window_tab3.png)

#### What Is the Zero Moment Point (ZMP)? (Intuitive Guide & Simple Example)

* **Static Balance ($\text{CoM}$) vs. Dynamic Balance ($\text{ZMP}$):**
  When a robot (or a human) stands **completely motionless**, balance depends only on the **Center of Mass ($\text{CoM}$)**: if a vertical plumb line dropped from the CoM lands inside the **Support Polygon** (the floor outline enclosing the supporting feet), the robot stands stably. However, as soon as the robot **accelerates**, inertia pulls and twists on its moving body segments—just like the horizontal push a standing passenger feels when a bus suddenly accelerates or brakes. The **Zero Moment Point ($\text{ZMP}$)** is the dynamic balance point on the floor where all horizontal tipping moments caused jointly by **gravity**, **linear acceleration**, and **rotational spin of the body links** cancel out to zero.
* **Simple Everyday Example:**
  Stand upright with both feet flat on the floor. While you stand still, both your CoM projection and your ZMP rest comfortably near the middle of your feet. Now, **without lifting your feet, swing your arms and chest sharply backward—or brake hard at the bottom of a fast squat**. Even at the very first instant—while your **Center of Mass** is still directly over the middle of your shoes—your body's acceleration shifts the pressure under your soles rapidly toward your **toes** or **heels**, and you immediately feel the opposite edge of your shoes wanting to lift off the floor!
  * **ZMP stays inside the Support Polygon:** The floor can counteract both gravity and inertia purely by pushing upward under the soles—the feet remain flat and the robot is **dynamically balanced**.
  * **ZMP crosses outside the Support Polygon:** Because an ordinary floor can only push upward and cannot *pull downward* like glue on a lifting heel or toe, the foot begins to **peel off the ground and tip around its edge**.

#### Option 1 vs. Option 2 (`Motion Source`): Methods, Results & Reliability

Tab 3 offers two complementary ways to evaluate CoM & ZMP stability:

1. **Option 1 — `Completed Dynamic Simulation (MBSolver)`:** Evaluates the recorded full-multibody state history from SimPhant's dynamic time integrator, capturing true 3D foot-floor contact mechanics, **`Compliant PD Servo`** tracking behavior and torque limits, springs/dampers, external forces, and passive limb motion.
2. **Option 2 — `Tab 2 Kinematic Trajectory Preview (Instant Pre-Solve)`:** **Includes full rigid-body inertial dynamics—not just static balancing!** SimPhant sweeps all robot links through your solved Tab 2 trajectory (holding the Base foot—and any **`Pinned Co-Support`** foot—stationary on the floor while carrying non-chain side branches rigidly), numerically differentiates every body's 3D position and rotation over time to obtain **linear and angular velocities and accelerations**, and feeds every body's mass and 3D rotational inertia into the same dynamic ZMP engine used by Option 1.

| Aspect | Option 1: `Completed Dynamic Simulation (MBSolver)` | Option 2: `Tab 2 Kinematic Trajectory Preview` |
| :--- | :--- | :--- |
| **Method & Speed** | Forward multibody time integration of equations of motion, constraints, servos, and 3D contacts (takes seconds to run `Solve`). | Assumed-ideal kinematic motion sweep + numerical differentiation + inverse-dynamics ZMP (**instant—runs in milliseconds** before `Solve`). |
| **Dynamics Considered** | **Full physics:** Gravity, masses, 3D link inertias, linear & angular accelerations, PD servo lag, motor torque clipping ($\pm\tau_{\max}$), unilateral floor contacts, friction, external loads, and free passive limbs. | **Idealized full rigid-body dynamics:** Gravity, masses, 3D link inertias, and **both linear and angular accelerations** along the exact planned trajectory—assuming zero servo lag, glued support feet, and rigidly held side branches. |
| **Comparison of Results** | Provides both theoretical **Dynamic ZMP** and actual **Measured Contact CoP** + per-foot normal loads from the 3D contact manifold. | Matches Option 1 closely (typically within $\sim 0.01\text{–}1\text{ mm}$) whenever support feet stay flat, passive limbs are held (`Hold Undriven Robot Joints`), and motors track without saturating. Diverges if motors clip, PD gains sag, unlocked arms swing, or feet slip/tip. |
| **Reliability & Best Use** | **Definitive engineering verification:** Use for final validation of real PD servo gains, motor limits, floor contact stability, and tipping behavior. | **Fast design filter:** Reliable for tuning waypoints, posture, and maneuver speed in milliseconds *before* running `MBSolver`, but cannot predict servo saturation, contact slip, or post-tipping fall motion. |

#### Tab 3 Upper-Panel Controls & Indicators

* **`Motion Source` (Dropdown):**
  Selects which motion data is evaluated by the stability engine:
  1. **`Completed Dynamic Simulation (MBSolver)`:** Evaluates the recorded full-multibody state history (`simulation_history`) from the most recent `MBSolver` run—capturing true physical contact forces, structural compliance, payloads, and any unactuated limb motion.
  2. **`Tab 2 Kinematic Trajectory Preview (Instant Pre-Solve)`:** Evaluates dynamic whole-body CoM and ZMP **in milliseconds directly from your solved Tab 2 trajectory** *before* running `MBSolver`, enabling fast iterative waypoint tuning. *(For two-legged maneuvers, set the second foot in **`Pinned Co-Support`** so both legs move together in the preview.)*
* **`Floor h₀` (`mm` Editable SpinBox):**
  Sets the elevation $h_0$ of the horizontal ground support plane ($\mathbf{x} \cdot \hat{\mathbf{n}} = h_0$) along the upward anti-gravity normal $\hat{\mathbf{n}} = -\mathbf{g}/\|\mathbf{g}\|$. Automatically populated from static floor contact geometry or the lowest vertex of the selected support feet, and editable if you wish to specify a custom reference floor height.
* **`Auto-Detect Feet & Floor` (Button):**
  Automatically scans the SimPhant scene to check the appropriate **Support Foot Bodies** and compute **`Floor h₀`**:
  * **Mode A (Floor Contact Pairs):** Detects moving bodies that have enabled `ContactPair`s against `Ground` or a static floor body (e.g., `Plane_1`), setting $h_0$ to the static floor surface elevation.
  * **Mode B (Fixed-to-Ground Feet):** Detects moving bodies constrained to `Ground` via enabled `Fixed Joint`s (e.g., `left_ankle_roll_link` and `right_ankle_roll_link`), setting $h_0$ to the lowest sole vertex elevation.
  * **Heuristic Fallback:** Searches for bodies containing `foot` or `ankle_roll` in their name, or selects the lowest moving bodies along $\hat{\mathbf{n}}$.
* **`Show 3D CoM, ZMP & Polygon` (Checkbox):**
  When checked (default), renders synchronized 3D stability overlays directly inside SimPhant's main 3D viewport:
  * **Cyan 3D Sphere & Vertical Plumb Line:** Current whole-body 3D Center of Mass $\mathbf{c}(t)$ and its vertical projection line down onto the floor plane.
  * **Green Floor Loop:** Active 3D convex **Support Polygon $\mathcal{P}(t)$** around the supporting foot soles.
  * **Cyan & Amber Floor Polylines:** Complete ground-plane trajectories of CoM and ZMP over the maneuver.
  * **Color-Coded Floor ZMP Sphere:** Moves dynamically across the floor and changes color automatically by stability margin: **Green** ($\ge 15\text{ mm}$ safe interior), **Amber** ($0 \dots 15\text{ mm}$ marginal near polygon edge), **Red** ($< 0\text{ mm}$ unstable / tipping!), or **Grey** (hidden/unloaded during free-fall flight frames).
  *(Note: These 3D overlays update automatically both when scrubbing **`Inspect Frame`**, when playing back the simulation via SimPhant's main animation controls, and when exporting videos via **`Export Video`**.)*
* **`Analyze CoM & ZMP Stability` (Blue Action Button):**
  Computes the whole-body CoM, centroidal angular momentum $\mathbf{L}_G(t)$, gravito-inertial wrench, ZMP trajectory, frame-by-frame convex support polygons $\mathcal{P}(t)$, and signed edge margins, updating all banners, 2D/time-history charts, and 3D viewport markers.
* **`Support Foot Bodies` (`lstSupportFeet` Checkable List):**
  Lists all moving robot bodies (along with each body's mass in $\text{kg}$, sorted with detected feet at the top). Every checked body contributes its bottom sole vertices to the convex **Support Polygon $\mathcal{P}(t)$**:
  * In **Contact Mode (Mode A)**, a checked foot contributes to $\mathcal{P}(t)$ at frame $t$ only when it is actively bearing normal contact load ($F_{n,\text{foot}}(t) > 1\%\,Mg$) or within $5\text{ mm}$ of the floor—so $\mathcal{P}(t)$ automatically shrinks and expands between double-stance and single-stance phases!
  * In **Fixed-Foot / Preview Mode (Mode B)**, checked feet within $25\text{ mm}$ of the floor plane form the support polygon.
* **`Pre-Flight:` Diagnostic Banner:**
  Live checklist displaying the active **Gravity vector**, auto-detected support mode, selected foot count and mass ratio, a dual-leg **`Pinned Co-Support`** reminder when using Preview mode with two feet, and an informational note if heavy auxiliary foot bodies exceed $15\%$ of total robot mass.
* **Stability Verdict Summary Banner:**
  Color-coded quantitative pass/fail summary across the entire timeline (automatically tagging the active solver actuation mode—e.g., `Last Dynamic Solve — PD Servo`, `Last Dynamic Solve — Kinematic`, or `Last Dynamic Solve — Mixed Kin/PD`):
  * **Green (`[OK] STABLE`):** ZMP stays inside $\mathcal{P}(t)$ at every supported frame with comfortable safety margin; reports minimum signed ZMP margin ($\text{mm}$ and timestamp), minimum static CoM margin ($\text{mm}$), and total robot mass.
  * **Amber (`[CAUTION] MARGINAL` or Flight Frames):** Warns if minimum ZMP margin is positive but thin ($< 15\text{ mm}$ from an edge) or if unloaded free-fall / flight frames ($F_n \le 5\%\,Mg$) occurred (for example, an initial $1\text{ mm}$ air gap before foot touchdown).
  * **Red (`[UNSTABLE — TIPPING]`):** Alerts that ZMP exited the Support Polygon ($\text{Min ZMP Margin} < 0\text{ mm}$), reporting the exact worst-case overshoot distance, timestamp, and number of unstable frames where an unbolted physical robot would tip around its heel, toe, or lateral foot edge.
* **`Inspect Frame` Scrubber (`QSlider`) & `t = ... s | Margin: ...` Readout:**
  Scrubs across every analyzed frame, simultaneously updating the 3D robot posture, 3D CoM/ZMP spheres, 2D Footprint live markers, and vertical time cursor on the history chart.

---

### 3.9 Tab 3 — Lower Panels: 2D Ground Footprint Map & Dynamic Stability Time-Histories

* **Lower-Left Panel (`2D Ground Footprint — Support Polygon, CoM & ZMP [mm]`):**
  An aspect-locked ($1:1$ metric scale) top-down engineering map of the floor plane $(\hat{\mathbf{e}}_1, \hat{\mathbf{e}}_2)$ displaying:
  * **Grey Solid Outlines (`Foot Soles`):** Individual 2D sole perimeters of each checked support foot.
  * **Green Dashed Polygon (`Support Polygon P(t)`):** Active convex support hull at the currently inspected frame $t$.
  * **Blue Curve & Circle (`CoM Projection` / `CoM(t)`):** Path and current floor projection of the whole-body Center of Mass.
  * **Amber Curve, Red `×` Crosses & Diamond (`ZMP Trajectory` / `ZMP(t)`):** Complete dynamic ZMP path on the floor, red `×` markers highlighting every frame where ZMP exits $\mathcal{P}(t)$, and a live diamond marker whose fill color switches between green, amber, and red with the instantaneous margin.
  * **Purple Dashed Curve (`Measured Contact CoP`):** Whenever Mode A floor `ContactPair`s are active, plots the true normal-force-weighted **Center of Pressure** extracted directly from SimPhant's 3D contact manifolds alongside the theoretical ZMP!
* **Lower-Right Panel (`Dynamic Stability Time-Histories`) & `Chart` Selector:**
  Switches the right-hand `pyqtgraph` chart between four diagnostic views (each synchronized with a vertical dashed-dot time cursor):
  1. **`Signed Stability Margin — ZMP & Static CoM [mm]`:** Plots the signed Euclidean distance to the nearest edge of $\mathcal{P}(t)$ for both **Dynamic ZMP** (green solid curve, with red dots below the red dashed $0\text{ mm}$ tipping line) and **Static CoM** (blue dashed curve). Instantly reveals when inertial acceleration causes tipping even while the static CoM looks safe!
  2. **`Sagittal (Forward) — CoM vs Full ZMP vs LIPM & Toe/Heel Bounds [mm]`:** Plots the forward/backward floor coordinate ($X$) of CoM, Point-Mass LIPM ZMP, Full Whole-Body ZMP (including centroidal angular momentum $\dot{\mathbf{L}}_G$), and **Measured Contact CoP** (when floor contacts exist) bounded between the front toe and rear heel polygon limits.
  3. **`Lateral (Sideways) — CoM vs Full ZMP vs LIPM & Left/Right Bounds [mm]`:** Plots the left/right floor coordinate ($Y$) of CoM, LIPM ZMP, Full ZMP, and **Measured Contact CoP** between the left and right outer foot edges.
  4. **`Vertical Ground Reaction Force F_n(t) & Per-Foot Loads [N]`:** Plots total gravito-inertial vertical normal load $F_n(t) = M(g + a_{\text{CoM},n})$ against static weight $Mg$ (dotted reference line), plus individual per-foot normal contact forces $F_{n,\text{foot}}(t)$ whenever Mode A floor `ContactPair`s are present.

---

### 3.10 Live Performance Bar & `.mbd` Project Portability

* **Bottom Live Performance Line:** At the bottom of `RoboticsWindow`, a live monospace green telemetry bar reports real-time rendering frame rate (`FPS`) and per-frame Numba FK, VTK actor matrix, and OpenGL render timings as you drag sliders or scrub trajectories.
* **Saved Waypoints, PD Servo Gains, Dual-Support & ZMP Settings, and Portable Spline `.mbd` Archives:**
  * All **Tab 1 joint limits, `Max Effort`, `Servo Kp`, and `Servo Kd` gains** (along with URDF `<dynamics>` metadata), **`Pinned Co-Support` selection**, **Tab 2 waypoints, `Actuation Mode`, and planner checkboxes**, and **Tab 3 Support Feet / Floor $h_0$ / Contact CoP histories** are saved automatically inside your `.mbd` project file and restored when you reopen the project.
  * Whenever a project uses **`spline(...)`** CSV files (for **`JointMotion`** drivers or **`Force`** actuators), SimPhant stores both the original CSV path and an embedded copy of the CSV inside the `.mbd` archive. When opened on another computer where the external CSV folder does not exist, SimPhant automatically extracts the embedded splines cleanly so your simulation runs anywhere without broken file paths.

---

## 4. Quick-Start Workflows for the Users

### 4.1 Tab 1 Workflow: Interactive FK Posing & Static IK

1. **Load a Robot Model:** Open `Robotic_Arm_abb_irb1600.mbd` (via `File → Load Project`) or import any `.urdf` robot (via the **`Import URDF`** button in the **Robotic** toolbar tab).
2. **Open the Workbench:** Go to the **Robotic** tab in the top toolbar and click **`Robotic_IK`**.
3. **Verify the Chain:** Notice that SimPhant has automatically selected `base_link` as the Base Body, `link_6` as the End-Effector Body, and `tool0` as the TCP Reference Frame.
4. **Explore Forward Kinematics (FK):** Drag any **Interactive Pose Slider** in the Joint Table and watch the robot links, joints, and `Current TCP Pose` coordinates update live in the 3D viewport.
5. **Solve Inverse Kinematics (IK):**
   * Click **`Copy Current TCP → Target`**.
   * Change the Target `X`, `Y`, or `Z` coordinate (for example, subtract `150 mm` from `X` and add `200 mm` to `Y`), or check **`Live Interactive IK`** and scroll the spinbox arrows.
   * Click **`Solve IK & Apply Pose to Robot`** (and optionally **`Create Visual Target RF at Target Pose`** to see the target frame in 3D).
6. **Return Home Anytime:** Click **`Reset to Initial Pose`** or **`Zero All (q = 0)`** to return the robot to its starting configuration.

---

### 4.2 Tab 2 Workflow: Multi-Waypoint Trajectory Planning & Inverse-Dynamics Torque Check

![](media/20261122_robotics_arm_waypoints.png)

1. **Define Waypoints:**
   * Pose the robot using Tab 1 (either FK sliders or IK targets), then switch to **`2. Trajectory Planner & Motions`** and click **`+ Add Current Pose`** for each checkpoint—or select existing target Reference Frames (`IK_Target_1`, `IK_Target_2`, ...) in the dropdown and click **`+ Add RF`**.
   * Adjust the **`Time t (s)`** column (e.g., `0.0 s`, `1.5 s`, `3.0 s`, `4.5 s`) and choose **`Linear TCP (MOVEL)`** for straight-line tool paths or **`Joint-Space (MOVEJ)`** for fast point-to-point moves.
2. **Solve & Preview Kinematically:**
   * Choose a **`Timing Profile`** (`Quintic Rest-to-Rest` for stops at waypoints, or `Continuous C² Spline` for smooth pass-through motion) and click **`1. Solve Trajectory IK & Preview 3D Path`**.
   * Inspect the cyan 3D path and orange waypoint spheres in the viewport, drag the **Timeline Scrubber** or click **`▶ Play Preview`**, and inspect `Planned Joint Positions`, `Planned Joint Velocities`, and `Planned TCP Tracking Error` in the plot on the right.
3. **Export Spline `JointMotion` Drivers:**
   * Click **`2. Apply to Scene as JointMotions (Spline Drivers)`**. SimPhant snaps the robot to its `Zero All (q = 0)` baseline, writes the per-joint spline CSVs, populates the **Motions** tree node, and synchronizes the main **Simulation Time**.
4. **Run Full Multibody Dynamics & Check Motor Torques:**
   * Verify that the robot's **Base Body** (e.g., `base_link`) is connected to **`Ground`** by an enabled **`Fixed Joint`** (if you just imported a `.urdf` file, add a `Fixed Joint` between `Ground` and `base_link` so the robot base does not fall under gravity).
   * In SimPhant's main toolbar, click **`Solve`** to run the dynamic `MBSolver` (which automatically resets the robot to `Zero All (q = 0)` before integrating gravity, link inertias, payloads, springs, and 3D contacts).
   * Return to Tab 2 of `RoboticsWindow` and click **`Check Peak Torques (Last Solve)`** (or open SimPhant's **`Telemetry`** window) to plot the required motor torques $\tau_k(t)$ in $\text{Nm}$ and verify every joint actuator stays within its rated **`Max Effort`**.

![](media/20261122_robot_waypoints.png)

---

### 4.3 Tab 3 Workflow: Designing & Verifying a Dynamically Balanced Bipedal Squat (Unitree G1)

1. **Configure Grounded Dual-Leg Closure:**
   * Load a bipedal humanoid model (e.g., `g1_23dof_squat.mbd` with both feet constrained to `Ground` via `Fixed Joint`s, or `g1_23dof_squat_contact.mbd` with both feet resting on a static floor plane via `ContactPair`s) and verify that **Gravity** is enabled.
   * Click **`Robotic_IK`**. In the top **Kinematic Chain Definition** bar, set:
     * **`Base Body`:** `right_ankle_roll_link` (or `left_ankle_roll_link`),
     * **`End-Effector`:** `pelvis`,
     * **`TCP Frame`:** `imu_in_pelvis` (or `<End-Effector CoG>`),
     * **`Pinned Co-Support`:** `left_ankle_roll_link` (the opposite grounded foot).
     Notice the summary banner confirms **two** 6-DOF leg chains converging on `pelvis`—both feet will now stay planted on the floor simultaneously!
2. **Plan a Squat-and-Stand Trajectory & Iterate with Instant Preview ZMP:**
   * On **`2. Trajectory Planner & Motions`**, define your pelvis waypoints (for example: `0.0 s` standing home $\rightarrow$ `1.5 s` deep squat with pelvis lowered and pitched slightly forward over mid-foot $\rightarrow$ `3.0 s` return to standing).
   * *Tip for Straight-Legged Starts:* Choosing **`Joint-Space (MOVEJ)`** avoids the sharp initial knee breakaway acceleration that Cartesian `MOVEL` requires when starting from a locked straight knee ($q_{\text{knee}} = 0^\circ$), keeping initial ZMP much closer to mid-foot.
   * Click **`1. Solve Trajectory IK & Preview 3D Path`**—both legs bend symmetrically in the 3D viewport.
   * Switch to **`3. CoM & ZMP Stability`**, click **`Auto-Detect Feet & Floor`**, set **`Motion Source`** to **`Tab 2 Kinematic Trajectory Preview (Instant Pre-Solve)`**, and click **`Analyze CoM & ZMP Stability`**.
   * Check the **2D Ground Footprint** and **Signed Stability Margin** chart: if the ZMP swings too close to the heel (`Min ZMP Margin < 15 mm` or `< 0 mm`), shift your squat waypoint `X` forward by `15–30 mm` (or increase squat duration), re-solve Tab 2, and re-check Tab 3 in less than a second!
3. **Export Full-Body Motions, Run `MBSolver`, and Verify Dynamic ZMP:**
   * Return to **Tab 2**, check **`Hold Undriven Robot Joints (q = 0)`** (so the humanoid's upper-body waist, shoulder, and elbow joints hold posture instead of swinging downward under gravity and kicking ZMP behind the heels!), and click **`2. Apply to Scene as JointMotions (Spline Drivers)`**. SimPhant exports all 12 leg spline drivers plus upper-body holding motions in one click.
   * Click **`Solve`** in SimPhant's main toolbar to run the full multibody dynamic simulation.
   * On **Tab 3**, set **`Motion Source`** to **`Completed Dynamic Simulation (MBSolver)`** and click **`Analyze CoM & ZMP Stability`**. Confirm the green **`[OK] STABLE`** verdict, inspect actuator efforts on **Tab 2 (`Check Peak Torques`)**, and press **Play** in SimPhant's main toolbar to watch the 3D robot squat while the live cyan **CoM plumb line** and green **ZMP floor sphere** track inside the emerald **Support Polygon**!

---

### 4.4 Tab 1–3 Workflow: Torque-Driven Compliant PD Servo Simulation & Tracking Verification

1. **Auto-Tune or Customize Joint PD Gains on Tab 1:**
   * Open your robot model (e.g., `g1_23dof_squat.mbd` or `g1_23dof_squat_contact.mbd`) and launch **`Robotic_IK`**.
   * On **`1. Chain, Joint Limits, FK & IK`**, select a **`PD Gains:`** bandwidth preset (**`Medium (6 Hz)`** is ideal for most articulated arms and humanoids; **`Soft (3 Hz)`** for compliant ground impact; **`Stiff (10 Hz)`** for high-precision tracking) and click **`Auto-Tune PD Gains`**.
   * Inspect the populated **`Servo Kp`** and **`Servo Kd`** columns (alongside **`Max Effort`** and **`Limit On`**), and fine-tune any individual joint if desired.
2. **Export Trajectory as Compliant PD Servos on Tab 2:**
   * Switch to **`2. Trajectory Planner & Motions`**, solve your waypoint trajectory (`1. Solve Trajectory IK & Preview 3D Path`), and check **`Hold Undriven Robot Joints (q = 0)`** if simulating a full humanoid.
   * Set **`Actuation Mode`** to **`Compliant PD Servo (Kp, Kd + Max Effort Limit)`** and click **`2. Apply to Scene as JointMotions (Spline / PD Drivers)`**.
   * *(Optional)* Double-click any exported motion under **Motions** in SimPhant's Model Tree to inspect or tweak its per-joint `PD Servo` parameters (`Kp` in `Nmm/deg`, `Kd` in `Nmm/(deg/s)`, `Max Torque` in `Nmm`, and `Position Limits On`) on the main Properties Dock.
3. **Run `MBSolver` & Inspect Servo Tracking, Saturation, and Contact CoP:**
   * Click **`Solve`** in SimPhant's main toolbar. Because all PD Servo motions inject pure generalized forces/torques with zero KKT motion rows, closed-loop stance legs and ground impacts integrate smoothly without overconstraint.
   * On **Tab 2**, click **`Check Peak Torques (Last Solve)`** to verify motor effort against `Max Effort` (and check whether any joint hit `[CLIPPED] ... (SATURATED)`), then switch **`Plot`** to **`Solved Joint Tracking Error (q_des − q_actual) [deg / mm]`** to verify small dynamic tracking lag (typically `< 1.5°` on a balanced squat).
   * On **Tab 3**, click **`Analyze CoM & ZMP Stability`** to verify **`[OK] STABLE (Last Dynamic Solve — PD Servo)`** and—on floor-contact models—compare the purple dashed **`Measured Contact CoP`** directly against the **`ZMP Trajectory`**.

---

## 5. Mathematical Foundation

### 5.1 Joint Coordinate Definition ($q_k$)
In SimPhant, every joint between `body_i` (parent) and `body_j` (child) stores a local orthonormal triad on each body:

$$\mathbf{F}_i = \begin{bmatrix} \mathbf{a}_i & \mathbf{b}_i & \mathbf{u}_i \end{bmatrix} \in SO(3), \qquad \mathbf{F}_j = \begin{bmatrix} \mathbf{a}_j & \mathbf{b}_j & \mathbf{u}_j \end{bmatrix} \in SO(3)$$

where $\mathbf{u}_i, \mathbf{u}_j$ are the local joint axes and $\mathbf{a}, \mathbf{b}$ span the plane perpendicular to the joint axis. Given the global orientation matrices $\mathbf{A}_i, \mathbf{A}_j \in SO(3)$ and Centers of Gravity $\mathbf{r}_i, \mathbf{r}_j \in \mathbb{R}^3$:

* **Revolute Joint Angle ($q_k = \theta_k \in [-\pi, \pi]\text{ rad}$):**
  Measured via the four-quadrant $\text{atan2}$ projection of body $j$'s reference vector onto body $i$'s joint plane around the global axis $\mathbf{v}_i = \mathbf{A}_i \mathbf{u}_i$:

  $$\theta_k = \operatorname{atan2}\!\Big(\big(\mathbf{v}_i \times (\mathbf{A}_i \mathbf{a}_i)\big) \cdot \mathbf{p}_{\perp},\; (\mathbf{A}_i \mathbf{a}_i) \cdot \mathbf{p}_{\perp}\Big)$$

* **Prismatic Joint Displacement ($q_k = d_k \text{ in m}$):**
  Measured as the signed projection of the anchor-to-anchor vector along the global joint axis $\mathbf{v}_i$:

  $$d_k = \big((\mathbf{r}_j + \mathbf{A}_j \mathbf{s}_j) - (\mathbf{r}_i + \mathbf{A}_i \mathbf{s}_i)\big) \cdot \mathbf{v}_i$$

---

### 5.2 Forward Kinematics (FK) Propagation
Given a joint coordinate vector $\mathbf{q} = [q_1, q_2, \dots, q_{N_{\text{dof}}}]^T$, Forward Kinematics walks sequentially from the **Base Body** ($\mathbf{r}_0, \mathbf{A}_0$) to the **End-Effector Body** ($\mathbf{r}_{\text{ee}}, \mathbf{A}_{\text{ee}}$).

For each step connecting parent $p$ to child $c$ with direction sign $\sigma \in \{+1, -1\}$:
1. **Global Joint Anchor & Axis:**
   $$\mathbf{p}_{\text{anchor}} = \mathbf{r}_p + \mathbf{A}_p \mathbf{s}_p, \qquad \mathbf{u}_{\text{glob}} = \sigma (\mathbf{A}_p \mathbf{u}_p)$$

2. **Child Body Orientation $\mathbf{A}_c$ and CoG Position $\mathbf{r}_c$:**
   * **Revolute Joint:**
     $$\mathbf{A}_c = \mathbf{A}_p \, \mathbf{F}_p \, \mathbf{R}_z(\sigma q_k) \, \mathbf{F}_c^T, \qquad \mathbf{r}_c = \mathbf{p}_{\text{anchor}} - \mathbf{A}_c \mathbf{s}_c$$
     where $\mathbf{R}_z(\theta)$ is the elementary $3 \times 3$ rotation about the local $Z$-axis.
   * **Prismatic Joint:**
     $$\mathbf{A}_c = \mathbf{A}_p \, \mathbf{F}_p \, \mathbf{F}_c^T, \qquad \mathbf{r}_c = \mathbf{p}_{\text{anchor}} + q_k \mathbf{u}_{\text{glob}} - \mathbf{A}_c \mathbf{s}_c$$
   * **Fixed Joint:**
     $$\mathbf{A}_c = \mathbf{A}_p \, \mathbf{F}_p \, \mathbf{F}_c^T, \qquad \mathbf{r}_c = \mathbf{p}_{\text{anchor}} - \mathbf{A}_c \mathbf{s}_c$$

3. **TCP Pose in World Coordinates:**
   Using the constant local offset $(\mathbf{p}_{\text{tcp}}^{\text{loc}}, \mathbf{R}_{\text{tcp}}^{\text{loc}})$ of the TCP relative to the End-Effector body:
   $$\mathbf{p}_{\text{tcp}}(\mathbf{q}) = \mathbf{r}_{\text{ee}} + \mathbf{A}_{\text{ee}} \mathbf{p}_{\text{tcp}}^{\text{loc}}, \qquad \mathbf{R}_{\text{tcp}}(\mathbf{q}) = \mathbf{A}_{\text{ee}} \mathbf{R}_{\text{tcp}}^{\text{loc}}$$

---

### 5.3 Analytical Geometric Jacobian $\mathbf{J}(\mathbf{q})$
To know how small changes in the joints $\Delta \mathbf{q}$ affect the 3D linear and angular position of the TCP, SimPhant assembles the exact $6 \times N_{\text{dof}}$ **Geometric Jacobian matrix**:

$$\begin{bmatrix} \mathbf{v}_{\text{tcp}} \\ \boldsymbol{\omega}_{\text{tcp}} \end{bmatrix} = \mathbf{J}(\mathbf{q}) \, \dot{\mathbf{q}}, \qquad \mathbf{J}(\mathbf{q}) = \begin{bmatrix} \mathbf{J}_v(\mathbf{q}) \\ \mathbf{J}_\omega(\mathbf{q}) \end{bmatrix} \in \mathbb{R}^{6 \times N_{\text{dof}}}$$

For each active joint $k \in \{1, \dots, N_{\text{dof}}\}$ with global unit axis $\mathbf{u}_k$ and global anchor point $\mathbf{p}_k$:
* **If Joint $k$ is Revolute:**
  $$\mathbf{J}_v[:, k] = \mathbf{u}_k \times (\mathbf{p}_{\text{tcp}} - \mathbf{p}_k), \qquad \mathbf{J}_\omega[:, k] = \mathbf{u}_k$$
* **If Joint $k$ is Prismatic:**
  $$\mathbf{J}_v[:, k] = \mathbf{u}_k, \qquad \mathbf{J}_\omega[:, k] = \mathbf{0}_{3 \times 1}$$

---

### 5.4 Task-Space Pose Error & Damped Least-Squares (DLS) IK Solver
Given a desired target TCP position $\mathbf{p}_{\text{target}} \in \mathbb{R}^3$ and target orientation matrix $\mathbf{R}_{\text{target}} \in SO(3)$, the 6D task-space error vector $\mathbf{e}(\mathbf{q}) \in \mathbb{R}^6$ is:

$$\mathbf{e}(\mathbf{q}) = \begin{bmatrix} \mathbf{e}_{\text{pos}} \\ \mathbf{e}_{\text{rot}} \end{bmatrix}, \qquad \mathbf{e}_{\text{pos}} = \mathbf{p}_{\text{target}} - \mathbf{p}_{\text{tcp}}(\mathbf{q})$$

where the orientation error $\mathbf{e}_{\text{rot}} \in \mathbb{R}^3$ depends on the selected **IK Task Mode**:
* **6D Full Pose Mode:** Uses the exact $SO(3)$ logarithmic map (rotation vector) of the relative rotation matrix:
  $$\mathbf{e}_{\text{rot}} = \log_{SO(3)}\!\big(\mathbf{R}_{\text{target}} \, \mathbf{R}_{\text{tcp}}(\mathbf{q})^T\big)$$
* **5D Position + Tool Z-Axis Alignment Mode:** Uses the shortest rotation vector that aligns the current TCP $Z$-axis $\mathbf{z}_{\text{tcp}}$ with the target $Z$-axis $\mathbf{z}_{\text{target}}$:
  $$\mathbf{e}_{\text{rot}} = \frac{\mathbf{z}_{\text{tcp}} \times \mathbf{z}_{\text{target}}}{\|\mathbf{z}_{\text{tcp}} \times \mathbf{z}_{\text{target}}\|} \operatorname{atan2}\!\big(\|\mathbf{z}_{\text{tcp}} \times \mathbf{z}_{\text{target}}\|,\; \mathbf{z}_{\text{tcp}} \cdot \mathbf{z}_{\text{target}}\big)$$
* **3D Position-Only Mode:** Only the top 3 rows ($\mathbf{e}_{\text{pos}}$ and $\mathbf{J}_v$) are solved; orientation is left free.

At each iteration, the solver computes the joint update step $\Delta \mathbf{q}$ using **Damped Least-Squares (Levenberg–Marquardt)**:

$$\Delta \mathbf{q} = \mathbf{J}_W^T \left( \mathbf{J}_W \mathbf{J}_W^T + \lambda_{\text{eff}}^2 \mathbf{I} \right)^{-1} \mathbf{e}_W + \alpha_{\text{null}} \left(\mathbf{I} - \mathbf{J}_W^+ \mathbf{J}_W\right)(\mathbf{q}_{\text{mid}} - \mathbf{q})$$

* **Singularity Robustness ($\lambda_{\text{eff}}$):** Standard Jacobian inverse $\mathbf{J}^{-1}$ blows up to infinity when a robot arm stretches out fully or aligns two wrist axes (*kinematic singularity*). The damping factor $\lambda > 0$ guarantees a smooth, finite joint step everywhere in the workspace.
* **Active-Set Joint Limit Projection:** For every joint whose **`Limit On`** checkbox is checked, if the joint reaches its lower or upper bound ($q_k = q_{\min,k}$ or $q_{\max,k}$) and tries to move further outside its allowed range, it is temporarily frozen in an active set for that iteration, allowing the remaining free joints to redistribute and complete the motion.
* **Null-Space Centering (for Redundant Robots, $N_{\text{dof}} > 6$):** The second term gently biases extra degrees of freedom toward the middle of each joint's stroke $\mathbf{q}_{\text{mid}} = \frac{1}{2}(\mathbf{q}_{\min} + \mathbf{q}_{\max})$ without affecting TCP accuracy.

---

### 5.5 Minimum-Jerk Quintic Rest-to-Rest Trajectory (`Quintic Rest-to-Rest`)
On each segment $[t_m, t_{m+1}]$ of duration $T_m = t_{m+1} - t_m > 0$, define the normalized dimensionless time $\tau = \frac{t - t_m}{T_m} \in [0, 1]$. To guarantee smooth $C^2$ motion with **zero velocity and zero acceleration** at both segment endpoints (preventing infinite inertial torque spikes at $t_m$ and $t_{m+1}$), SimPhant applies the **minimum-jerk 5th-order polynomial**:

$$s(\tau) = 10\tau^3 - 15\tau^4 + 6\tau^5$$

whose time derivatives vanish cleanly at $\tau = 0$ and $\tau = 1$:

$$\dot{s}(\tau) = \frac{30\tau^2(1 - \tau)^2}{T_m}, \qquad \ddot{s}(\tau) = \frac{60\tau(1 - \tau)(1 - 2\tau)}{T_m^2}$$

Depending on the row's selected **`Segment Type`**, $s(\tau)$ drives either Joint Space or Cartesian Space:

* **Joint-Space Segment (`MOVEJ`):**
  After solving IK once for the endpoint $\mathbf{q}_{m+1}$ (with continuous $2\pi$ Revolute angle unwrapping relative to $\mathbf{q}_m$), joint coordinates are interpolated directly:

  $$\mathbf{q}(t) = \big(1 - s(\tau)\big)\,\mathbf{q}_m + s(\tau)\,\mathbf{q}_{m+1}$$

* **Linear Cartesian Segment (`MOVEL`):**
  The desired 3D TCP position moves along an exact straight line while the desired 3D TCP orientation rotates along the shortest geodesic on $SO(3)$ via **Spherical Linear Interpolation (SLERP)**:

  $$\mathbf{p}_{\text{des}}(t) = \big(1 - s(\tau)\big)\,\mathbf{p}_m + s(\tau)\,\mathbf{p}_{m+1}$$

  $$\mathbf{R}_{\text{des}}(t) = \operatorname{SLERP}\!\big(\mathbf{R}_m, \mathbf{R}_{m+1};\, s(\tau)\big) = \mathbf{R}_m \exp_{SO(3)}\!\Big(s(\tau)\,\log_{SO(3)}\!\big(\mathbf{R}_m^T \mathbf{R}_{m+1}\big)\Big)$$

  At every time sample $t_n$, the DLS IK solver is **warm-started** from the immediately preceding joint vector $\mathbf{q}(t_{n-1})$, ensuring rapid convergence and continuous posture tracking without sudden elbow or wrist configuration flips.

---

### 5.6 Continuous $C^2$ Pass-Through Spline Trajectory (`Continuous C² Spline`)
When the robot should pass smoothly *through* interior waypoints $(t_1, \dots, t_{M-2})$ without stopping, SimPhant constructs a globally $C^2$-continuous trajectory across all knots $(t_0, t_1, \dots, t_{M-1})$:

1. **Interior Velocity & Acceleration Estimation:** A clamped $C^2$ cubic spline $\mathbf{c}(t)$ with zero endpoint slope ($\dot{\mathbf{c}}(t_0) = \dot{\mathbf{c}}(t_{M-1}) = \mathbf{0}$) is fitted through all waypoint knots $\mathbf{y}_m$ to extract smooth, curvature-minimizing interior velocities $\mathbf{v}_m = \dot{\mathbf{c}}(t_m)$ and accelerations $\mathbf{a}_m = \ddot{\mathbf{c}}(t_m)$ for $m = 1, \dots, M - 2$.
2. **Clamped Hermite Quintic Construction:** Piecewise 5th-order Bernstein polynomials (`BPoly.from_derivatives`) are assembled so that interior knots match $(\mathbf{y}_m, \mathbf{v}_m, \mathbf{a}_m)$ continuously while the start and end knots satisfy **exact rest boundary conditions**:

   $$\dot{\mathbf{y}}(t_0) = \ddot{\mathbf{y}}(t_0) = \mathbf{0}, \qquad \dot{\mathbf{y}}(t_{M-1}) = \ddot{\mathbf{y}}(t_{M-1}) = \mathbf{0}$$

3. **Antipodal Quaternion Continuity on $SO(3)$:** For Cartesian `smooth_spline` paths, waypoint orientations are converted to unit quaternions $\mathbf{q}_{\text{rot},m} \in S^3$ with hemisphere sign alignment ($\mathbf{q}_{\text{rot},m} \cdot \mathbf{q}_{\text{rot},m-1} \ge 0$ so $\mathbf{q}$ and $-\mathbf{q}$ never cause a $360^\circ$ spin), interpolated with the $C^2$ quintic spline, and continuously re-normalized onto $S^3$ before warm-started IK evaluation:

   $$\mathbf{q}_{\text{unit}}(t) = \frac{\tilde{\mathbf{q}}_{\text{rot}}(t)}{\|\tilde{\mathbf{q}}_{\text{rot}}(t)\|}$$

---

### 5.7 Rheonomic `JointMotion` Export & Inverse-Dynamics Actuator Effort ($\boldsymbol{\tau}$)
Because Forward Kinematics ($\mathbf{R}_z(\sigma_k q_k)$) and the Geometric Jacobian ($\sigma_k \mathbf{A}_p \mathbf{u}_p$) already account for the chain traversal direction $\sigma_k \in \{+1, -1\}$, every coordinate $q_k(t)$ is always expressed directly in the joint's intrinsic `body_i` $\rightarrow$ `body_j` coordinate convention—independent of whether the user traverses the chain from torso to foot ($\sigma_k = +1$) or from a Ground-fixed foot to the pelvis ($\sigma_k = -1$). When you click **`2. Apply to Scene as JointMotions`**, SimPhant resets the mechanism to its deterministic home baseline $\mathbf{q}_0 = \mathbf{0}$ (clamped to active stroke limits) and exports each joint's relative displacement history:

$$f_k(t) = q_k(t) - q_{k,0}$$

Inside SimPhant's dynamic **`MBSolver`**, each `JointMotion` introduces a time-dependent (*rheonomic*) scalar constraint equation enforcing that the physical 3D multibody joint coordinate $p_k(\mathbf{q}_{\text{sys}})$ tracks the spline driver $f_k(t)$:

$$\Phi_{\text{mot},k}(\mathbf{q}_{\text{sys}}, t) = p_k(\mathbf{q}_{\text{sys}}) - \big(p_k(\mathbf{q}_{\text{sys}}(0)) + f_k(t)\big) = 0$$

Differentiating twice with respect to time (with central finite differences for $\dot{f}_k(t)$ and $\ddot{f}_k(t)$ inside the spline compiler and Baumgarte stabilization parameters $\alpha, \beta$) appends the motion Jacobian rows $\mathbf{\Phi}_{q,\text{mot}}$ to SimPhant's full Augmented Index-1 DAE KKT system:

$$\begin{bmatrix} \mathbf{M} & \mathbf{\Phi}_q^T \\ \mathbf{\Phi}_q & \epsilon \mathbf{I} \end{bmatrix} \begin{bmatrix} \ddot{\mathbf{q}}_{\text{sys}} \\ \boldsymbol{\lambda} \end{bmatrix} = \begin{bmatrix} \mathbf{Q}_{\text{ext}} + \mathbf{Q}_v \\ \boldsymbol{\gamma}^* \end{bmatrix}$$

By D'Alembert's principle and the method of Lagrange multipliers, the generalized constraint reaction term $-\mathbf{\Phi}_{q,\text{mot}}^T \boldsymbol{\lambda}_{\text{mot}}$ represents the exact generalized forces exerted by the motion drivers onto the multibody system. Consequently, each solved motion multiplier $\tau_k(t) = \lambda_{\text{mot},k}(t)$ equals the **exact Inverse-Dynamics Actuator Effort**—in **$\text{Nm}$** for Revolute joints and **$\text{N}$** for Prismatic joints—accounting simultaneously for:
* Gravity on all links and end-effector payloads,
* Full 3D link masses, CoG offsets, and $3 \times 3$ rotational inertia tensors ($\mathbf{M}\ddot{\mathbf{q}}_{\text{sys}}$),
* Gyroscopic, Coriolis, and centrifugal coupling terms ($\mathbf{Q}_v$),
* Passive springs, bushings, external forces/torques, and 3D mesh contact reactions ($\mathbf{Q}_{\text{ext}}$).

Finally, clicking **`Check Peak Torques (Last Solve)`** evaluates the motor sizing criterion across the simulated horizon $[0, T_{\text{end}}]$:

$$\tau_{k,\text{peak}} = \max_{t \in [0, T_{\text{end}}]} \big|\tau_k(t)\big| \le \tau_{k,\max}$$

reporting the utilization ratio $\tau_{k,\text{peak}} / \tau_{k,\max}$ for every actuated joint in the robot chain.

---

### 5.8 Dual-Support Kinematic Closure (`Pinned Co-Support` Chain)
When a second grounded support body $B_{\text{co}}$ (for example, the right foot while the left foot is `Base Body` $B_0$ and `pelvis` is `End-Effector` $B_{\text{ee}}$) is selected in **`Pinned Co-Support`**, SimPhant performs a breadth-first graph search from $B_{\text{co}}$ across enabled Revolute, Prismatic, and Fixed joints (excluding $B_0$) to identify the first shared **junction body** $B_J \in \{B_1, \dots, B_{\text{ee}}\}$ on the primary moving chain, constructing a disjoint secondary serial chain $B_{\text{co}} \rightarrow \dots \rightarrow B_J$ with joint coordinates $\mathbf{q}_{\text{co}} \in \mathbb{R}^{N_{\text{co}}}$.

For any primary joint configuration $\mathbf{q}_{\text{prim}}(t)$, Forward Kinematics of the primary chain determines the global 6D pose $\big(\mathbf{r}_J(t), \mathbf{A}_J(t)\big)$ of the junction body $B_J$. Holding $B_{\text{co}}$ fixed in world space requires $\mathbf{q}_{\text{co}}(t)$ to satisfy the exact 6-DOF kinematic loop-closure equation:

$$\mathbf{p}_{\text{FK}}^{\text{co}}\!\big(\mathbf{q}_{\text{co}}(t)\big) = \mathbf{r}_J\!\big(\mathbf{q}_{\text{prim}}(t)\big), \qquad \mathbf{R}_{\text{FK}}^{\text{co}}\!\big(\mathbf{q}_{\text{co}}(t)\big) = \mathbf{A}_J\!\big(\mathbf{q}_{\text{prim}}(t)\big)$$

To guarantee smooth, symmetric posture selection even when a trajectory starts from a singular straight-legged stance ($q_{\text{knee}} = 0$, where URDF limits such as $[-5^\circ, +165^\circ]$ allow a tiny backward hyperextension pocket), SimPhant first solves $\mathbf{q}_{\text{co}}(t_{\text{peak}})$ with multi-start DLS IK at the sample of maximum excursion $\|\mathbf{q}_{\text{prim}}(t) - \mathbf{q}_{\text{prim}}(0)\|$—where knee flexion is large and unambiguous—obtaining the physical branch direction $\Delta \mathbf{q}_{\text{branch}} = \mathbf{q}_{\text{co}}(t_{\text{peak}}) - \mathbf{q}_{\text{co}}(0)$, and then sweeps along the timeline using a branch-guided predictor step before polishing to sub-micrometer closure accuracy.

---

### 5.9 Whole-Body Center of Mass & Centroidal Angular Momentum ($\mathbf{L}_G$)
Let $\mathcal{B}_{\text{mov}} = \{1, \dots, N_b\}$ denote all enabled, non-static moving rigid bodies of the robot, where body $i$ has mass $m_i$, global CoG position $\mathbf{r}_i(t) \in \mathbb{R}^3$, global CoG linear velocity $\mathbf{v}_i(t) \in \mathbb{R}^3$, principal-axes orientation matrix $\mathbf{A}_i(t) \in SO(3)$, principal moments of inertia $\mathbf{I}_i = \operatorname{diag}(I_{xx,i}, I_{yy,i}, I_{zz,i})$, and body-local angular velocity $\boldsymbol{\omega}_{i,\text{loc}}(t) \in \mathbb{R}^3$.

1. **Total Robot Mass, Whole-Body CoM Position $\mathbf{c}(t)$, Velocity $\mathbf{v}_{\text{CoM}}(t)$, and Acceleration $\mathbf{a}_{\text{CoM}}(t)$:**

   $$M = \sum_{i=1}^{N_b} m_i, \qquad \mathbf{c}(t) = \frac{1}{M} \sum_{i=1}^{N_b} m_i \mathbf{r}_i(t), \qquad \mathbf{v}_{\text{CoM}}(t) = \frac{1}{M} \sum_{i=1}^{N_b} m_i \mathbf{v}_i(t), \qquad \mathbf{a}_{\text{CoM}}(t) = \frac{d\mathbf{v}_{\text{CoM}}}{dt}$$

2. **Whole-Body Centroidal Angular Momentum $\mathbf{L}_G(t)$ and Torque Rate $\dot{\mathbf{L}}_G(t)$:**
   Summing both the orbital momentum of each link's CoG relative to $\mathbf{c}(t)$ and each link's rotational spin angular momentum in global coordinates gives:

   $$\mathbf{L}_G(t) = \sum_{i=1}^{N_b} \Big[ \big(\mathbf{r}_i(t) - \mathbf{c}(t)\big) \times m_i \big(\mathbf{v}_i(t) - \mathbf{v}_{\text{CoM}}(t)\big) + \mathbf{A}_i(t) \big(\mathbf{I}_i \boldsymbol{\omega}_{i,\text{loc}}(t)\big) \Big], \qquad \dot{\mathbf{L}}_G(t) = \frac{d\mathbf{L}_G}{dt}$$

   Including $\dot{\mathbf{L}}_G(t)$ is essential for humanoid and multi-link robots: rapid torso pitching or swinging arms generate substantial tipping moments on the feet even if the point-mass CoM itself barely translates!

---

### 5.10 Gravito-Inertial Wrench, Zero Moment Point (ZMP), and Point-Mass LIPM
Given the active scene gravity vector $\mathbf{g} \in \mathbb{R}^3$ ($\|\mathbf{g}\| > 0$), SimPhant constructs a right-handed orthonormal ground basis $(\hat{\mathbf{e}}_1, \hat{\mathbf{e}}_2, \hat{\mathbf{n}})$ with upward floor normal $\hat{\mathbf{n}} = -\mathbf{g}/\|\mathbf{g}\|$ and $\hat{\mathbf{e}}_1 \times \hat{\mathbf{e}}_2 = \hat{\mathbf{n}}$, and defines the horizontal support plane $\Pi_{\text{floor}} = \{\mathbf{x} \in \mathbb{R}^3 : \mathbf{x} \cdot \hat{\mathbf{n}} = h_0\}$.

By the global Newton–Euler equations of motion, the total resultant ground reaction force $\mathbf{F}_{\text{GI}}(t)$ that the floor must exert on the robot to support gravity and drive acceleration $\mathbf{a}_{\text{CoM}}(t)$ is:

$$\mathbf{F}_{\text{GI}}(t) = M \big(\mathbf{a}_{\text{CoM}}(t) - \mathbf{g}\big), \qquad F_1 = \mathbf{F}_{\text{GI}} \cdot \hat{\mathbf{e}}_1, \quad F_2 = \mathbf{F}_{\text{GI}} \cdot \hat{\mathbf{e}}_2, \quad F_n = \mathbf{F}_{\text{GI}} \cdot \hat{\mathbf{n}}$$

Let $c_1 = \mathbf{c} \cdot \hat{\mathbf{e}}_1$, $c_2 = \mathbf{c} \cdot \hat{\mathbf{e}}_2$, $\Delta h = \mathbf{c} \cdot \hat{\mathbf{n}} - h_0$ be the CoM coordinates relative to the floor plane, and $\dot{L}_1 = \dot{\mathbf{L}}_G \cdot \hat{\mathbf{e}}_1$, $\dot{L}_2 = \dot{\mathbf{L}}_G \cdot \hat{\mathbf{e}}_2$. The **Zero Moment Point** $\mathbf{p}_{\text{ZMP}}(t) = u_1 \hat{\mathbf{e}}_1 + u_2 \hat{\mathbf{e}}_2 + h_0 \hat{\mathbf{n}} \in \Pi_{\text{floor}}$ is defined as the unique point on the floor about which the horizontal components of the resultant ground reaction moment vanish ($\mathbf{M}_{\text{floor}} \cdot \hat{\mathbf{e}}_1 = \mathbf{M}_{\text{floor}} \cdot \hat{\mathbf{e}}_2 = 0$, leaving only vertical spin friction torque $M_n$):

$$\big(\mathbf{c}(t) - \mathbf{p}_{\text{ZMP}}(t)\big) \times \mathbf{F}_{\text{GI}}(t) + \dot{\mathbf{L}}_G(t) = M_n \, \hat{\mathbf{n}}$$

Expanding the $\hat{\mathbf{e}}_1$ and $\hat{\mathbf{e}}_2$ components yields the exact **Full Whole-Body ZMP** coordinates (alongside the classical **Point-Mass Linear Inverted Pendulum Model / LIPM** approximation obtained when $\dot{\mathbf{L}}_G = \mathbf{0}$):

$$u_{1,\text{LIPM}}(t) = c_1(t) - \frac{\Delta h(t)\, F_1(t)}{F_n(t)}, \qquad u_{2,\text{LIPM}}(t) = c_2(t) - \frac{\Delta h(t)\, F_2(t)}{F_n(t)}$$

$$u_{1,\text{ZMP}}(t) = u_{1,\text{LIPM}}(t) - \frac{\dot{L}_2(t)}{F_n(t)}, \qquad u_{2,\text{ZMP}}(t) = u_{2,\text{LIPM}}(t) + \frac{\dot{L}_1(t)}{F_n(t)}$$

* **Flight / Unloaded Phase Guard:** Whenever the vertical normal reaction drops below $5\%$ of static weight ($F_n(t) \le 0.05\,M\|\mathbf{g}\|$, such as during jumping or an initial free-fall air gap prior to foot contact), the ground plane carries no meaningful normal load and ZMP is undefined (`NaN`, flagged explicitly as `FLIGHT`).

---

### 5.11 Convex Support Polygon $\mathcal{P}(t)$ and Signed Tipping Margin
For each checked support foot body $f$, SimPhant extracts the 3D perimeter vertices of its bottom sole, transforms them into global floor coordinates $(u_1, u_2)$ at frame $t$, filters active stance feet (requiring $F_{n,f}(t) > 0.01\,M\|\mathbf{g}\|$ or sole clearance $\le 5\text{ mm}$ in Contact Mode, or clearance $\le 25\text{ mm}$ in Fixed-Foot / Preview Mode), and computes the counter-clockwise 2D **Convex Hull** via Andrew's $O(K \log K)$ Monotone Chain algorithm:

$$\mathcal{P}(t) = \operatorname{ConvHull}_{2\text{D}}\!\left( \bigcup_{f \in \mathcal{F}_{\text{active}}(t)} \mathcal{V}_{\text{sole},f}(t) \right) = \big(\mathbf{v}_1, \mathbf{v}_2, \dots, \mathbf{v}_M\big)$$

Given any 2D floor point $\mathbf{u} = (u_1, u_2)$—either $\mathbf{u}_{\text{ZMP}}(t)$ or $\mathbf{u}_{\text{CoM}}(t)$—let $d_{\min}(\mathbf{u}, \partial\mathcal{P}) = \min_{m=1,\dots,M} \operatorname{dist}\!\big(\mathbf{u}, \overline{\mathbf{v}_m \mathbf{v}_{m+1}}\big)$ denote the shortest Euclidean distance from $\mathbf{u}$ to all polygon edges $\overline{\mathbf{v}_m \mathbf{v}_{m+1}}$. Using the 2D edge cross-product test $(\mathbf{v}_{m+1} - \mathbf{v}_m) \times (\mathbf{u} - \mathbf{v}_m) \ge 0 \;\forall m$ to determine interior membership, the **Signed Stability Margin** is defined as:

$$m_{\text{ZMP}}(t) = \begin{cases} +\,d_{\min}\!\big(\mathbf{u}_{\text{ZMP}}(t),\, \partial\mathcal{P}(t)\big) & \text{if } \mathbf{u}_{\text{ZMP}}(t) \in \mathcal{P}(t) \quad \text{(\textbf{Dynamically Stable})}, \\[4pt] -\,d_{\min}\!\big(\mathbf{u}_{\text{ZMP}}(t),\, \partial\mathcal{P}(t)\big) & \text{if } \mathbf{u}_{\text{ZMP}}(t) \notin \mathcal{P}(t) \quad \text{(\textbf{Unstable — Foot Tipping})}. \end{cases}$$

When $m_{\text{ZMP}}(t) > 0$, a physical unilateral floor can produce the exact required reaction wrench without foot rotation, and $m_{\text{ZMP}}(t)$ gives the exact safety distance (in $\text{mm}$) to the closest tipping edge. When $m_{\text{ZMP}}(t) < 0$, a Fixed-to-Ground model must rely on artificial downward tensile Moments at the ankle `Fixed Joint`, whereas an unbolted contact robot will begin rotating about the violated sole edge.

---

### 5.12 Compliant Joint PD Servo Actuation, Mechanical End-Stops, and Auto-Tuning
When **`Actuation Mode`** is set to **`Compliant PD Servo`**, exported `JointMotion`s do **not** append rheonomic constraint rows to $\mathbf{\Phi}_q$. Instead, at every ODE evaluation $t$, `MBSolver` measures each joint's unwrapped relative displacement $\Delta q_k(t)$ and relative velocity $\dot{q}_k(t)$ and injects virtual-work-conjugate motor and end-stop efforts directly into the generalized force vector $\mathbf{Q}$:

1. **Bounded PD Control Law & Mechanical Stroke End-Stops:**
   Given spline target $f_k(t)$ and $\dot{f}_k(t)$ (clamped to the relative stroke bounds $[\Delta q_{\min,k}, \Delta q_{\max,k}] = [q_{\min,k} - q_{k,0},\; q_{\max,k} - q_{k,0}]$ when `Limit On` / `Position Limits On` is active):

   $$\tau_{\text{cmd},k}(t) = K_{p,k}\big(q_{\text{des},k}(t) - \Delta q_k(t)\big) + K_{d,k}\big(\dot{q}_{\text{des},k}(t) - \dot{q}_k(t)\big)$$

   $$\tau_{\text{motor},k}(t) = \operatorname{clip}\!\big(\tau_{\text{cmd},k}(t),\; -\tau_{\max,k},\; +\tau_{\max,k}\big) \qquad (\text{for } \tau_{\max,k} > 0)$$

   If external loads drive $\Delta q_k(t)$ past $[\Delta q_{\min,k}, \Delta q_{\max,k}]$ when limits are enabled, an unilateral mechanical stop reaction $\tau_{\text{stop},k}(t)$ with reduced-inertia-matched stiffness $K_{\text{stop},k}$ and $C^0$ penetration-ramped damping $C_{\text{stop},k}$ arrests the joint smoothly at its physical stop, while `motion_lambda_history` records the pure motor effort $\tau_{\text{motor},k}(t)$.

2. **Topology-Aware Inertia & Gravity Auto-Tuning (`Auto-Tune PD Gains`):**
   For a selected closed-loop natural frequency $f_n \in \{3, 6, 10\}\text{ Hz}$ ($\omega_n = 2\pi f_n$, critical damping $\zeta = 1.0$), SimPhant identifies all grounded or floor-contact **stance anchors** ($\mathcal{A}_{\text{stance}}$, count $N_s = |\mathcal{A}_{\text{stance}}|$) so closed multi-leg loops are partitioned cleanly without looping through opposite legs:
   * Using parallel-axis inertia summation over downstream load bodies $(b, w_b)$ (where shared upper-body links carry weight $w_b = 1/N_s$), SimPhant computes both the **effective load inertia** $I_{\text{load},k}$ and **gravitational inverted-pendulum toppling stiffness** $K_{\text{grav},k} = \sum_b w_b m_b \|\mathbf{g}\| d_{\perp,b}$.
   * Proportional stiffness $K_{p,k}$ combines natural-frequency sizing ($I_{\text{load},k}\omega_n^2$), actuator saturation scaling ($\tau_{\max,k} / \theta_{\text{sat}}$), and a strict static stability floor ($K_{p,k} \ge 4.5\,K_{\text{grav},k}$) so standing humanoids never sag or topple like under-stiffened inverted pendulums.
   * Derivative damping $K_{d,k} = 2\zeta\sqrt{I_{\text{eff},k}\,K_{p,k}}$ is bounded against each joint's pose-invariant 1-hop minimum modal inertia $I_{\text{modal,min},k}$ whenever a fixed-step explicit integrator (`CustomRK4`, step $\Delta t$) is active ($K_{d,k} \le I_{\text{modal,min},k}/\Delta t$, $K_{p,k} \le 1.2\,I_{\text{modal,min},k}/\Delta t^2$), preventing numerical high-frequency chatter across all limb postures.

---

### 5.13 Measured Floor Contact Center of Pressure ($\text{CoP}$) vs. Theoretical ZMP
When a legged robot is simulated in **Mode A (Floor `ContactPair`s)**, SimPhant's narrow-phase contact solver evaluates the normal force $F_{n,m} = \max(0, F_{\text{spring},m} + F_{\text{damp},m}) \ge 0$ at every 3D contact manifold point $\mathbf{p}_m \in \mathbb{R}^3$ across all active foot-floor contact pairs. Accumulating the normal-force-weighted contact moment inside the Numba contact kernel yields the exact **Measured Contact Center of Pressure**:

$$\mathbf{p}_{\text{CoP}}(t) = \frac{\sum_{c \in \mathcal{C}_{\text{feet}}} \sum_{m \in \mathcal{M}_c(t)} F_{n,m}(t)\,\mathbf{p}_m(t)}{\sum_{c \in \mathcal{C}_{\text{feet}}} \sum_{m \in \mathcal{M}_c(t)} F_{n,m}(t)}, \qquad \mathbf{u}_{\text{CoP}}(t) = \begin{bmatrix} \mathbf{p}_{\text{CoP}}(t) \cdot \hat{\mathbf{e}}_1 \\ \mathbf{p}_{\text{CoP}}(t) \cdot \hat{\mathbf{e}}_2 \end{bmatrix}$$

Because $F_{n,m}(t) \ge 0$ and every contact point $\mathbf{p}_m(t)$ lies physically on the foot sole, $\mathbf{u}_{\text{CoP}}(t)$ is guaranteed by convexity to lie inside $\mathcal{P}(t)$ at all contact frames:
* **Balanced Stance ($m_{\text{ZMP}}(t) > 0$):** Full foot contact is maintained and $\mathbf{u}_{\text{CoP}}(t) \approx \mathbf{u}_{\text{ZMP}}(t)$ (agreeing within $< 1\text{ mm}$ once contact transients settle).
* **Edge Tipping ($m_{\text{ZMP}}(t) < 0$):** Unilateral contact cannot produce tensile downward forces, so $\mathbf{u}_{\text{CoP}}(t)$ pins onto the physical heel/toe boundary $\partial\mathcal{P}(t)$ while $\mathbf{u}_{\text{ZMP}}(t)$ moves outside $\mathcal{P}(t)$, directly visualizing incipient foot rotation.


