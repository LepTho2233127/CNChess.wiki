# CNChess - Automated Chess System

<div align="center">

<img width="320" height="240" alt="IMG_8428 (online-video-cutter com) (2)" src="https://github.com/user-attachments/assets/1b293a02-342d-4a35-92ec-e3df5d5237a5" />

An open-source automated chess system that combines robotics, computer vision, and a Stockfish powered algorithm to play against you.


</div>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [System Requirements](#system-requirements)
- [Quick Start](#quick-start)
- [Documentation](#documentation)
- [Hardware](#hardware)
- [Software Stack](#software-stack)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

**CNChess** is an automated chess-playing robot designed for educational and hobbyist purposes. It automatically detects your moves through computer vision and responds with chess moves using Stockfish, the strongest chess engine available to the public.

**What you can do:**
- Play full chess games against a chess engine
- Watch the robot detect and respond to your moves in real-time
- Calibrate and customize the system for your setup
- Modify the code and contribute improvements

---

## Features

✅ **Real-time move detection** via webcam  
✅ **Virtual opponent** powered by Stockfish engine  
✅ **Automatic piece movement** using stepper motors and magnetic servo gripper  
✅ **Fully configurable** hardware and software  
✅ **Open source** (see LICENSE for details)  

---

## System Requirements

### Hardware
- ESP32-C3 microcontroller
- Stepper motors (NEMA 17)
- MG90s servo motor
- Webcam (720p or higher recommended)
- Chess board (see [Building Instructions](Building-instructions))
- Assorted electronics (see [Electronics](Electronics))

### Software
- **Python 3.8+** (with PyQt6, OpenCV, python-chess)
- **PlatformIO** for firmware
- **Stockfish 4.0.5** (bundled)

---

## Quick Start

### 1. Prerequisites
- [ ] Hardware assembled (see [Building Instructions](Building-instructions))
- [ ] Serial port available

### 2. Set up code
Information to set up for software development is available in the [README.md](https://github.com/LepTho2233127/CNChess/blob/main/README.md)

### 3. PLAY :)
Connect your computer to the camera and to the ESP-32 and play the game