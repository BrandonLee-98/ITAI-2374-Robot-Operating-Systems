[⬅️ Back to Main AI Program Portfolio](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FBrandonLee-98%2FAI-Portfolio-Brandon-Matias)

# 🤖 ITAI 2374: Robot Operating Systems & Platform

**Student:** Brandon Matias | **Institution:** Houston City College (West Loop Center)  
**Course:** Robotic Systems and Applications (`ITAI 2374`) | **Instructor:** Professor Sitaram Ayyagari  
**Hardware Platform:** SunFounder PiDog V2 (Raspberry Pi 5 + Robot HAT)

This repository documents my coursework, 12 hands-on laboratory exercises, and two final robotics projects built on the **SunFounder PiDog V2** quadruped robot. The course progresses from low-level servo calibration and kinematics to real-time computer vision, multi-sensor fusion, autonomous navigation, and embodied AI agents.

---

## 📁 Repository Structure

```text
ITAI-2374-Robot-Operating-Systems/
├── Projects/
│   ├── Watchdog-Patrol/          # Autonomous hallway navigation, ArUco & telemetry
│   └── Pidog-Cup-Game/           # Vision- and voice-guided shell game (pidog_cup_game.py)
└── README.md
```

---

## 🏆 Final Projects

### 1. Autonomous Hallway Navigation — *WatchDog Patrol*
**Team 5:** Brandon Matias, Rich Fox, Sergio Sanchez  
**Core Scripts:** `pidog_patrol.py`, `analyze_runs.py` · **Demo Videos:** [Watch Demo #1](https://drive.google.com/file/d/1HQInOLHbA_uliXkJzhvaIkY9myN4iDoR/view?usp=sharing) · [Watch Demo #2](https://drive.google.com/file/d/1qw8s8pYTEk8JYlpDaW2m0q1NxXwKjsUE/view?usp=sharing)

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

### 2. Interactive Vision & Voice Shell Game — *PiDog Cup Game*
**Group 5:** Sergio Sanchez, Richard Fox, Brandon Matias  
**Core Script:** `pidog_cup_game.py` · **Technical Report:** `PiDog_Cup_Game_Technical_Report.docx` · **Demo Video:** [Watch Live Demo](https://www.google.com/search?q=https%3A%2F%2Fhoucomcol-my.sharepoint.com%2Fpersonal%2Fw216946844_student_hccs_edu%2F_layouts%2F15%2Fstream.aspx%3Fid%3D%252Fpersonal%252Fw216946844%255Fstudent%255Fhccs%255Fedu%252FDocuments%252FVID%255F20261118%255F215145934%252Emp4%26share%3DcQqnSox1CsZzQ5tbmBINDQGREgUDJzlWE%252DFSaxhmIORdjr2L5A%26e%3D4%253A9072bcf131204db0b29b14cb9524d24e%26nav%3DeyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ%26sharingS3%3Dtrue%26f)

An interactive human–robot shell game where our PiDog V2 watches an orange peel ("ball") get covered by one of two blue plastic cups, tracks the winning cup through slow shuffles on the floor, walks up to its chosen cup, and verifies the result when lifted.

* **6-State Game Manager (`CupGameController`):** Coordinates the round cleanly across `IDLE` → `WAIT_ORANGE` → `WAIT_COVER` → `TRACKING` → `REVEALING` → `CHECK_RESULT`, using `threading.Lock` to keep background vision and main-thread voice commands synchronized.
* **Floor-Cropped HSV Vision & Occlusion Locking:** Crops out the top `35%` of each `640×480` `Vilib` frame to ignore classroom walls and chairs, applies Gaussian blur + morphological filtering for blue cups (`≥ 200 px`) and the orange peel (`≥ 60 px`), locks onto the closest cup when the peel disappears for `6` frames, and tracks it within a `220 px` radius.
* **Ultrasonic-Guided Approach & Visual Steering:** Steers toward the tracked cup using horizontal frame offset (`±32%` deadzone) and stops smoothly via `dog.ultrasonic.read() <= 38.0 cm` so it doesn't knock the cup over.
* **Voice I/O & Automated Result Verification:** Uses `speech_recognition` (`"Cup game"`, `"Where is the ball?"`, `"Stop"`) and serialized `espeak-ng` + `paplay` Bluetooth TTS (`tts_lock`), then pitches the head down (`-22°`) for up to `12 s` to wag its tail on a win or shake its head on a miss.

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
* **Computer Vision & AI:** OpenCV (`cv2`), ArUco Marker Detection, Haar Cascades, `Ollama` (`Gemma 3`), `SpeechRecognition`, `espeak-ng`.

### Quick Start (On Raspberry Pi 5)
```bash
# Clone and install core SunFounder dependencies
git clone -b 2.5.x https://github.com/sunfounder/robot-hat.git --depth 1 && cd robot-hat && sudo python3 install.py
git clone https://github.com/sunfounder/vilib.git --depth 1 && cd ~/vilib && sudo python3 install.py
git clone -b dev https://github.com/sunfounder/pidog.git --depth 1 && cd ~/pidog && sudo pip3 install . --break-system-packages
```

---

## 📫 Connect
* **Main AI Portfolio:** [AI-Portfolio-Brandon-Matias](https://www.google.com/search?q=https%3A%2F%2Fgithub.com%2FBrandonLee-98%2FAI-Portfolio-Brandon-Matias)
* **Email:** [bmatias98@outlook.com](mailto:bmatias98@outlook.com)
* **LinkedIn:** [linkedin.com/in/brandonmatias](https://www.google.com/search?q=https%3A%2F%2Fwww.linkedin.com%2Fin%2Fbrandonmatias)