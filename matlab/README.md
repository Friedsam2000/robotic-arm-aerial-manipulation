# MATLAB software

Written and last used with MATLAB R2023b on Windows 64-bit. The app file declares R2018a as its minimum
release, but the app calls `serialportlist`, which MATLAB added in R2019b, so the app needs R2019b or newer.
As far as a scan of the code shows, it uses base MATLAB only; rotations and kinematics are implemented in
the classes themselves.

## Without hardware

The kinematic simulation needs no servos and no SDK. With `matlab/` as the current folder:

```matlab
run('src/simulation/followTrajectorySimulation.m')
```

The script asks you to draw a path in a 2D slice of the workspace, turns it into a trajectory and lets the
virtual robot follow it with the nullspace controller. On its first run the `Workspace` class loads the
precomputed workspace from `src/VirtualRobot/workspaceObject.mat`; if the file is missing or the joint limits
have changed, it samples the workspace again and saves the file.

## With the arm

1. Install the Dynamixel SDK (see below) into `src/DynamixelLib`.
2. Put any PNG image at `Images/TUM_logo.png` next to `robot.mlapp`. The app loads its header image from that
   path when it builds its window; the original logo is not part of this repository.
3. Connect the servo bus to the PC (the thesis uses a ROBOTIS U2D2 USB-to-serial adapter) and start the app
   with `robot` from this folder, or open `robot.mlapp` in App Designer and press Run. Choose the COM port,
   connect, then pick and run a program.

The app wraps the `Launcher` class, which can also be used directly:

```matlab
addpath('src/Programs')
launcher = Launcher;              % adds the other folders to the path, creates the virtual robot
launcher.connect('COM3');         % opens the port, sets the current pose as zero, enables torque
launcher.launchProgram('SetJoints', [0; 0; 0; 90]);  % joint angles q1..q4 in degrees
% launcher.launchProgram('SetPosition', [x; y; z]);   % end-effector position in mm
launcher.disconnect;
```

`connect` takes the current pose of the arm as the zero configuration q = 0, so the arm has to stand fully
vertical when connecting (see `../media/Robot_Straight.png`); the servo encoders lose their position after a
power loss.

Hardware expected by `RealRobot` and `ServoChain`:

- four Dynamixel XH430-W210-T servos with IDs 1 and 2 (shoulder), 3 (yaw) and 4 (elbow);
- Dynamixel protocol 2.0 at 2,000,000 baud;
- the servos are run in velocity control mode with a time-based acceleration profile.

## Dynamixel SDK (not included)

The hardware interface calls the C library of the ROBOTIS Dynamixel SDK through MATLAB `loadlibrary`:
https://github.com/ROBOTIS-GIT/DynamixelSDK (Apache License 2.0). The code was used with SDK release 3.7.51
(April 2021). The SDK files are not part of this repository.

`ServoChain` expects this layout under `src/DynamixelLib` (taken from the SDK's `c/` folder):

```
src/DynamixelLib/
  c/include/dynamixel_sdk/*.h          headers of the C SDK
  c/build/win64/output/dxl_x64_c.dll   prebuilt library for Windows 64-bit (the code also selects win32, linux and mac builds)
  dynamixel_proto.m                    MATLAB prototype file for loadlibrary
  dxl_x64_c_thunk_pcwin64.dll          thunk library generated together with the prototype file
```

The prototype file and thunk library are generated once by MATLAB. The commented block in the constructor of
`src/RealRobot/ServoChain.m` shows the `loadlibrary` call that creates them (it needs a C compiler that MATLAB
supports, for example MinGW-w64). The folder paths inside `ServoChain.m` and `Launcher.m` use Windows
separators, so on Linux or macOS they have to be adapted, and the library has to be built with the Makefile in
the SDK's `c/build` folder.

Recordings made in the app are saved as `.mat` files in `Recordings/` next to `robot.mlapp`.

## License

The code in this folder is under the MIT License ([`../LICENSE`](../LICENSE)); this README is under CC BY 4.0
([`../LICENSE-CC-BY-4.0`](../LICENSE-CC-BY-4.0)). The Dynamixel SDK is not included and keeps its own license,
the Apache License 2.0.
