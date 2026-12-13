# GlamGaze (PixelGlitz) — AI Vanity & AR Makeup Studio

A real-time, client-side computer-vision and generative AI web application that analyzes facial landmarks, skin undertones, and outfit colors in the browser to render live AR makeup overlays and recommend matching lip products from your personal vanity.

> **Status:** Complete (`v1.0`)

## ✨ Key Features
* **Facial Geometry & Automated AR Makeup:** Tracks 468 3D facial landmarks via MediaPipe Face Mesh to classify eye shapes (*Almond*, *Round*, *Hooded*, *Downturned*) and face shapes (*Round*, *Heart*, *Oval*), dynamically rendering Bézier-curved winged eyeliner and multiply-blended cheek blush.
* **Exposure-Calibrated Skin & Outfit Detection:** Samples forehead, inner-cheek, and chest pixels after camera auto-exposure warmup using luminance, RGB-to-HSL, and multi-frame consensus locking (`🔒`) to detect skin depth, undertone, and top color without frame flicker.
* **Aesthetic Vibe Presets:** One-click transformations for *Smart AI Fit*, *Douyin Doll*, *Rabbit Tongue*, *Siren Glam*, and *Clean Girl*.
* **AI Vanity Lip Advisor:** Integrates the **Google Gemini API** (with an offline shade-matching fallback) to cross-reference your skin tone, outfit palette, and vibe against the lip products you actually own.

## 🛠️ Tech Stack
* **Frontend & Graphics:** HTML5, CSS3 (Glassmorphism UI), Vanilla JavaScript, HTML5 Canvas (`multiply` compositing & offscreen pixel sampling)
* **Computer Vision:** MediaPipe Face Mesh (`@mediapipe/face_mesh`) & WebRTC
* **Generative AI:** Google Gemini REST API (`gemini-3.8-flash` / `gemini-2.5-flash-lite`)

## 🚀 How to Run
1. Open `index.html` via a local server (e.g., VS Code Live Server) or GitHub Pages and allow webcam access.
2. *(Optional)* Click **🔑 AI Key** in the app bar and paste a free Google AI Studio API key to unlock live shade matching for any lip product worldwide.
