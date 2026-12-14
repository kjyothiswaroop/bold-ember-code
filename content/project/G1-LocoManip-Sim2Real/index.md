---
type: project
title: Sim2Real Loco-Manipulation
summary: Sim-trained π0.5 policy that walks a humanoid to a table and picks.
tags:
  - Unitree G1
  - Humanoid
  - VLA / pi0.5
  - Isaac Sim
  - Sim2Real
  - Loco-Manipulation

date: 2026-12-10
weight: 1
draft: false
share: false
video: /videos/g1-locomanip2/summary.mp4
links:
  - name: Training and policy server code
    url: https://github.com/Whole-Body-Control-Unitree-G1/openpi/tree/kjs-g1-lerobot-port
    icon: github
    icon_pack: fab
  - name: Real-robot inference code
    url: https://github.com/Whole-Body-Control-Unitree-G1/GR00T-WholeBodyControl/tree/kjs_height_adjust/decoupled_wbc/scripts
    icon: github
    icon_pack: fab
author: Jyothi Swaroop
project_title: 'Sim2Real Loco-Manipulation on a Unitree G1 with π0.5'
---

<!-- DRAFT BASE (2026-12-10). Open items are marked TODO. Numbers come from the study summaries on lamb (eval_runs). -->

<style>
.project-body h3, .project-body h3 code { color: inherit !important; font-style: normal !important; font-weight: 600 !important; }
.project-body code { color: inherit !important; background-color: rgba(127, 127, 127, 0.14) !important; }
.project-main, .project-body, .article-style { overflow: visible !important; }
.wide-figure { margin: 1.2rem 0 0.4rem 0; padding: 8px; background: #fff; border: 1px solid #d1d5db; border-radius: 10px; width: 100%; box-sizing: border-box; }
.wide-figure img { display: block; width: 100%; height: auto; margin: 0; }
.clip { display: block; width: 100%; border-radius: 8px; }
details.more { margin: 0.6rem 0 1rem 0; }
details.more summary { cursor: pointer; font-weight: 600; }
</style>

-----------------------------------------------------------------
## Overview

In [Part 1](../g1-locomanip-hardware/) the demonstrations were collected by teleoperation. That is slow. On the real robot it means battery charging between sessions, a gantry and a spotter for safety, and an operator who must walk, reach and grasp cleanly in one take.

This part asks what happens if **simulation** does that work. A scripted expert collects walk-and-pick demonstrations in a copy of the lab, a vision-language-action model, **π0.5** [1], is fine-tuned on them, and the policy is run and measured in simulation. I developed this data collection and inference pipeline.

The same policy was then tried on the real robot. The Sim2Real section shows that attempt and the gaps that remain.

<div class="wide-figure"><a href="pipeline.svg" target="_blank" title="Open the diagram at full size"><img src="pipeline.svg" alt="Pipeline in three stages: real to sim (grasp annotations, robot model, lab twin), collect (scripted expert, parallel collection, dataset), train and deploy (pi0.5 fine-tune, policy server, study in simulation, real G1)"/></a></div>

-----------------------------------------------------------------
## Real2Sim

Before any data exists, the simulation gets three things from the real setup.

**Grasp annotations.** Each object gets a list of gripper poses that hold it. They are generated: candidate poses are sampled on the object, and a pose is kept only if the gripper lifts the object in physics.

<video class="clip" controls playsinline muted loop preload="metadata">
  <source src="/videos/g1-locomanip2/grasp_annotation_test.mp4" type="video/mp4">
</video>

**Robot model.** The stock G1 model gets the Dex1-1 grippers with their wrist cameras and the 2-DOF head from Part 1.

<video class="clip" controls playsinline muted loop preload="metadata">
  <source src="/videos/g1-locomanip2/robot_transition.mp4" type="video/mp4">
</video>


<!-- TODO(user): add your video of the first full integration here, if you find it -->

**Lab twin.** The room, the table and the objects are copies of the lab. The simulated cameras have the measured intrinsics and the head camera pose from the calibration in Part 1.

<!-- TODO(media): side-by-side image, sim head camera next to real head camera at the same pose (from ~/wbcG1/head_cam_pose) -->

-----------------------------------------------------------------
## The Scripted Expert

<video class="clip" controls playsinline muted loop preload="metadata">
  <source src="/videos/g1-locomanip2/scripted_expert_skills.mp4" type="video/mp4">
</video>


No teleoperation is involved. A fixed sequence of planned actions decides how the robot walks to the table, reaches, grasps and lifts.

**Why decoupled control.** The legs follow a walking policy (HOMIE [2]) and the arms follow inverse kinematics. A whole-body tracker that follows a reference motion was the alternative. It was not usable for scripted data: a reference motion does not stop accurately at the table, and there is no practical way to plan all joints of such a motion for each new object position. <!-- TODO(user): check this wording -->

<!-- TODO(user): one line on the agentic development of the skills, if you want it in the text -->

<video class="clip" controls playsinline muted loop preload="metadata">
  <source src="/videos/g1-locomanip2/clutter_three.mp4" type="video/mp4">
</video>



| Dataset | Episodes | Content |
|---|---|---|
| Walk and pick | 504 | Walk to the table and pick the cube |
| Off-path starts | 199 | At the table; the hand starts at a random point |
| Clutter, named target | 420 | Cube, apple or can among other objects |

-----------------------------------------------------------------
## Model and Fine-Tuning

- **Model:** π0.5, with three camera images, the joint state and a text instruction as input.
- **Output:** an action chunk of 30 steps (1 second). Each step has the walking command for HOMIE and the targets for waist, arms, grippers and head.
- **Fine-tuning:** LoRA, 50,000 steps on the simulated episodes.
- **Inference:** real-time chunking (RTC): the robot keeps executing the current chunk while the next one is computed.

<video class="clip" controls playsinline muted loop preload="metadata">
  <source src="/videos/g1-locomanip2/sim_success_dim.mp4" type="video/mp4">
</video>


<video class="clip" controls playsinline muted loop preload="metadata">
  <source src="/videos/g1-locomanip2/sim_success_mid.mp4" type="video/mp4">
</video>


<video class="clip" controls playsinline muted loop preload="metadata">
  <source src="/videos/g1-locomanip2/sim_success_bright.mp4" type="video/mp4">
</video>

The policy also picks other objects. After a further fine-tune on cluttered desks, the instruction names the object to pick:

<video class="clip" controls playsinline muted loop preload="metadata">
  <source src="/videos/g1-locomanip2/sim_clutter_cube_front.mp4" type="video/mp4">
</video>

<video class="clip" controls playsinline muted loop preload="metadata">
  <source src="/videos/g1-locomanip2/sim_clutter_cube_blocked.mp4" type="video/mp4">
</video>

<video class="clip" controls playsinline muted loop preload="metadata">
  <source src="/videos/g1-locomanip2/sim_clutter_apple_front.mp4" type="video/mp4">
</video>

<video class="clip" controls playsinline muted loop preload="metadata">
  <source src="/videos/g1-locomanip2/sim_clutter_apple_middle.mp4" type="video/mp4">
</video>



-----------------------------------------------------------------
## Sim2Real

<video class="clip" controls playsinline muted loop preload="metadata">
  <source src="/videos/g1-locomanip2/real_hesitation.mp4" type="video/mp4">
</video>


Sim2Real was also attempted: the policy trained in simulation ran on the real robot with no real data. It walks the robot to the table and stops in front of it. At the table the hand rises toward the cube and then hesitates. The analysis below looks at the gaps between simulation and the real robot.

<div class="wide-figure"><a href="architecture.svg" target="_blank" title="Open the diagram at full size"><img src="architecture.svg" alt="Inference on the real robot: the Unitree G1, a control laptop with the policy client and the HOMIE walking policy, and a GPU workstation with the pi0.5 policy server"/></a></div>

*Inference on the real robot.*

-----------------------------------------------------------------
## Analysis and Results

| Test | Outcome |
|---|---|
| Simulation, walk and pick the cube, best execution setting | **20 of 27** |
| Simulation, 9 lighting and position scenarios, 11 trials each | **64 of 99** |
| Real robot, walk to the table and stop | Works |
| Real robot, reach and grasp | Hesitates: 15 s (median) where training takes 4.6 s |

**In simulation, the result depends on how much of each chunk is executed.**

| Execution setting | Success (27 trials) | Main failure |
|---|---|---|
| Execute 25 of 30 steps, synchronous | **20** | Closed but did not lift |
| Execute 25 of 30 steps, real-time chunking | 15 | Mixed |
| Execute 10 of 30 steps, synchronous | 6 | Hover |
| Execute 6 of 30 steps, real-time chunking | 1 | Hover |


<video class="clip" controls playsinline muted loop preload="metadata">
  <source src="/videos/g1-locomanip2/sim_hover_grid.mp4" type="video/mp4">
</video>



When the policy replans often, each new chunk starts a little behind the arm, and the hand waits beside the cube.

**On the real robot, the camera images differ from the training images** in two measured ways: the right wrist image is much darker, and the cube is off-center in the head image.

**More varied simulated data did not remove the hover.** With 199 off-path episodes added:

| Execution setting | Before | After |
|---|---|---|
| Execute 25, synchronous | 20 of 27 | 19 of 27 |
| Execute 10, synchronous | 6 of 27 | 5 of 27 |
| Execute 6, real-time chunking | 1 of 27 | 5 of 27 |


<!-- TODO: stage B result (clutter, three instructions) when the training finishes -->

-----------------------------------------------------------------
## Future Work

- **Real demonstrations at the table**, with the cube off-center and varied arm start poses, mixed with the simulated data. <!-- TODO: update after the teleop collection -->
- **RL fine-tuning in simulation:** a small residual policy on top of the frozen π0.5, rewarded for the lifted cube and penalized for jitter. <!-- TODO(media): short clip of parallel robots on GPU physics -->
- **GRAIL [4], if compute is not a limit:** a video generation model first produces human-like videos of the task, and these become the reference motions. An RL adaptor on the SONIC whole-body tracker [3] then makes the robot follow them and complete the pick. The video generation is the expensive step. A first adaptor for this gripper lifted the cube in 5 of 8 rollouts. <!-- TODO(media): short clip of a GRAIL rollout -->

-----------------------------------------------------------------
## Acknowledgments

Thanks to my advisor, **Prof. Matthew Elwin**, and to **Haoran Lu**, who advised on this project. Haoran provided the initial skill structure and the MagicSim environment that this project builds on.

-----------------------------------------------------------------
## References

1. **π0.5**, Physical Intelligence: a vision-language-action model with open-world generalization. [github.com/Physical-Intelligence/openpi](https://github.com/Physical-Intelligence/openpi)
2. **HOMIE**: humanoid loco-manipulation with a learned lower-body controller. <!-- TODO(user): confirm citation and link -->
3. **SONIC**, NVIDIA: a whole-body motion tracker for humanoids. <!-- TODO(user): confirm citation and link -->
4. **GRAIL**, NVIDIA: loco-manipulation motions from generated human videos, and an RL adaptor on the SONIC tracker. [github.com/NVlabs/GRAIL](https://github.com/NVlabs/GRAIL)
