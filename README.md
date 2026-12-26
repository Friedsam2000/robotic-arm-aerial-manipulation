# Robotic arm for dual-arm aerial manipulation

A lightweight robotic arm with four degrees of freedom, mostly 3D printed, designed as one of the two arms of a
planned unmanned aerial vehicle (UAV) for dual-arm aerial manipulation. The arm is the subject of Samuel
Zeitler's master's thesis "Towards Dual-Arm Aerial Manipulation: An Exploration in Robotic Arm Design"
(M.Sc. Mechatronics and Robotics, Chair of Autonomous Aerial Systems, Technical University of Munich,
supervisor Prof. Markus Ryll, submitted 25 May 2024). The thesis builds on earlier work by students in the
same project, a blueprint by J. Sindermann and a first prototype from Samuel's own semester thesis (see
[Background](#background)), and redesigns the arm in hardware and software. This repository holds the
thesis, the CAD model, the 3D-printing profiles and the MATLAB software of the arm.

![The finished prototype (thesis, Fig. 4.1)](media/arm_prototype_photo.jpg)

Demo video: https://www.youtube.com/watch?v=VJjeDxEc2eg

## Background

The project started in 2021 at the Chair of Autonomous Aerial Systems. Its aim is a UAV prototype carrying two
robotic arms, developed by one student at a time. Up to 2024 the work came in three steps:

1. 2021: J. Sindermann set the requirements, the kinematics and the first mechanical blueprint of the arm in
   his semester thesis.
2. 2023: Samuel Zeitler built the first working prototype from that blueprint and started the MATLAB software
   in his semester thesis ("Development of a Robotic Arm Towards Aerial Manipulation"). The prototype worked
   but had significant flaws, among them a shoulder joint whose bevel gears often separated during dynamic
   tests.
3. 2024: the master's thesis redesigns the arm, rewrites and extends the software and tests the result.

The kinematic parameters (joint order and link lengths) come from Sindermann's work and stayed the same in all
three steps.

## The arm

The figures below are taken from the master's thesis.

| Joint | Motion | Drive | Software limit |
| --- | --- | --- | --- |
| 1, 2 | Shoulder, two degrees of freedom | Two servos, each through a reduction gear train (ratio 2.5) into a bevel-gear differential; total ratio 5 | 45° each way |
| 3 | Yaw of the middle link | Direct drive through a 3D-printed plain bearing made of four parts | 315° each way |
| 4 | Elbow | Servo in the middle link, belt drive with a ratio of about 2.5 | 150° each way |

- Kinematics: rotation order y-x-z-x in global coordinates; link lengths 0.31 m (shoulder to elbow) and
  0.22 m (elbow to tool point), about the length of a human arm from shoulder to wrist.
- Actuators: four Dynamixel XH430-W210-T servos on one serial bus, connected to the PC through a ROBOTIS U2D2
  USB-to-serial adapter. The servos run their own velocity control loop (about 1 kHz); the main controller on
  the PC computes joint velocities in MATLAB (about 50 Hz).
- Structure: carbon fibre tubes as links. The other components, gears and axes included, are mostly printed
  in PETG on a home-scale printer (Creality Ender 3 S1 Pro); the belt, the servos and the tubes are bought.
  The axes turn in holes of the printed parts, which act as plain bearings. Heavy parts sit close to the
  base, and the elbow servo drives the elbow by belt from the middle link.
- Changes from the first prototype: larger bevel gears and reinforced side braces in the shoulder, printed axes
  (instead of milled aluminium) with a LEGO-inspired shaft-hub connection, PETG instead of PLA, and a
  simpler assembly in four groups that are built separately.
- Mass: 951 g without the mounting plate and without an end effector (none has been built yet). The
  requirement was at most 1 kg for the whole arm, including an end-effector module of up to 0.1 kg.
- The arm currently stands upright on a table, held by screw clamps. On the UAV it is meant to hang from the
  same mounting plate.

<p>
  <img src="media/arm_cad_render.png" alt="CAD render of the arm (thesis, Fig. 2.2)" width="330">
  <img src="media/shoulder_joint_cad_render.png" alt="Shoulder joint with the bevel-gear differential (thesis, Fig. 2.3)" width="420">
</p>

## Test results

Both tests are described in chapter 4 of the thesis.

**Motion accuracy.** In the flight lab of the chair, infrared markers on the end effector were tracked by the
motion-capture system while the arm followed a circle of 30 cm diameter in 10 s. The deviation between the
arm's own estimate of its end-effector position (from the servo angles and the kinematic model) and the
measured position averaged about 1 cm and peaked at 2.5 cm; the average is less than 2 % of the arm length.
The measured circle was rotated by about 4°, which points to the manual zero calibration; most of the
remaining error is attributed to mechanical slack in the shoulder gears.

**Force.** With a force gauge held at the end effector, the arm pushed in four worst-case configurations
until a servo reached its overload state. The maximum forces were 7.05 N, 5.45 N, 4.3 N and 6.15 N, so the
required 3 N was met in all four. The test was run without the 0.2 kg payload of the requirements. The yaw
servo went into overload at 0.95 Nm against a rated stall torque of 2.5 Nm at 12 V; overall the servos
reached only about half of their rated stall torque, so the joint torques from the original design analysis
were not reached. The hardware took the loads without damage, and the shoulder joint stayed intact.

![The arm with motion-capture markers in the flight lab (thesis, Fig. 4.2)](media/arm_flight_lab_mocap_markers.jpg)

**Known limitations** named in the thesis: the MATLAB control loop is limited to about 50 Hz by the overhead
of MATLAB, the operating system, the SDK calls and the USB-to-serial link (about 20 ms pass between reading
the servo angles and commanding new velocities); the zero position is set by hand; the servos deliver less
torque than required; and the shoulder still needs an elastic band for enough clamping force between the
bevel gears. The outlook proposes moving the controller to an embedded system, automatic zero calibration,
a planetary gear in the yaw joint, torque control and work on dual-arm control and on-drone integration.

## Software

The MATLAB software in [`matlab/`](matlab/) is object oriented. It relies on MATLAB's own functions; its only
external library is the ROBOTIS Dynamixel SDK. It has four parts, which match the colours of the UML diagram
below:

- **Virtual robot** (`src/VirtualRobot`): a small coordinate-frame library modelled on the ROS transform
  library (`Frame`, `Link`). `VirtualRobot` builds the arm's kinematic chain and provides forward kinematics,
  a numerical Jacobian (central differences), a singularity check based on the Jacobian's condition number
  and a 3D plot of the arm. `Workspace` computes the reachable workspace by sampling the joint angles within
  their limits; `Trajectory` keeps the recent end-effector path for the plot.
- **Real robot interface** (`src/RealRobot`): `ServoChain` talks to the servos through the Dynamixel SDK
  (open the port, find the servos, set gains, velocity mode and acceleration profile, read angles, command
  velocities). `RealRobot` works on joint level: it converts servo angles into joint angles and joint
  velocities into servo velocities (including the shoulder differential and the elbow belt), sets the zero
  position and caps the joint velocities.
- **Control and planning** (`src/Controller`, `src/Planner`): `NullspaceController` is a task-space PI
  controller on the end-effector position with a feed-forward of the desired velocity. It computes joint
  velocities with the Moore-Penrose pseudoinverse and uses the one redundant degree of freedom in the null
  space to keep the joints near their middle position, away from the joint limits, which it also enforces.
  `PathPlanner` lets the user draw a path in a horizontal slice of the workspace; `TrajectoryGenerator` turns
  a path into time-stamped positions and velocities by spline interpolation.
- **Programs and user interface** (`src/Programs`, `robot.mlapp`): motion tasks are small classes derived
  from the abstract `Program`, with a `setup` and a `loop` method as in an Arduino sketch and a stop
  condition. Included are `SetJoints`, `SetPosition`, `FollowCircle` and `Trajectory2D`. The `Launcher`
  connects the real robot, keeps the virtual robot in sync with it, shows it in a live 3D plot and starts
  programs. `robot.mlapp` is an App Designer control panel for the Launcher: port selection and a connect
  button, a status lamp, readouts of the joint angles and the end-effector position, a torque switch,
  program selection with arguments, Go, Stop, Zero, Init and Demo buttons, a gain slider and motion
  recording. The 3D plot of the arm opens in a separate figure window next to it.

![UML class diagram of the software (thesis, Fig. 3.1)](docs/UML_Diagram.png)

The draw.io source of the diagram is [`docs/robotic_arm_diagram.drawio`](docs/robotic_arm_diagram.drawio).

## Running the code

Details are in [`matlab/README.md`](matlab/README.md). In short, with `matlab/` as the current folder in
MATLAB:

```matlab
% Without hardware: draw a path, then watch the virtual arm follow it
run('src/simulation/followTrajectorySimulation.m')

% With the arm: start the app ...
robot

% ... or use the Launcher directly
addpath('src/Programs')
launcher = Launcher;
launcher.connect('COM3');                            % serial port of the U2D2 adapter
launcher.launchProgram('SetJoints', [0; 0; 0; 90]);  % joint angles in degrees
launcher.disconnect;
```

- **Dynamixel SDK.** The hardware interface needs the C library of the ROBOTIS Dynamixel SDK
  (https://github.com/ROBOTIS-GIT/DynamixelSDK, Apache License 2.0). It is not included here; install it into
  `matlab/src/DynamixelLib` as described in [`matlab/README.md`](matlab/README.md). The simulation runs
  without it.
- **Zero position.** The servo encoders lose their absolute position after a power loss, so `connect` takes
  the current pose as the zero configuration (q = 0). Stand the arm fully vertical before connecting
  ([`media/Robot_Straight.png`](media/Robot_Straight.png)).
- **Platform.** The code was used on Windows (the app lists the serial ports with `serialportlist`, and
  `connect` defaults to `COM3`). Some folder paths in `Launcher.m` and `ServoChain.m` use Windows
  separators, so other systems need these paths adapted and a build of the SDK library for that system.
- **App header image.** The app loads a header image from `matlab/Images/TUM_logo.png`, which is not part of
  this repository. Put any PNG there before starting the app.

## 3D printing and assembly

- All printed parts are PETG, printed on a Creality Ender 3 S1 Pro. The Cura profiles for axles, gears and
  side braces and the printing notes are in [`print/`](print/).
- Orient the axes so that the layers lie perpendicular to the forces they carry. Tight fits between axes and
  gears matter for stability and took several test prints to get right.
- The yaw bearing is greased with silicone grease during assembly. The elbow belt is tensioned with the
  screws on top of the side braces, which lift the elbow axis.
- The arm is built from four groups (base, lower, upper and end-effector group) that are assembled separately
  and then joined. There are no written assembly instructions; the order follows from the CAD model, whose
  parts are organised in these four groups. In the later export,
  [`cad/RoboticArm_AssemblyModules.step`](cad/RoboticArm_AssemblyModules.step), the elbow servo belongs to
  the end-effector group, as in the assembly order of the thesis.

## Repository layout

| Folder | Content |
| --- | --- |
| `thesis/` | Master's thesis 2024 (copy without the signature, rebuilt from its LaTeX source), semester thesis 2023 and their copyright notice |
| `cad/` | Two STEP exports of the 2024 CAD model (27 and 29 April 2024), each with the whole arm |
| `print/` | Cura profiles and notes for the PETG parts |
| `matlab/` | MATLAB software and the App Designer interface |
| `docs/` | UML class diagram (PNG and draw.io source) |
| `media/` | Photos and renders of the arm and the zero-pose sketch |

Links in the thesis point to the earlier development repository, a fork of the Dynamixel SDK. This
repository holds the same 2024 state of the arm's code, CAD model and print profiles, without the SDK.

## Citation

```bibtex
@mastersthesis{zeitler2024dualarm,
  author  = {Zeitler, Samuel Helmut},
  title   = {Towards Dual-Arm Aerial Manipulation: An Exploration in Robotic Arm Design},
  school  = {Technical University of Munich},
  type    = {Master's thesis},
  address = {Munich, Germany},
  year    = {2024}
}
```

The first prototype: S. Zeitler, "Development of a Robotic Arm Towards Aerial Manipulation", semester thesis,
Chair of Autonomous Aerial Systems, Technical University of Munich, 2023.

## License

The parts of this repository are under different licenses:

| Part | License | Text |
| --- | --- | --- |
| Code in `matlab/`: the MATLAB classes and scripts, the App Designer app `robot.mlapp` and the precomputed workspace file | MIT | [`LICENSE`](LICENSE) |
| CAD models in `cad/` | CC BY 4.0 | [`LICENSE-CC-BY-4.0`](LICENSE-CC-BY-4.0) |
| Cura profiles and printing notes in `print/` | CC BY 4.0 | [`LICENSE-CC-BY-4.0`](LICENSE-CC-BY-4.0) |
| Photos, renders and the zero-pose sketch in `media/` | CC BY 4.0 | [`LICENSE-CC-BY-4.0`](LICENSE-CC-BY-4.0) |
| Documentation: the diagrams in `docs/` and the README files | CC BY 4.0 | [`LICENSE-CC-BY-4.0`](LICENSE-CC-BY-4.0) |
| Theses in `thesis/` | All rights reserved, shared for reading | [`thesis/NOTICE.md`](thesis/NOTICE.md) |

To credit CC BY 4.0 material, name the author and the source, for example: Samuel Zeitler, "Robotic arm for
dual-arm aerial manipulation", https://github.com/Friedsam2000/robotic-arm-aerial-manipulation, CC BY 4.0.
The human-readable summary of the license is at https://creativecommons.org/licenses/by/4.0/.

Not covered by these licenses:

- **ROBOTIS Dynamixel SDK.** The hardware interface needs the Dynamixel SDK
  (https://github.com/ROBOTIS-GIT/DynamixelSDK). It is a separate dependency under the Apache License 2.0
  and is not included in this repository.
- **Figures from other sources** that the theses cite belong to their owners (see
  [`thesis/NOTICE.md`](thesis/NOTICE.md)).
- **Servo models.** The three Dynamixel XH430-W210-T servos in the STEP files in `cad/` (parts `Motor1`,
  `Motor2` and `Motor Elbow Joint`) are models of a ROBOTIS product. The CC BY 4.0 license covers the arm's
  own parts, not these servo models.
- **Logos.** The TUM logo and the chair logo on the title page of the master's thesis, and the TUM logo in
  the app screenshots (the preview image stored inside `robot.mlapp` and the app window in
  `docs/UML_Diagram.png` and `docs/robotic_arm_diagram.drawio`), belong to their owners.
