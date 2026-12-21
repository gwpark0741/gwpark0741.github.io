---
layout: page
title: Assistive Board-Game Robot
description: SO-101 arm with cameras and tactile sensing that moves pieces for players with limited hand mobility.
importance: 3
img: /assets/img/projects/2_board_game_robot_arms.jpg
category: research
period: Sep 2026 – present
context: Creative Convergence Research Program (Sogang University), KRW 1.2M funding
role:
  - Team lead
  - Hardware design, 3D printing, and calibration
  - Teleoperation
  - VLA training pipeline in MuJoCo
stack: [Python, LeRobot, π0.5, MuJoCo, Isaac Sim, Isaac Lab, LeIsaac, Docker, SO-101, ESP32]
materials:
  - label: Code (GitHub)
    url: https://github.com/team-sunota/boardgame-assist-arm
    group: Project
  - label: SO-101 parts (official repository)
    url: https://github.com/TheRobotStudio/SO-ARM100
    group: Project
  - label: Follower print file for A1 mini (3mf)
    url: /assets/files/so101/BambuLabA1mini_Follower_SO101.3mf
    group: Project
  - label: Leader print file for A1 mini (3mf)
    url: /assets/files/so101/BambuLabA1mini_Leader_SO101.3mf
    group: Project
  - label: Wrist-camera gripper print file for A1 mini (3mf)
    url: /assets/files/so101/BambuLabA1mini_WristCam_Gripper_SO101.gcode.3mf
    group: Project
---

<link rel="stylesheet" href="{{ '/assets/project-page.css' | relative_url }}">

{% assign groups = page.materials | group_by: "group" %}{% for g in groups %}<p class="project-links"><span class="links-group">{{ g.name }}</span>{% for m in g.items %}<a href="{{ m.url | relative_url }}">{{ m.label }}</a>{% endfor %}</p>{% endfor %}

<table class="project-info">
  <tr><th>Period</th><td>{{ page.period }}</td></tr>
  <tr><th>Context</th><td>{{ page.context }}</td></tr>
  {% if page.role %}<tr><th>Role</th><td>{% if page.role.size > 1 %}<ol>{% for x in page.role %}<li>{{ x }}</li>{% endfor %}</ol>{% else %}{{ page.role.first }}{% endif %}</td></tr>{% endif %}
  {% if page.outcome %}<tr><th>Outcome</th><td>{% if page.outcome.size > 1 %}<ol>{% for x in page.outcome %}<li>{{ x }}</li>{% endfor %}</ol>{% else %}{{ page.outcome.first }}{% endif %}</td></tr>{% endif %}
  {% if page.stack %}<tr><th>Stack</th><td class="project-stack">{% for s in page.stack %}<span>{{ s }}</span>{% endfor %}</td></tr>{% endif %}
</table>

## Problem

Players with limited hand or arm mobility can decide their own moves but still need someone to move the pieces. Digital board games remove the shared table. We want the player to keep making every decision while a robot does the physical part.

A board game is also a good first test for an assistive robot. The space is fixed, the objects are clear, and the actions repeat.

## Approach

### Plan

<figure>
  <img src="{{ '/assets/img/projects/robot_plan.jpg' | relative_url }}" alt="Research flow">
  <figcaption>Research flow: setup and calibration, real and simulated data collection, dataset building, VLA fine-tuning, RL, sim-to-real, and evaluation on a real board.</figcaption>
</figure>

1. **Hardware.** Assemble a SO-101 follower arm and a leader arm for teleoperation. Some parts are 3D-printed.
2. **Sensing.** A top camera sees the whole board and calibrates coordinates. A wrist camera guides the approach. Tactile sensors on the gripper check the grasp and detect drops.
3. **Simulation.** Rebuild the arm, board, and pieces at real scale in Isaac Sim.
4. **Data.** Record teleoperated demonstrations: language command, camera video, joint state, gripper state, and action.
5. **Learning.** Fine-tune a pretrained vision-language-action model (candidates: π0.5 and OpenVLA) on the demonstrations, then improve it with RL in Isaac Lab. The reward is staged: approach, grasp, lift, move, place.
6. **Sim-to-real.** Run on the real arm, log failures, collect more real data, and tune simulation parameters.
7. **Voice interface.** Speech to text, then the VLA, with a rule check for illegal moves.
8. **Evaluation.** Grasp, placement, and full-task success rates, time per move, positions not seen in training, and user feedback.

### Hardware design

I designed the full parts list and wiring before ordering, comparing an overseas and a domestic bill of materials.

- **Leader and follower arms.** The follower uses high-reduction (1:345) servos on all six joints for holding torque. The leader, which a person moves by hand, mixes gear ratios per joint (1:345, 1:191, 1:147) so it stays light to move.
- **Cameras.** A top camera (Intel RealSense D405) above the board and a wrist camera (Innomaker U20CAM-1080P) on the follower, both through a powered USB hub.
- **Tactile sensing.** Two FSR402 force sensors on the inner faces of the gripper. Each forms a voltage divider with a 10 kΩ resistor, read by an ESP32 on two ADC pins and sent to the PC. ESP32 ADC accuracy drops above about 2.45 V, so I checked the range in advance.
- **Power and data.** Separate motor power for each arm, and one USB hub for both motor controllers, both cameras, and the ESP32.

<figure>
  <img src="{{ '/assets/img/projects/robot_layout.jpg' | relative_url }}" alt="SO-101 parts layout and wiring">
  <figcaption>Parts layout: leader and follower arms, top and wrist cameras, gripper FSRs, and power and USB connections.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/robot_fsr.jpg' | relative_url }}" alt="FSR voltage divider circuit with ESP32">
  <figcaption>Tactile sensing circuit: two FSRs with 10 kΩ divider resistors into ESP32 GPIO34 and GPIO35, and the breadboard layout.</figcaption>
</figure>

### 3D printing

I 3D-printed the structural parts of both arms. I took the parts from the official [SO-101 repository](https://github.com/TheRobotStudio/SO-ARM100), laid them out on three build plates per arm in Bambu Studio, and printed them on a Bambu Lab A1 mini in eSUN PLA+ (0.4 mm nozzle, 0.2 mm layers, 15% infill, 2 walls).

<figure>
  <img src="{{ '/assets/img/projects/robot_print_plates.jpg' | relative_url }}" alt="Print plates for the follower and leader arms">
  <figcaption>Print plates in Bambu Studio. Top row: follower. Bottom row: leader.</figcaption>
</figure>

<figure>
  <video controls muted loop playsinline preload="metadata" poster="{{ '/assets/img/projects/robot_printing_poster.jpg' | relative_url }}" style="max-width: 340px;">
    <source src="{{ '/assets/video/so101-printing.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>Printing one of the arm plates (Nov 2026).</figcaption>
</figure>

### Assembly

I assembled both arms from the printed parts and the servos. The servos are wired in a daisy chain per arm, and each arm connects to the PC through the powered USB hub.

<figure>
  <img src="{{ '/assets/img/projects/robot_unboxing.jpg' | relative_url }}" alt="Printed parts and servo boxes" style="max-width: 300px;">
  <figcaption>Printed parts and servo boxes, before assembly.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/robot_assembled.jpg' | relative_url }}" alt="Assembled leader and follower arms" style="max-width: 560px;">
  <figcaption>The assembled leader and follower arms, connected to the PC through the USB hub (Nov 2026).</figcaption>
</figure>

### Teleoperation

After calibrating both arms, I tested teleoperation. The follower copies the leader in real time as I move it by hand. The VLA demonstrations will be recorded this way.

<figure>
  <video controls muted loop playsinline preload="metadata" poster="{{ '/assets/img/projects/robot_teleop_poster.jpg' | relative_url }}" style="max-width: 340px;">
    <source src="{{ '/assets/video/so101-teleop.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>Teleoperation test (Nov 2026). The follower (back) follows the leader (front).</figcaption>
</figure>

### Wrist camera

The stock gripper has no place for a camera. I printed a replacement for the follower's wrist roll and fixed jaw with a built-in camera bracket, from the optional wrist-camera parts in the [SO-101 repository](https://github.com/TheRobotStudio/SO-ARM100). It took about 2 hours and 43 g of PLA on the A1 mini.

<figure>
  <img src="{{ '/assets/img/projects/robot_cam_gripper.jpg' | relative_url }}" alt="Wrist roll and fixed jaw with an integrated camera bracket, isometric and top views" style="max-width: 640px;">
  <figcaption>The camera gripper part: isometric view (left) and top view (right). The bracket on the right holds the camera.</figcaption>
</figure>

I swapped it in for the stock part, mounted the camera on the bracket, and plugged the camera into the same USB hub as both arms, so one cable goes to the laptop. Reassembling the wrist left the leader and follower about 90° apart in wrist roll, so I recalibrated both arms in the same reference pose. The camera records at 640×360 and 30 fps, and teleoperation with the camera on runs at about 30 Hz.

<figure>
  <video controls muted loop playsinline preload="metadata" poster="{{ '/assets/img/projects/robot_wristcam_poster.jpg' | relative_url }}" style="max-width: 340px;">
    <source src="{{ '/assets/video/so101-wrist-camera.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>The follower with the wrist camera mounted, wired through the USB hub (Nov 2026).</figcaption>
</figure>

<figure>
  <video controls muted loop playsinline preload="metadata" poster="{{ '/assets/img/projects/robot_teleop_rerun_poster.jpg' | relative_url }}">
    <source src="{{ '/assets/video/so101-teleop-rerun.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>Teleoperation with the wrist camera on (Dec 2026). Left: the follower reaches for and grips a small object. Right: the same moment in Rerun, with the wrist camera feed, the follower's joint positions (observation), and the leader's commands (action).</figcaption>
</figure>

### Simulation

A teammate builds the simulation. We compared simulators on six points: an SO-101 model, LeRobot-format data output, leader-arm teleoperation, running on a 24 GB RTX A5000, ease of adding a chess board and pieces, and prior sim-to-real work.

We chose [LeIsaac](https://lightwheelai.github.io/leisaac/), an Isaac Lab extension for SO-101. It includes the follower arm, takes teleoperation from a leader arm, keyboard, or gamepad, converts recorded HDF5 demonstrations to LeRobot format, and can generate data without a human operator. The chess environment is built on top of it. The board is generated in code (64 squares, adjustable size), and the pieces are low-poly USD models from the SO101-Chess repository. It renders on the A5000 server with the top and wrist cameras.

<figure>
  <video controls muted loop playsinline preload="metadata" poster="{{ '/assets/img/projects/leisaac_chess_poster.jpg' | relative_url }}" style="max-width: 640px;">
    <source src="{{ '/assets/video/leisaac-chess.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>Our chess environment, wrist camera (left) and top camera (right). The arm runs a rendering test motion, not a learned policy.</figcaption>
</figure>

<figure>
  <video controls muted loop playsinline preload="metadata" poster="{{ '/assets/img/projects/leisaac_pickorange_poster.jpg' | relative_url }}" style="max-width: 640px;">
    <source src="{{ '/assets/video/leisaac-pickorange.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>LeIsaac's built-in PickOrange kitchen example on the same server, same test motion.</figcaption>
</figure>

### VLA training in simulation

Before collecting real demonstrations, I reproduced a published VLA training pipeline for SO-101 chess in MuJoCo on an A100 server. The simulator, scripted expert, data conversion, evaluation script, and success criteria come from [embryo_lab_chess_so101](https://github.com/qalby-tech/embryo_lab_chess_so101) (qalby-tech). I wrote the run scripts, the dataset checks, the Docker image, and the π0.5 training and evaluation setup.

| Step          | What happens                                                                                                                                                                                                      | Source     |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| Generate data | The scripted expert moves the piece in 8 parallel processes. Board material, piece size, lighting, colors, board position (±10 mm), and start pose (±0.1 rad) are randomized. Recorded at 30 Hz, stored at 10 Hz. | embryo_lab |
| Check data    | Episode counts and lengths, instructions, joint ranges, start-pose spread, and the action–state gap are checked before training.                                                                                  | Mine       |
| Train         | Full fine-tune of π0.5 (vision, language, and action expert) with LeRobot.                                                                                                                                        | Mine       |
| Evaluate      | The policy runs the task to the end (closed loop). Success: piece within 11 mm of the target square center, still standing, no other piece touched.                                                               | embryo_lab |

<figure>
  <video controls muted loop playsinline preload="metadata" poster="{{ '/assets/img/projects/mujoco_grid_poster.jpg' | relative_url }}">
    <source src="{{ '/assets/video/mujoco-rung0-grid.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>Six training scenes from the top camera. The instruction is "pick up the piece on e2 and place it on e4"; board, table, lighting, and labels change per scene.</figcaption>
</figure>

<figure>
  <video controls muted loop playsinline preload="metadata" poster="{{ '/assets/img/projects/mujoco_top_wrist_poster.jpg' | relative_url }}">
    <source src="{{ '/assets/video/mujoco-top-wrist.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>One scene from the top camera (left) and the wrist camera (right). These are the two images the model sees.</figcaption>
</figure>

The model takes the two camera images, the instruction, and the six joint states, and outputs the next 3 seconds of joint targets (30 steps at 10 Hz).

| Setting       | Value                                                                                                                                                                         |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Data          | One move (e2 to e4), 300 demonstrations, 21,728 frames                                                                                                                        |
| Model         | π0.5 (`lerobot/pi05_base`), full fine-tune                                                                                                                                    |
| Training      | 12,000 steps at batch 8 (about 4.4 epochs), learning rate 2.5e-5 with cosine decay, quantile normalization, bf16                                                              |
| Hardware      | One A100 80GB, in Docker                                                                                                                                                      |
| Reference run | embryo_lab's MolmoAct2 (LoRA) on the same move, data size, epochs, and evaluator reached 16/16 (12/16 without target interpolation). The model and data randomization differ. |

Generating the 300 demonstrations took 19 minutes, and the expert succeeded on all 300. Training took 3 hours 55 minutes (1.17 seconds per step) and peaked at about 39 GiB of GPU memory.

#### What I fixed before training

- **Normalization was clipping the joint states.** π0.5 turns each joint state into one of 256 bins and writes it into the prompt as text (`State: 117 255 216 19 122 255;`). With mean–std normalization, 16–46% of the state values per joint fell outside the bin range and collapsed onto the edge bins. Switching to π0.5's default quantile normalization brought this to 0%.
- **Camera randomization broke the reproduction.** In the first test data, the top camera sat low beside the board and a pillar blocked the view. The current embryo_lab code also randomizes the camera, but the reference run predates that feature. I matched commit dates against the experiment log and fixed the camera to the original position.
- **One pip install switched torch to the wrong CUDA build.** The LeRobot install replaced the CUDA 12.8 torch with a CUDA 13 build that the server driver does not support. The scripted expert runs on CPU, so nothing looked wrong until the pre-training GPU check failed. I rewrote the Dockerfile to install torch once with the right build, and the image shrank from 38 GB to 14.5 GB.
- **Same steps, different exposure.** My first plan used batch 32, which shows the data four times as often as the reference run in the same 12,000 steps. I switched to batch 8 to match the reference at about 4.4 epochs, which also cut training from an estimated 12 hours to 3 hours 55 minutes.

<figure>
  <video controls muted loop playsinline preload="metadata" poster="{{ '/assets/img/projects/mujoco_occluded_poster.jpg' | relative_url }}">
    <source src="{{ '/assets/video/mujoco-occluded-camera.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>The first test data: camera randomization placed the top camera (left) behind a pillar.</figcaption>
</figure>

#### Results

Each checkpoint was evaluated 16 times under two layouts: randomized (board and start pose randomized as in the training data) and fixed (the reference run's layout). Each cell shows successes out of 16.

| Checkpoint                  | Randomized layout         | Fixed layout              |
| --------------------------- | ------------------------- | ------------------------- |
| π0.5 before training (base) | 0/16 (median 64.9 mm)     | 0/16 (median 66.8 mm)     |
| 3,000 steps                 | 6/16                      | 10/16                     |
| 6,000 steps                 | 7/16                      | 6/16                      |
| 9,000 steps                 | **13/16** (median 3.6 mm) | 13/16                     |
| 12,000 steps                | 9/16                      | **14/16** (median 5.2 mm) |

Sixteen runs are too few to rank checkpoints; 6,000 steps moves in opposite directions under the two layouts. I re-evaluated the 9,000-step checkpoint 96 times per layout (seeds 100, 200, 300, 400 × 24).

| 9,000 steps, 96 runs       | Randomized layout       | Fixed layout            |
| -------------------------- | ----------------------- | ----------------------- |
| Run the full 30-step chunk | **63/96 (66%)**, 5.5 mm | **75/96 (78%)**, 5.2 mm |
| Re-plan every 5 steps      | 51/96 (53%), 8.1 mm     | 62/96 (65%), 6.3 mm     |

- The base model never succeeded, so all of the success comes from fine-tuning.
- At 12,000 steps on the fixed layout, π0.5 reached 14/16, against 16/16 for the reference MolmoAct2 run (12/16 without target interpolation).
- Re-planning every 5 steps made things worse. With matched seeds on the fixed layout, 23 episodes succeeded only with 30-step chunks and 10 only with 5-step re-planning (sign test p = 0.035; p = 0.088 on the randomized layout). Toppled pieces rose from 11 to 20. In the embryo_lab log, re-planning helped only on captures, not on simple moves.

## Progress

Parts ordered (Oct 2026), arm parts 3D-printed and both arms assembled (Nov 2026). Teleoperation works with the wrist camera on (Nov 2026), the Isaac Sim environment is running, and the first π0.5 run in MuJoCo succeeds on 75 of 96 fixed-layout trials (Dec 2026).

### Troubleshooting: teleoperation kept cutting out

**Symptom.** In the first teleoperation tests, the follower was weak and the connection kept dropping with a warning beep.

**Diagnosis.**

1. The follower's servos are 12 V, but I was powering it from a 5 V / 5 A adapter.
2. Under load, the measured supply voltage stayed at 4–5 V.
3. The weak torque and dropouts came from undervoltage.

**Fix.** I switched the follower to a 12 V / 5 A adapter. Teleoperation then ran without dropouts.

**Lesson.** Check servo voltage ratings against the supply before debugging software, and measure under load.

### Troubleshooting: teleoperation froze with the camera on

**Symptom.** With the wrist camera on, teleoperation stopped after a few minutes.

**Diagnosis.**

1. A video call app was using the same camera and changed its resolution, so the frames no longer matched the configured size.
2. The live data viewer (Rerun) could not keep up with the camera stream and blocked the control loop.

**Fix.** I moved the video call app to another camera, set the wrist camera to 640×360, and run teleoperation without the live viewer.

## Next steps

Mount the top camera above the board, fix the board, camera, and arm positions, and start recording real demonstrations.
