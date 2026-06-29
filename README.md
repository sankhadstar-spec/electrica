# electrica
this is an interactive web-based hand-tracking application called Handy AI built using MediaPipe Hands and rendered onto an HTML5 Canvas.
# ⚡ Handy AI - Interactive Hand Tracker

Handy AI is a futuristic, browser-based real-time gesture tracking and visual FX experience. Powered by **Google MediaPipe Hands**, it translates physical hand movements into beautiful interactive digital art—featuring neon particle sparks, interlocking lightning arcs, and an underlying Matrix digital rain backdrop that reacts directly to your velocity.

All of this is bundled in a single, high-performance, zero-installation HTML file with a sleek glassmorphism HUD overlay.

---

## ✨ Features

* **Real-time Hand Tracking:** Tracks up to 2 hands simultaneously with high precision using MediaPipe CDNs.
* **Reactive Matrix Backdrop:** A cascading digital rain background layer that speeds up dynamically when you wave or sway your hands rapidly.
* **Dynamic FX & Drawing:**
    * `Pinch Gesture (Thumb + Index)`: Actively draws glowing neon lines on screen and erupts a flurry of colorful particles.
    * `Open Hand + Wave Configuration`: Gradually clears and wipes the drawing canvas.
    * `Two-Hand Combo`: Bridging both index fingers spawns randomized, glowing electrical lightning arcs between them.
* **Glassmorphism Performance HUD:** Shows real-time system performance status, including active hands detected, raw frame calculations (System FPS), and current gesture states (`Idle`, `Tracking`, `Pinch Active`, `Wiping Screen`, `Dual Arc Combo`).
* **Fully Mirrored & Responsive:** Seamlessly stretches across any display size and mirrors camera output for natural, intuitive spatial feedback.

---

## 🚀 Live Demo & Getting Started

Because the project relies entirely on client-side JavaScript via CDNs, it requires zero server setup.

### Run Locally
1. Clone this repository or download the source code.
2. Open the `.html` file directly in any modern web browser (Chrome, Edge, Brave, or Safari recommended for WebGL/Camera performance).
3. Grant camera permissions when prompted by your browser.

---

## 🎮 Play Guide & Gestures

| Gesture | Interaction | Visual Output |
| :--- | :--- | :--- |
| **Pinch** *(Thumb + Index)* | Bring tips together and move | Draws custom neon vectors + spawns explosive sparks |
| **Two Hands** | Bring both Index finger tips near each other | Interlocking electrical lightning arcs |
| **Sway Fast** | Move your wrist rapidly across the frame | Speeds up the background Matrix rain cascade |
| **Open Hand** | Spread all fingers open and wave | Fades out and wipes the drawing canvas board clean |

---

## 🛠️ Technology Stack

* **Frontend Architecture:** HTML5, CSS3 (Glassmorphism UI layout, custom keyframes)
* **Core Engine:** HTML5 Canvas API (Context 2D particle rendering & mathematical lightning array logic)
* **Machine Learning Model:** [Google MediaPipe Hands](https://github.com/google-ai-edge/mediapipe)
* **Hardware Interface:** MediaPipe Camera Utilities (`camera_utils.js`)

---

## 📝 Performance Notes

* **Lighting Matters:** For the best tracking results, ensure your environment is well-lit and your background isn't overly busy.
* **Resource Friendly:** The raw webcam video feed opacity is dialed back to `0.35` behind the graphics layer to ensure smooth rendering and allow the visual neon glow effects to pop beautifully without dragging down GPU resources.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE). Feel free to fork it, add wacky new gesture behaviors, and make it your own!
