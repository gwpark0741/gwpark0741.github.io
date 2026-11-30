---
layout: page
title: Assistive Board-Game Robot
description: SO-101 arm with cameras and tactile sensing that moves pieces for players with limited hand mobility.
importance: 3
img: /assets/img/projects/2_board_game_robot.jpg
category: research
period: Sep 2026 – present
context: Creative Convergence Research Program (Sogang University), KRW 1.2M funding
role: Team lead; hardware design, 3D printing, calibration, and teleoperation. A teammate builds the simulation.
stack: [SO-101, LeRobot, π0.5 / OpenVLA (candidates), Isaac Sim, Isaac Lab, LeIsaac, ESP32, FSR402]
materials:
  - label: SO-101 parts (official repository)
    url: https://github.com/TheRobotStudio/SO-ARM100
  - label: Follower print file for A1 mini (3mf)
    url: /assets/files/so101/BambuLabA1mini_Follower_SO101.3mf
  - label: Leader print file for A1 mini (3mf)
    url: /assets/files/so101/BambuLabA1mini_Leader_SO101.3mf
  - label: Wrist-camera gripper print file for A1 mini (3mf)
    url: /assets/files/so101/BambuLabA1mini_WristCam_Gripper_SO101.gcode.3mf
---

<link rel="stylesheet" href="{{ '/assets/project-page.css' | relative_url }}">

{% if page.materials %}<p class="project-links">{% for m in page.materials %}<a href="{{ m.url | relative_url }}">{{ m.label }}</a>{% endfor %}</p>{% endif %}

<table class="project-info">
  <tr><th>Period</th><td>{{ page.period }}</td></tr>
  <tr><th>Context</th><td>{{ page.context }}</td></tr>
  {% if page.role %}<tr><th>Role</th><td>{{ page.role }}</td></tr>{% endif %}
  {% if page.outcome %}<tr><th>Outcome</th><td>{{ page.outcome | join: "<br>" }}</td></tr>{% endif %}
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
  <video controls muted loop playsinline preload="metadata" poster="{{ '/assets/img/projects/robot_wristcam_demo_poster.jpg' | relative_url }}" style="max-width: 340px;">
    <source src="{{ '/assets/video/so101-wristcam-demo.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>Teleoperation with the wrist camera on: the follower reaches for and grips a small object (Dec 2026).</figcaption>
</figure>

<figure>
  <video controls muted loop playsinline preload="metadata" poster="{{ '/assets/img/projects/robot_rerun_poster.jpg' | relative_url }}">
    <source src="{{ '/assets/video/so101-rerun.mp4' | relative_url }}" type="video/mp4">
  </video>
  <figcaption>Rerun during teleoperation: the wrist camera feed, the follower's joint positions (observation), and the leader's commands (action).</figcaption>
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

<figure>
  <img src="{{ '/assets/img/projects/robot_isaacsim.jpg' | relative_url }}" alt="SO-101 in Isaac Sim" style="max-width: 560px;">
  <figcaption>The SO-101 asset loaded in Isaac Sim.</figcaption>
</figure>

<figure>
  <img src="{{ '/assets/img/projects/robot_isaaclab.jpg' | relative_url }}" alt="Parallel RL environments in Isaac Lab" style="max-width: 560px;">
  <figcaption>Parallel RL environments in Isaac Lab, planned for the RL stage.</figcaption>
</figure>

## Progress

Parts ordered (Oct 2026), arm parts 3D-printed and both arms assembled (Nov 2026). Teleoperation works with the wrist camera on (Nov 2026), and the simulation environment is running.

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

Mount the top camera above the board, fix the board, camera, and arm positions, and start recording demonstrations.
