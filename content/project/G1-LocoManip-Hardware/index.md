---
type: project
title: G1 Hardware and Teleoperation
summary: A Unitree G1 with a 2-DOF head and grippers, teleoperated with a PICO.
tags:
  - Unitree G1
  - Humanoid
  - Teleoperation
  - ROS 2
  - Dynamixel
  - RealSense
  - GR00T

date: 2026-11-30
weight: 1
draft: false
share: false
video: /videos/g1-locomanip/summary.mp4
links:
  - name: Head control code
    url: https://github.com/Whole-Body-Control-Unitree-G1/G1-Head-Control
    icon: github
    icon_pack: fab
  - name: Teleoperation code
    url: https://github.com/Whole-Body-Control-Unitree-G1/GR00T-WholeBodyControl
    icon: github
    icon_pack: fab
author: Jyothi Swaroop
project_title: 'G1 Loco-Manipulation, Part 1: Hardware and Teleoperation'
---

<!-- The headline video is static/videos/g1-locomanip/summary.mp4 (tools/make_summary_video.sh). featured.gif = teleoperation + inference clips. -->

<style>
/* this post only: plain headings and plain inline code (no lilac, no pink) */
.project-body h3, .project-body h3 code { color: inherit !important; font-style: normal !important; font-weight: 600 !important; }
.project-body code { color: inherit !important; background-color: rgba(127, 127, 127, 0.14) !important; }
/* system diagrams: exactly the width of the text column. Click opens the full-size file. */
.wide-figure { margin: 1.2rem 0 0.4rem 0; padding: 8px; background: #fff; border: 1px solid #d1d5db; border-radius: 10px; width: 100%; box-sizing: border-box; }
.wide-figure img { display: block; width: 100%; height: auto; margin: 0; }
.clip { display: block; width: 100%; border-radius: 8px; }
</style>

-----------------------------------------------------------------
## Overview

The goal of this project is a humanoid robot that walks to a table, reaches for an object, grasps it and lifts it. One learned policy does the full task. The policy sees only camera images and joint positions, and its motion must look natural.

The robot is a **Unitree G1**. The stock robot cannot do this task well. It has no hands that hold an object reliably, and it has only one fixed camera in the torso. Thus the first step was to build the robot that the task needs.

This is Part 1 of 2. [Part 2](../g1-locomanip-sim2real/) collects the data in simulation instead.

### My contributions

- **Hardware.** Assembly of the 2-DOF head (TWIST2 design) on the G1, the grippers and the three cameras, with the drivers and the head control software.
- **Teleoperation.** Three additions to NVIDIA SONIC: head retargeting, parallel gripper control and a stereo view in the headset.
- **First policy.** Demonstrations, fine-tuning of **GR00T** and the first run on the real robot.

[Part 2](../g1-locomanip-sim2real/) describes the simulation, the automatic data collection, the policy that walks and picks, and a first sim2real attempt.

-----------------------------------------------------------------
## Hardware Setup

| Part | Hardware | Function |
|---|---|---|
| Body | Unitree G1, 29 DOF | Legs, waist and two 7-DOF arms |
| Head | 2-DOF neck (yaw and pitch) from TWIST2, two Dynamixel XL330 motors | Points the head camera at the work area |
| Head camera | ZED Mini stereo camera | Main view for the policy; stereo view for the operator |
| End effectors | Two Unitree Dex1-1 parallel grippers, each with an Intel RealSense D405 | Grasp; close view of the object during the grasp |
| Onboard computer | Jetson Orin | Camera drivers, head control, gripper server |
| Teleoperation | PICO headset, two controllers and motion trackers, with NVIDIA SONIC | Whole-body control, grippers and head |

![The G1 with its added hardware: (1) ZED Mini stereo camera, (2) 2-DOF head, (3) wrist cameras, (4) Dex1-1 grippers, (5) Unitree G1](g1_hardware_labeled.jpg)

-----------------------------------------------------------------
## The 2-DOF Head

The torso camera of the G1 points forward and cannot move. At a table, the object is below its view and the arms hide a part of the scene. A head that moves solves this for the policy, and it lets the operator look at the object naturally during teleoperation.

The head is the 2-DOF neck of the open-source [TWIST2](https://yanjieze.com/TWIST2/) project [1], 3D printed from the TWIST2 files without changes. Two **Dynamixel XL330** motors drive the joints through gears, and the ZED Mini camera sits on the pitch joint.

- **Yaw:** approximately 120 degrees to each side.
- **Pitch:** 30 degrees up and 90 degrees down.

<iframe src="/viewers/g1-head/?v=6" title="Interactive 3D model of the 2-DOF head" loading="lazy"
  style="width:100%; height:480px; border:1px solid #d1d5db; border-radius:10px;"></iframe>

*Interactive model: move the two sliders to turn the yaw and pitch joints. Drag in the view to look from a different side. The blue shape shows the field of view of the left camera.*

<p align="center">
  <img src="head_build.jpg" width="420" alt="The 2-DOF head with the ZED Mini camera on the Unitree G1"/>
</p>

*The assembled head on the G1. The orange parts are 3D printed from the TWIST2 files.*

A ROS 2 package, `head_control` ([G1-Head-Control](https://github.com/Whole-Body-Control-Unitree-G1/G1-Head-Control)), drives the motors with the Dynamixel SDK. It receives target angles on `/head/target` and publishes the measured angles on `/head/state`. Two bridge packages connect the head to the PICO headset and send the camera images to the laptop.

-----------------------------------------------------------------
## Parallel Grippers

The end effectors are two **Unitree Dex1-1** parallel grippers, each with an Intel RealSense D405 camera.

- **One degree of freedom.** One motor drives the two fingers. The opening is 90 mm, and it is a linear function of the motor angle (0 to 5.5 rad).
- **Interface.** A gripper server on the Jetson Orin exposes a position command with gains and a motor state at 500 Hz.
- **Command convention.** The policy and the datasets use a normalized command: 0 is open and 1 is closed.

The motor uses joint impedance control with low gains ($k\_p = 5$, $k\_d = 0.2$):

$$\tau = k\_p (q\_{des} - q) - k\_d \dot{q}$$

The close command is the fully closed angle. When an object is between the fingers, the fingers stop on the object, a position error stays, and the motor continues to press with a constant torque. Thus the fingers hold the object firmly but do not crush it, and no force sensor is necessary.

<!-- TODO(media): close photo of a gripper with the D405 mount -->

-----------------------------------------------------------------
## Cameras

The policy uses three camera views.

| Camera | Position | Resolution | Field of view | Use |
|---|---|---|---|---|
| ZED Mini (left eye) | Head | 1280 x 720 | 82 x 52 degrees | Full view of the table and the object |
| RealSense D405 | Left wrist | 848 x 480 | 89 x 58 degrees | Close view during the grasp |
| RealSense D405 | Right wrist | 848 x 480 | 89 x 58 degrees | Close view during the grasp |

<video class="clip" controls playsinline muted loop preload="metadata">
  <source src="/videos/g1-locomanip/three_cameras.mp4" type="video/mp4">
</video>

*The three camera views during a pick, at 2x speed. Near the grasp, the gripper hides the object from the head camera, and the wrist camera has the only clear view.*

The camera drivers run on the Jetson Orin. A bridge node sends the three images to the laptop as one set from the same moment, so that the policy does not see a scene that did not occur.

-----------------------------------------------------------------
## Calibration

Part 2 uses a simulated copy of the robot, and the cameras in simulation must match the real cameras.

- **Intrinsics.** The focal length, image center and lens distortion of each camera were measured with a calibration board and set on the cameras in simulation.
- **Head camera pose.** The head moved through a grid of yaw and pitch angles and took an image of a **ChArUco board** at each angle. This gives the true camera pose for each joint reading.

<p align="center">
  <img src="charuco_head_view.jpg" width="80%" alt="ChArUco board with detected markers, seen from the head camera"/>
</p>

*The ChArUco board from the head camera, with the detected markers.*

| Problem found | Value | Correction |
|---|---|---|
| Yaw scale | True angle = 0.935 x reported angle | Gear ratio corrected in software |
| Pitch offset | 1.5 degrees | Zero position corrected |
| Tilted mount | 19 degrees forward | Loose screws tightened |
| Backlash | About 5 degrees in yaw, 2 degrees in pitch | Stays; it is a property of the gears |

After the corrections, the reported yaw angle agrees with the true angle within 1 percent, and the pitch angle within 0.5 degrees.

A ROS 2 package, `g1_handeye`, does the hand-eye calibration with AprilTags.

<!-- TODO(user): confirm which cameras were hand-eye calibrated in the end (wrist D405s, chest D435i) and the results -->

-----------------------------------------------------------------
## Teleoperation with a PICO Headset

A learned policy needs demonstrations, and for the real robot an operator gives them by teleoperation. The system is **SONIC** [2], the whole-body control framework from NVIDIA. The operator wears a PICO headset, holds the two controllers and wears motion trackers. SONIC converts the operator's pose into an SMPL body model, and one learned policy calculates the joint targets for the full robot, legs included.

<p align="center">
  <img src="sonic_smpl_retarget.jpg" width="90%" alt="SMPL skeleton from the PICO body tracking next to the G1 that follows it"/>
</p>

*Left: the SMPL skeleton from the PICO body tracking. Right: the G1 in simulation follows the skeleton. Image from the SONIC documentation [2].*

<!-- TODO(media): replace with an own recording of the skeleton view next to the real robot, if available -->

The stock SONIC supports the G1 with the Dex3 hands and a fixed head. Three additions were made for this robot.

### Head retargeting

SONIC already calculates the orientation of the operator's neck. A bridge takes this orientation relative to a zero pose, keeps the yaw and pitch angles, and sends them to the head at 50 Hz. A controller button sets a new zero pose.

<p align="center">
  <video src="https://github.com/user-attachments/assets/dfd70f2d-9fb1-436c-9037-9ec9a890800a" width="100%" controls muted playsinline></video>
</p>

*The robot head follows the headset.*

### Gripper control

The analog trigger of each controller gives a value from 0 to 1. The teleoperation server converts it to a motor position for the gripper, and the recorder saves the same value as the gripper action. The dataset format was changed from a 7-dimensional hand action to a 1-dimensional gripper action for each side.

### Egocentric view in the headset

The stereo image of the ZED Mini is shown in the headset: the left image to the left eye and the right image to the right eye. The operator has depth perception and the same view that the policy receives. The image is sent as low-latency H.264, and the sender drops a frame when the Wi-Fi link is behind. The delay to the headset is approximately 70 ms.

<!-- TODO(media): video of a teleoperation session, with the headset view next to the external view -->

-----------------------------------------------------------------
## Recording Demonstrations

<div class="wide-figure"><a href="teleop_data_collection.svg" target="_blank" title="Open the diagram at full size"><img src="teleop_data_collection.svg" alt="Data collection with whole-body teleoperation: the operator's motion goes through the SONIC encoder to a motion token and the decoder moves the robot; head and gripper commands go on separate paths"/></a></div>

*Data flow during a demonstration. Click the diagram to open it at full size.*

SONIC does not send the operator's pose directly to the robot. An **encoder** changes the pose into a **motion token** of 64 values, and a **decoder** changes the token and the robot's state into joint targets for the 29 body joints. The head and gripper commands go on two separate paths.

The recorder saves each demonstration at 50 Hz:

- **Observation:** the three camera images.
- **State:** the joint positions of the body, the grippers and the head.
- **Action:** 68 values: the motion token (64), two gripper commands and two head commands.

The policy thus learns the motion token and not 29 joint targets. The SONIC decoder keeps the task of balance and joint control. A script converts the episodes to the **LeRobot** dataset format.

<p align="center">
  <video controls playsinline muted loop preload="metadata" style="width:72%; border-radius:8px;">
    <source src="/videos/g1-locomanip/data_collection.mp4" type="video/mp4">
  </video>
</p>

*A demonstration recorded with the teleoperation system.*

-----------------------------------------------------------------
## First Policy: Pick and Place with GR00T

The first policy is a test of the full pipeline: demonstrations, training and control of the real robot. The model is **GR00T N1.7** [3], a vision-language-action model from NVIDIA, fine-tuned on the teleoperated demonstrations to predict the 68-value action.

<div class="wide-figure"><a href="groot_inference.svg" target="_blank" title="Open the diagram at full size"><img src="groot_inference.svg" alt="Inference: GR00T N1.7 predicts a chunk of 68-value actions; the SONIC decoder executes the motion token, and the head and gripper commands go directly to the robot"/></a></div>

*Inference. The model takes the place of the operator and the SONIC encoder. Click the diagram to open it at full size.*

1. The model gets the three camera images, the state of the grippers and the head, and a text instruction.
2. It predicts an **action chunk**: 50 steps of the 68-value action, which is 1 second of motion.
3. The motion token goes to the SONIC decoder. The head and gripper commands go directly to the head and the grippers.
4. The robot executes the first 25 steps, then the model predicts a new chunk. Real-time chunking keeps the new chunk consistent with the motion in progress.

The model runs on a workstation with a GPU. The decoder runs at the control frequency on the robot's side, thus the robot stays balanced when a prediction arrives late.

<video class="clip" controls playsinline muted loop preload="metadata">
  <source src="/videos/g1-locomanip/groot_inference_real.mp4" type="video/mp4">
</video>

*The first inference run on the real robot. GR00T N1.7 controls the body, the head and the grippers.*

-----------------------------------------------------------------
## What Comes Next

The pick and place task shows that the hardware, the teleoperation and the training pipeline work together. But each demonstration needs an operator, and the full task also includes walking. It needs many hundreds of demonstrations, and teleoperation does not scale to this number.

[Part 2](../g1-locomanip-sim2real/) describes the answer: a simulated copy of this robot, automatic data collection in simulation, and a first transfer of the trained policy to the real robot.

-----------------------------------------------------------------
## Acknowledgments

Thanks to my advisor, **Prof. Matthew Elwin**, and to **Haoran Lu**, who advised on this project.

-----------------------------------------------------------------
## References

1. **TWIST2**: Scalable, Portable, and Holistic Humanoid Data Collection System. The 2-DOF neck design and its print files. [yanjieze.com/TWIST2](https://yanjieze.com/TWIST2/)
2. **SONIC** (GEAR-SONIC), NVIDIA: whole-body control and teleoperation framework for humanoid robots. [github.com/NVlabs/GR00T-WholeBodyControl](https://github.com/NVlabs/GR00T-WholeBodyControl)
3. **GR00T N1.7** (Isaac GR00T), NVIDIA: vision-language-action foundation model for humanoid robots. [github.com/NVIDIA/Isaac-GR00T](https://github.com/NVIDIA/Isaac-GR00T)
