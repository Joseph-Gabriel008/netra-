# 👁️ Netra — Spatial AI Vision Guide

> **See through sound.** A real-time spatial vision assistant for the visually impaired powered by **Gemini 2.5 Flash**, **3D Web Audio panning**, **urgency-modulated speech**, and **on-device fallback heuristics**.

---

## 📌 Problem & Vision

Over **250 million visually impaired people** worldwide navigate an environment designed almost exclusively for sighted individuals. While traditional tools like white canes and guide dogs assist with physical obstacles directly at ground level, they cannot provide **contextual scene awareness** — such as identifying incoming people, low overhangs, street signs, step heights, or answering spontaneous visual questions.

**Netra** (Sanskrit for *"Eye"*) bridges this gap by acting as a real-time AI sighted guide. Netra captures video frames, analyzes them using **Google Gemini 2.5 Flash**, and translates visual scenes into **3D spatial audio beeps** followed by **natural guide narration**.

---

## ✨ Key Features & Technical Highlights

### 1. 🔊 Stereo Spatial Audio Cues (Web Audio API)
- **Real 3D Panning:** Uses browser `AudioContext` and `StereoPannerNode` to play a 180ms directional tone **before** speaking each description.
- **Directional Parsing:** Natural language processing identifies spatial keywords (`"left"` → pan -0.85, `"right"` → pan +0.85, `"ahead"` / `"center"` → pan 0.0).
- **Acoustic Distinction:** High-pitched 880Hz sawtooth tone for hazards vs. 520Hz sine tone for regular context.

### 2. ⚡ Urgency-Modulated Speech Synthesis
- **Safety-First Speech:** When immediate hazards are detected (e.g., stairs, cars, low overhangs), Netra automatically increases TTS rate to **1.3x** and pitch to **1.25x** for immediate audible urgency.
- **Calm Guide Narration:** Standard environmental context is spoken at a calm, natural **1.05x** speed.

### 3. 🧠 Multimodal Vision powered by Gemini 2.5 Flash
- Leverages **Gemini 2.5 Flash** for sub-second multimodal vision inference.
- **Strict Safety Prioritization:** 1) Immediate hazards → 2) People and direction → 3) General environmental surroundings.
- Concise guide output capped at ~20 words without conversational filler ("I see").

### 4. 🔌 Simulated Offline Fallback Architecture
- Demonstrates Netra's **offline-first design principle** via a single toggle switch (`Offline: ON / OFF`).
- Performs local canvas `getImageData()` pixel luminance sampling across upper and lower spatial frames to generate instant on-device safety heuristics (*"Low light environment detected"*, *"Bright open space ahead"*, *"Shadow or step down detected on ground level"*).

### 5. 👁️ Visual Accessibility Mode (High Contrast)
- Tailored for low-vision users who retain partial sight.
- Toggles a high-visibility theme: pure `#000000` pitch-black background, stark `#FFFF00` yellow typography, 3px solid contrast borders, and focus rings.

### 6. ⏱️ Latency & Benchmarking Counter
- Displays live execution latency (`⏱️ 0.82s`) for transparency during pitches and live judging.

### 7. 📜 Collapsible Narration History Log
- Tracks the last 5 narration entries with timestamps, spatial tags (`Left ◄`, `Right ►`, `Center ▲`), latency counts, and color-coded hazard badges.

### 8. 🎤 Hands-Free Voice Question Answering
- Users can tap `"Ask a Question"` to speak naturally (using `SpeechRecognition`). Netra captures the frame and answers specific user questions in real-time.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[📷 Camera Feed] --> B[HTML5 Canvas Capture]
    B --> C{Operation Mode}
    
    C -->|Online Mode| D[Gemini 2.5 Flash Vision API]
    C -->|Offline Mode| E[On-Device Luminance & Spatial Heuristic Engine]
    
    D --> F[Narrative Output Text]
    E --> F
    
    F --> G[Spatial Direction Extractor]
    G --> H[3D Web Audio Stereo Panner]
    H --> I[Urgency Modulated TTS Speech Engine]
    
    F --> J[Live Caption & Narration History Log]
```

---

## 🛠️ Technology Stack

| Component | Technology / API |
| :--- | :--- |
| **Frontend UI** | HTML5, Vanilla CSS3 (Custom Design System, Glassmorphism + High Contrast) |
| **Logic & State** | Vanilla JavaScript (ES6+, No External Libraries or Frameworks) |
| **Multimodal AI** | Google Gemini 2.5 Flash (`models/gemini-2.5-flash:generateContent`) |
| **Spatial Audio** | Web Audio API (`AudioContext`, `StereoPannerNode`, `OscillatorNode`) |
| **Voice & Speech** | Web Speech API (`SpeechSynthesis`, `webkitSpeechRecognition`) |
| **Vision & Canvas** | HTML5 Canvas API (`drawImage`, `getImageData`), MediaDevices (`getUserMedia`) |

---

## 🚀 Quick Start Guide

Netra requires **no build step, no npm install, and no external dependencies**. It runs natively in any modern web browser (Chrome, Edge, Safari, Firefox).

### 1. Running Locally
Simply clone the repository and open `index.html` in your web browser:
```bash
git clone https://github.com/Joseph-Gabriel008/netra-.git
cd netra-
# Open index.html directly in your browser
```

### 2. Supplying a Gemini API Key
To test live online inference with Gemini 2.5 Flash:
1. Append your Gemini API key as a URL parameter:
   ```
   file:///path/to/netra-/index.html?key=YOUR_GEMINI_API_KEY
   ```
2. Alternatively, switch to **`Offline Mode`** (`🔌 Offline: ON`) to test the zero-latency on-device heuristic engine without an API key.

---

## 🎯 2-Minute Pitch & Judging Walkthrough

Follow these steps for a live demo for hackathon judges:

1. **Start Narration:** Click **`▶ Start narrating`** and allow camera permissions. Notice the camera feed activating with the live status pill.
2. **Experience Spatial Audio:** Wave your hand or position an object to the **left** or **right** of the camera. Listen for the spatial audio tone panning to your left/right ear before the description is spoken.
3. **Hazard Alert Urgency:** Cover part of the camera or point at ground steps. Observe how hazard warnings trigger a faster (1.3x) speech rate and higher pitch tone.
4. **Test Offline Mode:** Click **`🔌 Offline: OFF`** in the top right to switch to **`Offline: ON`**. Cover the lens to see instant on-device luminance heuristics (*"Low light environment detected"*).
5. **Test High Contrast Mode:** Click **`👁️ High Contrast`** to demonstrate the high-visibility interface designed for low-vision accessibility.
6. **Ask a Question:** Click **`🎤 Ask a question`** and ask *"What color is this object?"*. Netra answers directly based on the live camera frame.
7. **Inspect History & Latency:** Expand the **`Recent Narration History`** panel to view recorded timestamps, latency scores, and directional tags.

---

## 🔮 Future Roadmap

- 🕶️ **Wearable Hardware Integration:** Porting the feed capture to Ray-Ban Meta smart glasses and Raspberry Pi Zero wearable cameras.
- 📱 **On-Device Quantized Model:** Deploying an on-device quantized Gemini Nano / TFLite model via WebGPU for complete offline multimodal vision.
- ⌚ **Haptic Feedback Belt/Band:** Transmitting spatial directionality to wearable haptic vibration motors via Web Bluetooth (BLE).

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.

*Built with ❤️ for accessible vision technology using Google Gemini 2.5 Flash.*