# AirOS — Touchless Computer Operating Environment

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square)
![GUI](https://img.shields.io/badge/GUI-PySide6-41CD52?style=flat-square)
![Vision](https://img.shields.io/badge/Vision-OpenCV-5C3EE8?style=flat-square)
![Storage](https://img.shields.io/badge/Storage-SQLite%20%2B%20JSON-003B57?style=flat-square)
![Status](https://img.shields.io/badge/Hackathon-Team%20CtrlShift-7C3AED?style=flat-square)

**AirOS** is a touchless desktop operating environment for Windows built collaboratively by **Team CtrlShift** for the **BGSCET Zero One Chapter-2 Hackathon** (12 October 2026). Using a standard webcam, AirOS lets users control an adaptive cursor, interact with desktop windows, type with a floating virtual keyboard, sketch in mid-air, and trigger voice commands without relying solely on a physical mouse or keyboard.

---

## Table of Contents

- [Project Introduction & Purpose](#project-introduction--purpose)
- [Problem Statement & Proposed Solution](#problem-statement--proposed-solution)
- [Key Features](#key-features)
- [Gesture Reference](#gesture-reference)
- [AirVoice Commands Reference](#airvoice-commands-reference)
- [Screenshots & Demonstrations](#screenshots--demonstrations)
- [Technology Stack](#technology-stack)
- [System Requirements](#system-requirements)
- [Installation & Setup](#installation--setup)
- [Running the Application & Tests](#running-the-application--tests)
- [Project Architecture & Folder Structure](#project-architecture--folder-structure)
- [Team & Hackathon Information](#team--hackathon-information)
- [Limitations](#limitations)
- [Future Improvements](#future-improvements)
- [Author & Repository Links](#author--repository-links)

---

## Project Introduction & Purpose

Conventional desktop workflows assume direct contact with a mouse and keyboard. AirOS explores how everyday hardware — a standard built-in or USB webcam and microphone — can provide a responsive, accessible, touchless computing interface inside a custom spatial desktop shell built with Python, PySide6, and OpenCV.

The environment combines hand-gesture navigation, an on-screen virtual keyboard (**AirType**), a transparent mid-air annotation layer (**AirDraw**), and voice-command integration (**AirVoice**) alongside a suite of built-in desktop utilities.

---

## Problem Statement & Proposed Solution

### Problem Statement
Touching shared peripherals is inconvenient or impractical in several scenarios, including presentations, hands-busy environments, accessibility-focused workflows, and rapid prototyping of touchless human-computer interaction. Dedicated depth sensors or VR controllers add cost and setup overhead.

### Proposed Solution
AirOS delivers a software-only touchless desktop environment that:
- Tracks real-time 21-point hand landmarks from a standard webcam.
- Reduces accidental mid-air clicks using **IntentLock** dwell verification and cooldown timers.
- Provides integrated touchless tools inside one cohesive shell (**AirWorkspace**, **AirType**, **AirDraw**, and **AirVoice**) with an opt-in native Windows input bridge (`pyautogui`).

---

## Key Features

### Core Modules

| Module | Status | Description |
| :--- | :---: | :--- |
| **Gesture-Based Interaction** | Implemented | Real-time hand tracking (`HandTracker`) driving an adaptive EMA-smoothed pointer, click, double-click, drag-and-drop, two-finger scroll, open-palm menu trigger, swipe workspace switching, and **IntentLock** dwell/cooldown safety. |
| **AirType (Virtual Keyboard)** | Implemented | Floating on-screen QWERTY keyboard (`airos/desktop/keyboard.py`) with Shift, Backspace, Enter, and Space for touchless typing into built-in and native windows. |
| **AirDraw (Screen Annotation)** | Implemented | Transparent mid-air drawing overlay (`airos/desktop/draw_overlay.py`) with Pen, Translucent Highlighter, fading Laser Pointer, Eraser, multi-color palettes, Smart Shape Snap, Undo/Redo, clear canvas, and PNG snapshot saving. |
| **AirVoice (Voice Control)** | Implemented | Background `QThread` speech-recognition listener (`airos/voice/voice_engine.py`) with natural-language aliases for apps, system actions, and drawing tools, paired with non-blocking `pyttsx3` TTS confirmations and a taskbar Voice HUD. |
| **Desktop Shell & Window Manager** | Implemented | Custom taskbar, Start menu, Control Center, Camera HUD, virtual workspaces, themes, wallpapers, and draggable/resizable/snappable windows. |
| **User Activity Records** | Implemented | SQLite-backed activity monitor (`airos/apps/user_records_app.py`) polling every 2.5s with metric cards, search, category filters (`App`, `Gesture`, `Voice`, `Auth`, `System`), JSON export, and clear-records controls. |
| **Lock Screen Overlay** | Implemented | Interactive lock-screen UI (`airos/desktop/login_overlay.py`) featuring a simulated fingerprint-style scan animation (`FingerprintSensorWidget` — touch/click/hover UI animation, not hardware biometric authentication) and a 4-digit security PIN fallback. |
| **Persistence & Privacy** | Implemented | Local JSON configuration (`~/.airos/config.json`) and SQLite storage (`~/.airos/airos.db`). Hand-tracking inference runs locally on-device with no video stored or streamed, plus a privacy mode and pause control. |

### Built-in Applications (`airos/apps/`)

- **Notes** — Note creation, editing, and SQLite persistence.
- **Calculator** — Large-target arithmetic interface.
- **File Manager** — Directory browsing and external file launching.
- **Gallery** — Image viewer with touchless navigation.
- **User Records** — Live activity monitor for app launches, gestures, voice commands, and lock-screen events with filtering and JSON export (`airos/apps/user_records_app.py`).
- **Gesture Tutorial & Calibration Wizard** — Guided gesture overview and sensitivity controls.
- **Settings & Personalization** — Theme/wallpaper selection, privacy mode, and opt-in PyAutoGUI native Windows control toggle.
- **Browser**, **Microsoft Hub**, **AI Persona Studio**, **Music Player**, and **Mindfulness** — Additional desktop utility views included in the shell.

---

## Gesture Reference

| Gesture | Hand Pose | Action |
| :--- | :--- | :--- |
| **Move Cursor** | Point index finger | Moves the adaptive on-screen pointer |
| **Left Click** | Quick pinch (thumb + index tip) | Triggers a left click on the hovered target |
| **Double Click** | Two consecutive pinches (`< 420 ms`) | Triggers a double-click |
| **Drag & Drop** | Hold pinch while moving hand | Drags active windows, sliders, or items |
| **Two-Finger Scroll** | Index and middle fingers extended together | Scrolls content vertically |
| **Open Palm** | All five fingers extended forward | Toggles the Start Menu |
| **Horizontal Swipe** | Swift sideways wave | Switches virtual workspaces |
| **V-Sign / Peace** | Index and middle fingers spread apart | Shows or hides the AirType virtual keyboard |
| **Emergency Pause** | HUD pause button or menu toggle | Freezes touchless tracking immediately |

---

## AirVoice Commands Reference

| Category | Example Spoken Phrases | Action |
| :--- | :--- | :--- |
| **AirDraw Control** | *"Start drawing"*, *"Draw on screen"*, *"Stop drawing"* | Opens or closes the drawing overlay |
| **Drawing Tools** | *"Pen"*, *"Highlighter"*, *"Eraser"*, *"Laser pointer"* | Switches the active annotation tool |
| **Ink Colors** | *"Color blue"*, *"Color red"*, *"Color green"*, *"Yellow"* | Changes the active drawing color |
| **Shape & Canvas** | *"Shape snap"*, *"Undo"*, *"Redo"*, *"Clear screen"*, *"Save drawing"* | Toggles geometry snapping, steps history, clears, or saves a PNG |
| **Launch Apps** | *"Open notes"*, *"Open calculator"*, *"Open browser"*, *"Files"*, *"Open records"* | Opens the corresponding built-in app |
| **System Actions** | *"Show desktop"*, *"Start menu"*, *"Virtual keyboard"*, *"Lock screen"* | Toggles desktop view, Start menu, AirType, or lock-screen overlay |
| **Workspaces** | *"Workspace one"*, *"Workspace two"* | Switches active virtual workspace |
| **Tracking & Audio** | *"Pause tracking"*, *"Resume tracking"*, *"Mute voice"*, *"Unmute voice"* | Controls gesture tracking or TTS confirmations |

---

## Screenshots & Demonstrations

No application screenshots or demo GIFs are currently committed to this repository. The image files under `assets/wallpapers/` are desktop background wallpapers used by the AirOS shell at runtime.

Once verified screenshots or short screen recordings are captured, they can be placed in a dedicated `docs/screenshots/` folder and linked here.

---

## Technology Stack

Verified directly against `requirements.txt` and the application source code:

| Technology | Role in AirOS |
| :--- | :--- |
| **Python (3.11+)** | Core application language and runtime |
| **OpenCV (`opencv-python>=4.8.0`)** | Webcam capture, frame processing, and DNN hand-model fallback |
| **PySide6 (`>=6.6.0`)** | Desktop shell, windowing, transparent overlays, HUDs, and `QThread` workers |
| **NumPy (`>=1.24.0`)** | Landmark geometry calculations, SSD anchor generation, and array operations |
| **SQLite (`sqlite3`, stdlib)** | Local persistence for application data (`~/.airos/airos.db`) |

**Additional / optional dependencies listed in `requirements.txt`:**
- `pyautogui>=0.9.54` — Opt-in native Windows mouse/keyboard bridge (disabled by default for safety).
- `SpeechRecognition>=3.10.0`, `pyttsx3>=2.90`, `PyAudio>=0.2.14` — Used by **AirVoice** for speech input and offline TTS feedback.
- `mediapipe>=0.10.0` — Commented out as optional (may be blocked by Windows 11 Smart App Control). `HandTracker` uses MediaPipe Tasks (`assets/models/hand_landmarker.task`) when available and automatically falls back to OpenCV DNN TFLite models (`assets/models/`).

---

## System Requirements

- **Operating System:** Windows 10 or Windows 11 (64-bit)
- **Python:** Python 3.11 or later
- **Hardware:** Standard built-in or USB webcam (microphone required for AirVoice)
- **Network (AirVoice STT only):** `airos/voice/voice_engine.py` uses `recognize_google()` for speech-to-text, which requires an active internet connection. Hand-tracking inference and `pyttsx3` TTS run locally.

---

## Installation & Setup

1. Clone the repository and move into the project directory:

   ```powershell
   git clone https://github.com/ShreyasHManju/CtrlShift.git
   cd CtrlShift
   ```

2. (Recommended) Create and activate a virtual environment:

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```

3. Install the required dependencies:

   ```powershell
   pip install -r requirements.txt
   ```

   > **Note:** On Windows, `PyAudio` may require a matching prebuilt wheel or Visual C++ Build Tools depending on your Python version. If you do not need AirVoice, the core hand-tracking desktop shell runs with `PySide6`, `opencv-python`, and `numpy`.

---

## Running the Application & Tests

### Launch via Batch Script (Windows)
Double-click `run_airos.bat` or run:

```powershell
.\run_airos.bat
```

### Launch Manually

```powershell
python main.py
```

### Run Unit Tests

```powershell
python -m unittest discover -s tests -p "test_*.py" -v
```

### Configuration & Troubleshooting
- Settings are saved at `~/.airos/config.json` and SQLite data at `~/.airos/airos.db`.
- **Camera not detected:** Close other apps using camera index `0` (Zoom, Teams, Camera) or update `camera_index` in `~/.airos/config.json`.
- **Tracking stability:** Use even front lighting and adjust sensitivity settings inside the Gesture Tutorial app.
- **Native Windows control:** Enable the opt-in PyAutoGUI bridge in AirOS Settings only when you want AirOS to control external Windows applications.

---

## Project Architecture & Folder Structure

```text
AIRos/
├── main.py                        # Application entry point & bootstrapper
├── run_airos.bat                  # One-click Windows launcher
├── requirements.txt               # Python dependency specification
├── README.md                      # Project documentation
├── airos/
│   ├── apps/                      # Built-in apps (12 modules: Notes, Calc, Files, Gallery, User Records, etc.)
│   ├── desktop/                   # Shell, Window Manager, Taskbar, Start Menu, Control Center,
│   │                              # Lock Screen overlay, AirType keyboard, AirDraw overlay, Voice HUD, Camera HUD, Themes
│   ├── gestures/                  # Gesture state machine, IntentLock, debouncing
│   ├── input/                     # Opt-in PyAutoGUI native Windows adapter
│   ├── storage/                   # JSON config & SQLite persistence manager
│   ├── vision/                    # Camera QThread, landmark data types, HandTracker
│   └── voice/                     # AirVoice command parser & background speech engine
├── assets/
│   ├── models/                    # Hand detector, landmarker task, and face-cascade model files
│   └── wallpapers/                # Desktop background wallpapers
└── tests/
    ├── test_airos.py              # Core AirOS tests
    ├── test_draw_and_voice.py     # AirDraw and AirVoice tests
    └── test_records_and_login.py  # User activity records & lock-screen UI tests
```

---

## Team & Hackathon Information

- **Team Name:** CtrlShift
- **Event:** BGSCET Zero One Chapter-2 Hackathon
- **Date:** 12 October 2026
- **Institution:** BGS College of Engineering and Technology
- **My Role:** Team Lead — guided teammates, coordinated development activities, and led the team throughout the project.

*AirOS is a collaborative team hackathon project developed by Team CtrlShift.*

---

## Limitations

- **Windows-focused:** The launcher script (`run_airos.bat`), fonts (`Segoe UI`), and optional native input bridge target Windows 10/11.
- **Lighting & camera sensitivity:** Standard 2D webcams depend on adequate lighting and a clear view of the user's hand.
- **AirVoice internet dependency:** Speech-to-text uses `SpeechRecognition`'s Google Web Speech API (`recognize_google()`), so voice recognition requires internet access.
- **Optional MediaPipe compatibility:** `mediapipe` is commented out in `requirements.txt` because Windows 11 Smart App Control can block native binaries; the tracker falls back to OpenCV DNN TFLite models when MediaPipe is unavailable.
- **Simulated lock-screen scanner:** `FingerprintSensorWidget` in `airos/desktop/login_overlay.py` is an interactive UI animation paired with a 4-digit PIN fallback, not hardware biometric fingerprint verification.
- **Microphone setup:** `PyAudio` installation can require platform-specific wheels on newer Python versions.

---

## Future Improvements

The following items are planned enhancements and are **not** currently implemented:

- Offline speech-to-text backend support so AirVoice works fully without internet access.
- Expanded automated test coverage across all built-in desktop apps and gesture edge cases.
- Dedicated application screenshots and short demo GIFs documenting each module.
- Cross-platform packaging and platform-specific native input adapters beyond Windows.
- User-customizable gesture-to-action mappings and AirVoice command profiles.

---

## Author & Repository Links

- **Repository:** https://github.com/ShreyasHManju/CtrlShift
- **Team Lead:** Shreyas HM — [GitHub](https://github.com/ShreyasHManju) · [LinkedIn](https://www.linkedin.com/in/connectshreyashm)
