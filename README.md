# ✦ VibeStation ✦

A real-time procedural lo-fi ambient audio synthesizer and terminal ASCII waveform visualizer built with **Python**, **NumPy**, **Pygame-ce**, and **Rich**.

## Live Demo

https://github.com/user-attachments/assets/8c213ad6-d739-42ba-a608-bae227ee480c

## Features
* **Procedural Audio Synthesis:** Generates warm D minor 9 chords, subtle LFO tape warble, and vinyl crackle mathematically in real time using `numpy` and `pygame-ce`—no external `.mp3` or `.wav` files required.
* **Live Terminal Visualizer:** Renders an animated, color-coded ASCII audio waveform directly in your terminal alongside focus quotes and a session timer using `rich`.
* **Zero-Friction Launcher:** Includes `run_station.bat` for instant one-click startup on Windows without manually activating virtual environments.

## Tech Stack
- **Python 3.10+** (Tested on Python 3.15)
- **pygame-ce** — Low-latency audio playback and mixer control
- **numpy** — Real-time waveform and frequency synthesis
- **rich** — Live terminal UI layout and animated styling

## Quick Start (Windows)
1. **Clone the repository:**
   ```bash
   git clone https://github.com/nirupam347-dot/Vibestation.git
   cd Vibestation
