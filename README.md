[⬅️ Back to Main AI Program Portfolio](https://github.com/BrandonLee-98/AI-Portfolio-Brandon-Matias)

# 🤖 ITAI 2374: Robot Operating Systems & Platform

**Student:** Brandon Matias | **Institution:** Houston City College (West Loop Center)  
**Course:** Robotic Systems and Applications (`ITAI 2374`) | **Instructor:** Professor Sitaram Ayyagari  
**Hardware Platform:** SunFounder PiDog V2 (Raspberry Pi 5 + Robot HAT)

This repository documents my coursework, 12 hands-on laboratory exercises, and two final robotics projects built on the **SunFounder PiDog V2** quadruped robot. The course progresses from low-level servo calibration and kinematics to real-time computer vision, multi-sensor fusion, autonomous navigation, and embodied AI agents.

---

## 📁 Repository Structure

```text
ITAI-2374-Robot-Operating-Systems/
├── labs/
│   ├── lab-01-robotics-hardware-software-intro/
│   ├── lab-02-assembling-calibrating-pidog/
│   ├── lab-03-foundational-motion-control-part-1/
│   ├── lab-04-motion-control-sensors-lights-part-2/
│   ├── lab-05-sensor-driven-behavior-remote-control-part-1/
│   ├── lab-06-sensor-driven-behavior-web-apps-part-2/
│   ├── lab-07-balance-recovery-motion-refinement/
│   ├── lab-08-computer-vision-fundamentals/
│   ├── lab-09-vision-guided-behavior-face-tracking/
│   ├── lab-10-autonomous-navigation-multi-sensor-fusion/
│   ├── lab-11-voice-interaction-speech-processing/
│   └── lab-12-llm-agent-integration-natural-language/
├── projects/
│   ├── watchdog-patrol/          # Autonomous hallway navigation, ArUco & telemetry
│   └── pidog-cup-game/           # Vision-guided shell game & ball tracking
└── README.md
```

---

## 🏆 Final Projects

### 1. Autonomous Hallway Navigation — *WatchDog Patrol*
**Team 5:** Brandon Matias, Rich Fox, Sergio Sanchez  
**Core Scripts:** `pidog_patrol.py`, `analyze_runs.py`

An autonomous out-and-back hallway patrol system operating entirely on-device without pre-built maps, GPS, or wheel encoders. Built around a deterministic **Sense → Decide → Act → Log** priority loop in Python so safety overrides (head-pat emergency stop and low-battery protection) execute ahead of navigation and vision tasks.

* **ArUco Waypoint Navigation:** Uses OpenCV to detect `5×5` printed ArUco markers (`Marker 1` at the far hallway wall and `Marker 0` at home base), estimating approach distance via marker bounding-box width (`18 px` trigger threshold) before executing calibrated 8-step `180°` turns.
* **Dynamic Hallway Centering & Obstacle Bypass:** Performs `75°` left/right ultrasonic head scans every 5 seconds (using median-of-3 readings while filtering open doorways `> 250 cm`) to stay centered, alongside multi-step obstacle bypass routines, tight-corridor corner escapes (`< 60 cm` both sides), and stall recovery.
* **Human Detection & Privacy-Aware Alerts:** Combines `vilib` person detection with OpenCV face centering (up to 10 micro-nudges), white RGB status flash, spoken audio warnings (*"Please clear the path, patrol coming through"*), and a 15-second photo cooldown.
* **Hardware Safety & Telemetry:** Monitors head touch (`dual_touch`) for instant stop-and-sit overrides, enforces a `< 6.6 V` low-battery auto-sit cutoff and 45-minute session limit, and logs every decision to `events.csv` for post-run analysis.

#### Empirical Testing Results (30 Logged Runs)
Across two days of hallway testing outside Room C145 (Stages A–C), raising the forward ultrasonic stopping threshold from `30 cm` to `48 cm` significantly improved collision margins:

| Metric | Stage B (`30 cm` Stop Setting) | Stage C (`48 cm` Stop Setting) |
| :--- | :--- | :--- |
| **Obstacle Stop Events Logged** | 30 | 24 |
| **Median Stopping Distance** | `16.9 cm` | `43.2 cm` |
| **Close Stops (`< 20 cm` from object)** | 21 of 30 runs | 2 of 24 runs |
| **Hallway Milestone Progress** | — | 7 far-marker arrivals; 2 full round trips (`117 s`, `140 s`) |

---

### 2. Interactive Vision Shell Game — *PiDog Cup Game*
An interactive human-robot perception game in which PiDog watches a target ball placed beneath one of several opaque cups, tracks the cups as they are shuffled across the table, and indicates which cup hides the ball.

* **Target Locking & Motion Tracking:** Uses `vilib` and OpenCV color/contour tracking to lock onto the ball prior to occlusion and maintain spatial correspondence across cup swaps.
* **Active Head Pan/Tilt Control:** Coordinates PiDog's neck servos to follow cup trajectories smoothly across the camera's field of view without losing frame alignment.
* **Expressive Guess & Multi-Modal Feedback:** Points its head toward the selected cup and communicates its final guess using choreographed servo gestures (barking, tail wagging) and RGB chest light-strip cues.

---

## 🧪 Laboratory Progression (Labs 1–12)

| Lab | Title | Key Concepts & Hardware/Software Implementation |
| :--- | :--- | :--- |
| **Lab 1** | **Robotics Hardware and Software Introduction** | Raspberry Pi 5 OS setup, cloning and installing `robot-hat`, `vilib`, and `pidog` libraries, and configuring the I2S audio amplifier (`i2samp.sh`). |
| **Lab 2** | **Assembling and Calibrating the PiDog** | 12-DOF mechanical assembly, zero-angle alignment using the $60^{\circ}$ calibration ruler, and diagnosing/isolating servo binding and thermal load on SF006FM/SF180M servos. |
| **Lab 3** | **Foundational Motion and Action Control, Part 1** | Programming joint angle arrays, preset gait execution (`forward`, `trot`, `turn_left`, `turn_right`, `sit`, `stand`), and coordinated leg/head/tail timing. |
| **Lab 4** | **Foundational Motion and Action Control, Part 2 — Sensors, Lights, and Interactive Shells** | Integrating RGB strip animations, onboard speaker sound effects, dual-touch head sensor interrupts, and interactive CLI control loops. |
| **Lab 5** | **Sensor-Driven Behavior and Remote Control, Part 1** | Real-time ultrasonic distance polling, reactive obstacle avoidance behaviors, and keyboard/SSH teleoperation. |
| **Lab 6** | **Sensor-Driven Behavior and Remote Control, Part 2 — Web Applications** | Launching `vilib` MJPEG live camera streaming over local Wi-Fi and controlling robot actions through browser-based interfaces. |
| **Lab 7** | **Balance, Recovery, and Motion Refinement** | Reading SH3001 6-axis IMU orientation data, tuning stride speeds and leg angle limits, and stabilizing recovery transitions across uneven surfaces. |
| **Lab 8** | **Computer Vision Fundamentals** | Camera frame capture, color-space filtering, contour detection, and OpenCV visual marker/pattern recognition. |
| **Lab 9** | **Vision-Guided Behavior — Face Tracking** | Closed-loop visual servoing using face bounding-box coordinates to pan and tilt PiDog's head toward human subjects. |
| **Lab 10** | **Autonomous Navigation and Multi-Sensor Fusion** | Combining ultrasonic distance measurements with camera perception and state-machine decision logic for autonomous waypoint roaming. |
| **Lab 11** | **Voice Interaction and Speech Processing** | Configuring USB/HAT microphone audio capture, speech-to-text command parsing, and text-to-speech (`espeak-ng` / neural TTS) vocal responses. |
| **Lab 12** | **LLM Agent Integration and Natural-Language Behavior** | Deploying local `Ollama` (`Gemma 3`) and cloud multimodal LLM pipelines on Raspberry Pi 5 to map natural-language prompts and camera frames to physical robot actions. |

---

## 🛠️ Technical Stack & Setup

* **Compute & OS:** Raspberry Pi 5 running Raspberry Pi OS (64-bit), Python 3, Linux CLI / SSH.
* **Robotics Middleware:** SunFounder `pidog`, `robot-hat` (v2.5.x), `vilib` camera & web streaming server.
* **Computer Vision & AI:** OpenCV (`cv2`), ArUco Marker Detection, Haar Cascades, `Ollama` (`Gemma 3`), SpeechRecognition.

### Quick Start (On Raspberry Pi 5)
```bash
# Clone and install core SunFounder dependencies
git clone -b 2.5.x [https://github.com/sunfounder/robot-hat.git](https://github.com/sunfounder/robot-hat.git) --depth 1 && cd robot-hat && sudo python3 install.py
git clone [https://github.com/sunfounder/vilib.git](https://github.com/sunfounder/vilib.git) --depth 1 && cd ~/vilib && sudo python3 install.py
git clone -b dev [https://github.com/sunfounder/pidog.git](https://github.com/sunfounder/pidog.git) --depth 1 && cd ~/pidog && sudo pip3 install . --break-system-packages
```

---

## 📫 Connect
* **Main AI Portfolio:** [AI-Portfolio-Brandon-Matias](https://github.com/BrandonLee-98/AI-Portfolio-Brandon-Matias)
* **Email:** [bmatias98@outlook.com](mailto:bmatias98@outlook.com)
* **LinkedIn:** [linkedin.com/in/brandonmatias](https://www.linkedin.com/in/brandonmatias)
