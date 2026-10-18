| [Rules & Info](https://github.com/SimDynamX/SpaceTeamsPRO/discussions/218) | [Competitor Starter Code (Here)](https://github.com/SimDynamX/STU4-Solution) | [Forum](https://github.com/SimDynamX/SpaceTeamsPRO/discussions/categories/2026-escape-from-phobos) |
| ----- | ----- | ----- |

[Link to Specs and Environmental Model Details section](#vehicle-specs-and-environmental-model-details) 

# STU4 Escape from Phobos - Competitor Python API Information

## How to run the sim

01. Open Space Teams PRO through SpaceCRAFT.exe, and log in.
01. Open **Sim** from the main menu and select the **User made sim** checkbox on the left.
01. Select `Repos/STU4-Sim/STU4_500Rocks.simconf`, then select **Confirm**.

## Where To Add Your Code

Start with:

- `Systems/Controller.py` - the Python file that will be run from the sim config in STU4-Sim.
- `Systems/BasicController.py` - example of main autonomous-controller template.
- `Systems/UserAPI.py` - example of a smaller API-oriented example for reading state and sending commands.

The recommended workflow is to edit the user-code section of `Systems/Controller.py`, below the two large boilerplate markers. Keep the simulator connection boilerplate unchanged.

## Reading Lander State

The common objects are initialized in `BasicController.py`:

```python
this = st.GetThisSystem()
lander = this.GetParam(st.VarType.entityRef, "Lander")
phobos = this.GetParam(st.VarType.entityRef, "Phobos")
target = this.GetParam(st.VarType.entityRef, "Target")
```

Useful state queries include:

```python
state = lander.getLocVelAcc()
location = state.loc_WRT_ExprIn(phobos.GetBodyFixedFrame())
velocity = state.vel_WRT_ExprIn(phobos.GetBodyFixedFrame())
rotation = lander.getRotation()
angular_velocity = lander.getAngVelocity()
mass = lander.getMass()
inertia = lander.getInertiaTensor(lander.GetBodyFixedFrame())
damage = lander.GetParam(st.VarType.double, ["Stats", "Damage"])
```

The target's position can be read in the same frame:

```python
target_state = target.getLocVelAcc()
target_location = target_state.loc_WRT_ExprIn(phobos.GetBodyFixedFrame())
```

Always make frame conversions explicit. The simulation uses Phobos-centered frames for mission geometry and the lander's body-fixed frame for actuator commands.

## Sending Commands

Use the helper already provided by `BasicController.py` or `UserAPI.py`:

```python
SetCommand(linear_acceleration, angular_acceleration)
```

Both arguments are NumPy 3-vectors:

- `linear_acceleration`: m/s^2, expressed in the lander's body frame.
- `angular_acceleration`: rad/s^2, expressed in the lander's body frame.

Example:

```python
linear_acceleration = np.array([0.0, 0.0, 1.0])
angular_acceleration = np.zeros(3)
SetCommand(linear_acceleration, angular_acceleration)
```

Thruster acceleration is limited by each thruster's maximum thrust force. Excessive acceleration commands are capped to within the vehicle's available acceleration.

## Radar And Debris Data

`Systems/Radar.py` publishes noise-aberrated debris observations to the lander. The nearest observations are available through the helper:

```python
debris = GetNearestDebrisLocations(4)
```

Each returned item is a `doubleM3x3` array:

```python
debris_center = item[0, :]          # m, Phobos-fixed-frame coordinates
closest_range = item[1, 0]          # m, range to closest part of debris, with sphere shape assumption
range_rate = item[1, 1]             # m/s, positive is increasing range
radar_diameter = item[1, 2]         # m
```

The array is sorted nearest to furthest distance from vehicle to debris center.

## Controlling the Cameras

`BasicController.py` exposes `TopCamera` and `BottomCamera`. To point a camera, use:

```python
PanTiltCamera(topCamera, yaw_degrees, pitch_degrees)
```

The helper clamps the angles to the camera's supported range. Camera image capture is available through the SpaceTeams camera API and is useful for debugging what the lander can currently see or for building a simple vision-based target detector.

A typical capture flow looks like this:

```python
cameraParams = st.CaptureImageProperties()
cameraParams.nonphys_EV = 12.0
cameraParams.FOV = 60.0
cameraParams.ResolutionX = 512
cameraParams.ResolutionY = 512
image = st.camera.CaptureImageBlocking(topCamera, cameraParams)
```

`st.camera.CaptureImageBlocking` will wait until the image has captured and has been returned from the Unreal client program. This may take hundreds of milliseconds during each call.

## Solution Validity

It is intended for competitors to only change python code in `Controller.py`, and add additional scripts if necessary. Using any library, framework, dataset, or other tool is allowed, as long as you are legally allowed to submit the full source code (or, for example, `pip` package names) to us as part of your submission. We must be able to run your solution code on our own computers to validate your solution. Retrieving debris information through the sim, instead of through the limitations of the radar and the camera, is not allowed. Directly affecting entity motion through functions other than the thruster commands is not allowed. Changing entity physics, scoring, System activation, thruster data, or other sim config / entity config data is not allowed. If you have questions about this, please ask [on the Forum](https://github.com/SimDynamX/SpaceTeamsPRO/discussions/categories/2026-escape-from-phobos).

## Minimal Beeline Example

This example points acceleration toward the target without using radar or obstacle detection:

```python
lander_state = lander.getLocVelAcc()
lander_location = lander_state.loc_WRT_ExprIn(phobosFrame)
lander_velocity = lander_state.vel_WRT_ExprIn(phobosFrame)

target_state = target.getLocVelAcc()
target_location = target_state.loc_WRT_ExprIn(phobosFrame)

to_target = target_location - lander_location
distance = np.linalg.norm(to_target)
if distance > 1.0:
    direction = to_target / distance
    desired_velocity = 10.0 * direction
    acceleration = desired_velocity - lander_velocity
    acceleration = st.frames.FramedVector(acceleration, phobosFrame).ExprIn(landerFrame)
    SetCommand(acceleration, np.zeros(3))
else:
    SetCommand(np.zeros(3), np.zeros(3))
```

This is only a starting point. A competitive controller should account for noisy radar observations, relative velocity, acceleration limits, attitude, debris geometry, fuel usage, and the scoring tradeoff between speed and damage.

---
---

# Vehicle Specs and Environmental Model Details

## Shuttle Geometry

An orthographic, wireframe view of the shuttle is shown below:

<img width="384" height="384" alt="SpaceBuggyWireframe_Ortho" src="https://github.com/user-attachments/assets/64609da4-efe4-445e-89b4-36a396f18dd9" /> <img width="384" height="384" alt="SpaceBuggyWireframe_OrthoFront" src="https://github.com/user-attachments/assets/04f85df9-7255-4957-ad63-531cf38ee310" />
<img width="384" height="384" alt="SpaceBuggyWireframe_OrthoLeft" src="https://github.com/user-attachments/assets/7f39fbe6-9b62-48f0-ace9-588cc892fc0e" /> <img width="384" height="384" alt="SpaceBuggyWireframe_OrthoTop" src="https://github.com/user-attachments/assets/00d6cfca-c433-4aea-97bb-d7e406029d7a" />

Each image is centered on the shuttle's center of mass, and each grid square is 1 $\text{m}^{2}$. The two coordinate frames visible in each image represent the positions of the cameras on the shuttle, and their reference frames are identical to the shuttle body-fixed frame. More information on the cameras can be found in the [Cameras](#cameras) section below.

The shuttle mass properties (expressed in its body-fixed frame) are as follows:

| Quantity | Value | Units | Description |
|:--|:--|:--|:--|
| Mass | 3388.7 | kg | The total mass of the shuttle; this is treated as a constant value that does not change with fuel use. |
| Center of Mass | $\left[ 0 \quad 0 \quad 0 \right]$ | m | The shuttle's center of mass defines its body-fixed frame. |
| Inertia Tensor | $I_{xx} = 3025.8$, $I_{xy} = -171.7$, $I_{xz} = 461.7$, $I_{yy} = 5927.5$, $I_{yz} = 313.6$, and $I_{zz} = 6756.0$ | $\text{kg m}^{2}$ | The inertia tensor of the shuttle; this is also treated as a constant. |

## Shuttle and Spacecraft States

The shuttle position, velocity, orientation, and angular velocity can all be obtained directly from the Space Teams PRO simulation. This data can be treated as the "truth" and there is no need to filter it. If it helps, you can also treat the data as if it came from a very high-quality inertial measurement unit (IMU) with imperceptible bias and noise. Example code for obtaining these states is provided.

The interplanetary spacecraft does not move with respect to Phobos, and hovers roughly a kilometer above the surface. Its exact coordinates can be obtained in a similar manner to the shuttle states, and example code for this is provided as well.

## Debris Field States

Every object within the debris field starts the simulation with a random initial position, velocity, orientation, and angular velocity. While these states cannot be obtained directly at any point during the simulation, the shuttle's radar can obtain estimates for some of these states (see below).

## Space Environment

The competition environment is characterized by the concurrent gravitational pulls of Phobos and Mars. The motion of every object in the simulation&mdash;excluding the interplanetary spacecraft&mdash;is affected by the combined gravitational field of the two bodies. Gravity from the Sun, Deimos (Mars' other moon), and other planets/moons/asteroids is not included. Additionally, solar radiation pressure (SRP) is not modeled.

## Reference Frames

All object states are integrated in the Phobos-fixed reference frame. Since Phobos has a relatively slow rotation period, and since the simulation run time should not exceed several minutes, this reference frame can be treated as inertial. Some states are also provided in the shuttle body-fixed reference frame (e.g., radar outputs). See below for more details.

## Radar

The shuttle's radar accumulates measurements of position, range rate, and diameter for the _N_ nearest pieces of debris. The data is provided in a $3\times3$ matrix of radar outputs $R$ for each piece of debris, as shown below:

$$R = \begin{bmatrix} x & y & z \\
r_{c} & v_{r} & d \\
0 & 0 & 0 \end{bmatrix}$$

The third row of the matrix is not used. Each term in the top two rows is defined as follows:

| Component | Description | Estimate Standard Deviation |
|---|---|---|
| $\left[ x \quad y \quad z \right]$ | The object's center of mass with respect to the shuttle, expressed in the Phobos-fixed reference frame | 2 meters |
| $r_{c}$ | The distance from the shuttle to the closest point on the object | 2 meters |
| $v_{r}$ | The range rate of the object with respect to the shuttle (i.e., the object's speed along the direction away from the shuttle) | 0.02 meters per second |
| $d$ | The average diameter of the object | 5% of the object's true diameter |

## Cameras

The shuttle has two cameras that can be used to obtain images of the surrounding environment in real time. The camera specifications are listed below:

| Camera | Position (meters, shuttle body-fixed frame) | Yaw Limits (degrees, shuttle body-fixed frame) | Pitch Limits (degrees, shuttle body-fixed frame) |
|---|---|---|---|
| Top Camera | $\left[ 1.27 \quad 0 \quad 0.9 \right]$ | $\left[ -89, 89 \right]$ | $\left[ -50, 0 \right]$ |
| Bottom Camera | $\left[ 1.675 \quad 0 \quad -1.025 \right]$ | $\left[ -89, 89 \right]$ | $\left[ 0, 50 \right]$ |

The yaw and pitch of each camera is defined in the body-fixed frame of the shuttle. When a yaw ($\psi$) or pitch ($\theta$) is commanded, the camera's orientation is set as a body-to-camera transformation matrix that is generated from a 3-2-1 Euler angle sequence (with zero roll) as follows:

$$T_{body}^{cam} = \begin{bmatrix} \cos{(\theta)} & 0 & -\sin{(\theta)} \\
0 & 1 & 0 \\
\sin{(\theta)} & 0 & \cos{(\theta)} \end{bmatrix}\cdot\begin{bmatrix} \cos{(\psi)} & \sin{(\psi)} & 0 \\
-\sin{(\psi)} & \cos{(\psi)} & 0 \\
0 & 0 & 1 \end{bmatrix}$$

This means that a positive yaw will turn the camera to the left, and a positive pitch will turn the camera _down_ (which is why the top camera is limited to negative pitches and the bottom camera is limited to positive ones).

# Success, Failure, and Scoring

## Success Criteria
Your run is successful when the crew vehicle reaches the designated safe area near the interplanetary ship. Reaching the safe area stops the clock and ends your run.

Collisions with debris do not disqualify you, but they cause damage that lowers your score. A successful run is one that gets the crew to safety as quickly, cleanly, and efficiently as possible.

## Failure Criteria
There is no pass/fail cutoff in this competition. Every run receives a score, and a poor run simply receives a poor score.

However, a run will end early if the crew vehicle accumulates the maximum allowable damage. When this happens, the mission is over and the run is scored based on distance from the interplanetary ship in place of time. All runs that don't arrive at the interplanetary ship are in a lower score "category" than all runs that do arrive. The exact scoring function may be adjusted by the competition organizers.

Fuel is not limited, and running low or using a lot of fuel will not end your run. It will only reduce your score.

## Scoring
Your score is based on three factors: how fast you reach the safe area, how much damage the vehicle takes, and how much fuel you use. Each is compared against a **nominal** (reference) run.

| Component | Formula | Notes |
|---|---|---|
| **Time Score** | Nominal Time ÷ Your Time | Faster than nominal gives a value above 1.0; slower gives a value below 1.0. |
| **Damage Penalty** | 2 × (Your Damage ÷ Max Damage) | No damage gives 0. Reaching max damage gives 2.0 and ends the run. |
| **Fuel Penalty** | Your Fuel Usage ÷ Nominal Fuel Usage | Less fuel than nominal gives a penalty below 1.0; more gives a penalty above 1.0. |

### Raw Score

`Raw Score = Time Score − Damage Penalty − Fuel Penalty`

A raw score of **0** means you matched the nominal run. Positive is better than nominal; negative is worse.

### Final Score

The raw score is converted to a final score by mapping **−0.5 → 0** and **+0.5 → 100**:

`Final Score = (Raw Score + 0.5) × 100`

A nominal run scores **50**. The final score is **not capped**, so exceptional runs can exceed 100 and very poor runs can fall below 0 (for example, a raw score of −1.0 becomes a final score of −50).

### Example

You reach the safe area in 80% of the nominal time (Time Score = 1.25), take damage equal to 5% of the maximum (Penalty = 0.10), and use 90% of the nominal fuel (Penalty = 0.90).

`Raw Score = 1.25 − 0.10 − 0.90 = 0.25` → **Final Score = 75**
