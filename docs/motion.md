---
title: Motion
sidebar_label: Motion
---

With the Translational and Rotational Motion tools, user can define the relative movement or speed over time of two bodies connected by the joints. This can be used, for example, for the robotic arms simulations or similar mechanisms: user defines the relative angular displacement of the arm joint (as a STEP or other function) and solver results the required torque for the actuator in this joint to move on according to the given motion.

![](media/0e9c472d5080120727b96cdae5465ddd.png)

## The Mathematical Foundation

Integrating Kinematic Motion means transitioning from purely scleronomic constraints (timeindependent constraints: $$\Phi ( q ) = \  0$$) to rheonomic constraints (time-dependent):

$$\Phi \left( q , \  t \right) = p ( q ) - f ( t ) = 0$$,

where:

-   $$p ( q )$$ is the actual, physical geometric state (distance or angle) extracted from the bodies' current absolute coordinates $$q$$;
-   $$f ( t )$$ is the user-defined time-dependent function.

The missing velocities and accelerations of the user's motion are instantly calculated automatically by highly accurate Central Finite Differences inside the motion compiler:

Velocity: $$v ( t ) = \frac{f ( t + h ) - f ( t - h )}{2 h}$$

Acceleration: $$a ( t ) = \frac{f ( t + h ) - 2 f ( t ) + f ( t - h )}{h^{2}}$$

Where: $$h = d t$$ is the time step.

Based on the defined Motion Constraints, the Jacobian matrix ($$\Phi_{q}$$) and the velocity/ acceleration right-hand side ($$\gamma^{*}$$) with the Baumgarte Stabilization are updated.

The resulting Lagrange Multiplier (λ) output by the solver for this new Motion Constraint is exactly the required actuator Torque or Force needed to execute the Motion, which is included in the result Telemetry.

## Definition of the Motion

The Motion constraint is defined by the following parameters in the User Interface:

-   Joint: define the Joint to which the Motion constraint is applied. Following Joints are supported: Revolute, Prismatic and Cylindrical.
-   Translational/ Rotational Motion dropdown box: Translational Motion is applicable for the Prismatic and Cylindrical Joints; Rotational Motion is applicable for the Revolute and Cylindrical Joints.
-   Displacement/ Velocity Motion dropdown box.
-   The Motion Function input field: is the user-defined time dependent motion function $$f ( t )$$.

![](media/263b86a68b49b58e17a0292951b0e528.png) ![](media/aa1e775721c6493e4b639cb751b2434b.png) 

![](media/567e7471c1f93323c20f189a2b31124e.png)

Examples of Motion Function:

-   0: the Motion is restricted along this degree of freedom;
-   t\*10: the Motion is proportional to the time.
-   100\*sin(pi\*t): the Body undergoes harmonic oscillations with the angular frequency of π (see the graph below).
    -   Given displacement, mm: $$x ( t ) = 1 0 0 \cdot s i n  ( \pi t )$$
    -   Result speed, mm/s: $$v ( t ) = 1 0 0 \pi \cdot c o s  ( \pi t )$$
    -   Result acceleration, mm/s\^2: $$a ( t ) = - 1 0 0 \pi^{2} \cdot s i n  ( \pi t )$$

![](media/c87bcfe8e2f64533b3a6abd0ef14530e.png)

## Math functions for the Motion definition

The Motion Constraint can be defined as a combination of the math functions of time. Following functions can be directly entered in the input field:

sin(t), cos(t), tan(t), sqrt(t) (Square root), exp(t) (Exponential), abs(t) (Absolute value), pi (the constant π ≈ 3.14159), deg2rad(x) (degrees to radians), rad2deg(x) (radians to degrees).

It is possible to use ‘np.’ to call any standard NumPy math function, for example:

np.cosh(t), np.round(t), np.sign(t), etc.

The full list of the supported math functions:

[https://numpy.org/doc/stable/reference/routines.math.html](https://numpy.org/doc/stable/reference/routines.math.html)

## Custom functions: STEP, IF

Following custom functions are supported in the program:

**STEP function**

The step function changes smoothly between two specified values.

Syntax: step(t; t0; F0; t1; F1)

Example for Translational Motion (mm): step(t; 1; 0; 2; 50)

![](media/369d910f68e5963c78f1e8ecd30d793a.png)

Result: the Body stays at 0mm position until 1 second, then smoothly moves up to 50 mm by 2 seconds. The red curve shows the given motion, the blue curve shows the result speed on the graph.

![](media/34ed319dba7e1a45c8ce6231287bdf0b.png)

The math formula for the \`step\` function is commonly used in computer graphics and mathematics, known as cubic Hermite interpolation or the smoothstep function.

Assuming $$x_{0} < x_{1}$$, the function can be expressed as:

$$
f ( x ) \  = \begin{cases}h_{0} , \  i f \  x \leq x_{0} \\ h_{0} + \left( h_{1} - h_{0} \right) ( 3 - 2 u ) u^{2} , \  i f \  x_{0} < x < x_{1} \\ h_{1} , i f \  x \geq x_{1}\end{cases}
$$

where $$u$$ is the normalized position of $$x$$ between $$x_{0}$$ and $$x_{1}$$:

$$
u = \frac{x - x_{0}}{x_{1} - x_{0}}
$$

**The IF function**

Syntax: if(\<condition\>; \<value if less or equal to 0\>; \<value if greater than 0\>).

Example: if(t-1;0;2)

![](media/5712f6f3f40a3eed2a393be71c46b59f.png)

Result: If t ≤1, output 0. If t \> 1, output 2.

The Body remains stationary until the 1st second, then instantly begins rotating at a speed of 2 radians per second.

![](media/ddd3d68e44caf03ac868d809d075c8a9.png)

Warning: As shown in this example, the function exhibits a discontinuity at t=1, which can lead to an unreliable solution or even solver failure. Therefore, it is preferable to use a STEP function with a smooth parameter transition.

## Read path spline from data file

Motion and force/torque can be defined as a custom spline constructed from a user-specified time series imported from a data file (DAT or CSV). 
 
![](media/20260926_spline_button.png)

‘Spline’ button calls a dedicated spline dialog including ´Browse..´ button for the data file selection and plot window showing the points from the user’s data file with spline connecting these points. 
The path to the spline data file is saved in the Motion (Force/torque) formula bar as following: spline(path\file_name).

![](media/20260926_spline_window.png)

Once the data file is loaded, the interpolator object is prepared (scipy.interpolate.Akima1DInterpolator), so the solver evaluates that interpolator directly at whatever time it needs. The data/CSV files are saved in the MBD project files with the model.

**Following rules are considered for the spline creation:**

1.	For times outside the file range, first value is used before first time, and last value is used after last time.
2.	File values have the same units as the current UI fields:
- Force: N,
- Torque: Nmm,
- Motion displacement: mm or rad depending on translational/rotational mode,
- Motion velocity: mm/s or rad/s depending on mode.

3.	Spline mode is disabled for actuator and e-motor paths.
4.	Data validation of the user data file:
- at least 2 valid rows,
- first numeric column = time, second numeric column = value,
- ignore extra columns,
- skip header rows,
- auto-detect delimiter: comma, semicolon, tab, or whitespace,
- reject or normalize duplicate time values,
- sort by time if needed.

---

## Compliant Joint PD Servo Mode (`PD Servo`)

By default, a `Motion` operates in **`Kinematic Lock`** mode: the joint trajectory $f(t)$ is enforced as an infinitely stiff rheonomic constraint inside the KKT matrix, forcing the joint to follow $f(t)$ with zero compliance regardless of external loads or motor limits.

![](media/Motion_PD_Servo_Mode.png)

When simulating realistic robotics, mechatronic drives, or legged locomotion under gravity and ground contact, you can switch any `Motion` to **`PD Servo`** mode. Instead of locking the joint kinematically, SimPhant drives the joint via a **closed-loop Proportional–Derivative (PD) Servo Actuator** with **motor torque/force saturation** and optional **mechanical position limits (end-stops)**.

### UI Controls on the Motion Panel (`pageMotion`)

Below the `Create Motion` / `Spline` / `Enabled` row on the **Motion** properties panel, the following controls configure the actuation mode:

* **`Kinematic Lock` / `PD Servo` Radio Buttons:**
  * **`Kinematic Lock` (Default):** Enforces exact kinematic tracking $p(q) = f(t)$ via Lagrange multipliers (Inverse Dynamics) and keeps the `PD Servo` parameter box disabled.
  * **`PD Servo`:** Enables the **`PD Servo`** parameter frame (`frmPD_Servo`) and switches the motion to compliant torque/force-driven control in `MBSolver`.
* **Unit Convention in the `PD Servo` Frame (`degrees` & `Nmm` vs. `mm` & `N`):**
  While the `Motion Function` field $f(t)$ uses `rad` (or `deg2rad(...)`) for rotational setpoints, **all angular parameters inside the `PD Servo` frame use `degrees` (`deg`) and `Nmm`** for engineering convenience, and SimPhant automatically converts them to and from internal SI units (`Nm`, `rad`, `s` or `N`, `m`, `s`):

| UI Control | Rotational Joint (`Revolute` / `Cylindrical`) | Translational Joint (`Prismatic` / `Cylindrical`) | Solver SI Conversion & Meaning |
| :--- | :---: | :---: | :--- |
| **`Kp`** | `Kp, Nmm/deg` | `Kp, N/mm` | Proportional servo stiffness gain. Converted to SI via $K_p = K_{p,\text{UI}} \cdot \frac{180}{1000\,\pi}\text{ Nm/rad}$ (rotational) or $K_p = 1000\,K_{p,\text{UI}}\text{ N/m}$ (translational). |
| **`Kd`** | `Kd, Nmm/(deg/s)` | `Kd, N/(mm/s)` | Derivative servo velocity damping gain. Converted to SI via $K_d = K_{d,\text{UI}} \cdot \frac{180}{1000\,\pi}\text{ Nms/rad}$ (rotational) or $K_d = 1000\,K_{d,\text{UI}}\text{ Ns/m}$ (translational). |
| **`Max Torque` / `Max Force`** | `Max Torque, Nmm` | `Max Force, N` | Symmetric actuator saturation limit $\tau_{\max}$ (`Nmm` $\div 1000 \to \text{Nm}$, or `N`). Entering `0` leaves motor effort unlimited. Pre-filled automatically from URDF `<limit effort="..."/>` when available. |
| **`Max Angle` / `Max Stroke`** | `Max Angle, deg` | `Max Stroke, mm` | Upper mechanical joint position bound $q_{\max}$ (`deg` $\to \text{rad}$, or `mm` $\div 1000 \to \text{m}$). Active when **`Position Limits On`** is checked. |
| **`Min Angle` / `Min Stroke`** | `Min Angle, deg` | `Min Stroke, mm` | Lower mechanical joint position bound $q_{\min}$ (`deg` $\to \text{rad}$, or `mm` $\div 1000 \to \text{m}$). Active when **`Position Limits On`** is checked. |
| **`Position Limits On`** | Checkbox (`checked` by default) | Checkbox (`checked` by default) | Enables or disables **`Max Angle/Stroke`** and **`Min Angle/Stroke`**. When **unchecked**, both limit boxes are disabled in the UI and ignored by the solver (allowing unlimited multi-turn rotation). |

*(Note: Unlike `Kinematic Lock` mode, `PD Servo` mode allows non-zero step setpoints at $t = 0$—such as `deg2rad(30)`—without triggering an "instant teleportation" warning, because a step command simply produces a finite, physically bounded motor torque.)*

### Mathematical Foundation of the PD Servo & End-Stops

At every solver evaluation time $t$, SimPhant measures the joint's relative coordinate $\Delta q(t)$ (using continuous multi-turn angle unwrapping for rotational joints so crossing $\pm 180^\circ$ never causes a $2\pi$ jump) and relative joint speed $\dot{q}(t)$ along the joint axis:

1. **Commanded PD Servo Effort $\tau_{\text{cmd}}(t)$:**
   * **Displacement Mode (`Displacement`):** Given target trajectory $q_{\text{des}}(t) = f(t)$ and $\dot{q}_{\text{des}}(t) = \dot{f}(t)$ (clamped to $[q_{\min}, q_{\max}]$ when **`Position Limits On`** is checked):
     $$\tau_{\text{cmd}}(t) = K_p \big(q_{\text{des}}(t) - \Delta q(t)\big) + K_d \big(\dot{q}_{\text{des}}(t) - \dot{q}(t)\big)$$
   * **Velocity Mode (`Velocity`):** Given desired velocity $v_{\text{des}}(t) = f(t)$:
     $$\tau_{\text{cmd}}(t) = K_d \big(v_{\text{des}}(t) - \dot{q}(t)\big)$$
     *(automatically transitioning to position hold at $q_{\min}$ or $q_{\max}$ if `Position Limits On` is active and the joint reaches a stroke bound).*

2. **Actuator Effort Saturation ($\tau_{\max}$):**
   $$\tau_{\text{motor}}(t) = \begin{cases} \operatorname{clip}\!\big(\tau_{\text{cmd}}(t),\; -\tau_{\max},\; +\tau_{\max}\big), & \text{if } \tau_{\max} > 0, \\[4pt] \tau_{\text{cmd}}(t), & \text{if } \tau_{\max} = 0. \end{cases}$$

3. **Unilateral Mechanical Position End-Stops ($\tau_{\text{stop}}$):**
   When **`Position Limits On`** is checked and external gravity or impact forces push $\Delta q(t)$ beyond $[q_{\min}, q_{\max}]$ (for example, when external load exceeds `Max Torque`), SimPhant applies an inertia-matched unilateral mechanical stop reaction $\tau_{\text{stop}}(t)$ with penetration-ramped damping so the joint arrests smoothly at its physical stop without numerical bounce.

4. **Generalized Force Injection & Telemetry:**
   The total joint effort $\tau_{\text{total}}(t) = \tau_{\text{motor}}(t) + \tau_{\text{stop}}(t)$ is injected directly into the generalized force vector $\mathbf{Q}$ as equal-and-opposite virtual-work-conjugate torques/forces on `body_i` and `body_j`—adding **zero** rows to the KKT constraint matrix. In the **Telemetry** post-processor, any PD Servo motion exposes **6 dedicated curves**:
   * `Actuator Torque (Nm)` / `Actuator Force (N)` *(pure motor output, showing flat clipping plateaus at $\pm\tau_{\max}$)*,
   * `Target Angle (deg)` / `Target Position (mm)`,
   * `Actual Angle (deg)` / `Actual Position (mm)`,
   * `Tracking Error (deg)` / `Tracking Error (mm)` ($q_{\text{des}} - \Delta q$),
   * `Actual Angular Velocity (deg/s)` / `Actual Velocity (mm/s)`,
   * `End-Stop Torque (Nm)` / `End-Stop Force (N)`.

### Quick-Start Workflow: Driving a Joint with a Compliant PD Servo

1. **Create or Select a Motion:** Click **`Rotational Motion`** (or **`Translational Motion`**) in the toolbar and click the target **Revolute** or **Prismatic** joint in the Model Tree / 3D Viewport. *(If the joint was imported from URDF, `Max Torque`, `Max Angle`, and `Min Angle` are pre-filled automatically.)*
2. **Enter Target Setpoint or Spline:** Enter a desired motion function in `Edit_MotionFunction`—for example `step(t; 0; 0; 1.0; deg2rad(45))`, a step target `deg2rad(30)`, or load a trajectory via **`Spline`**.
3. **Activate `PD Servo` Mode:** Select the **`PD Servo`** radio button to unlock the servo parameters.
4. **Configure Gains & Limits:** Set **`Kp`** (`Nmm/deg` or `N/mm`), **`Kd`** (`Nmm/(deg/s)` or `N/(mm/s)`), and **`Max Torque, Nmm`** / **`Max Force, N`**. Keep **`Position Limits On`** checked to enforce **`Max`/`Min`** stops, or uncheck it for continuous rotation.
5. **Create / Update & Solve:** Click **`Create Motion`** (or the **`Update`** icon when editing an existing motion), then click **`Solve`**.
6. **Inspect Tracking & Saturation in Telemetry:** Click **`Telemetry`**, select your motion under **Kinematic Motions**, and plot **`Target Angle (deg)`**, **`Actual Angle (deg)`**, **`Tracking Error (deg)`**, and **`Actuator Torque (Nm)`** to inspect dynamic compliance and motor torque clipping.