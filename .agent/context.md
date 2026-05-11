# CONTEXT: jabaro Landing Page Project

## Project Identity
- **Project Name**: jabaro
- **Type**: Autonomous Security & Inspection Robot Platform
- **Tagline**: "Securing the perimeter, one frame at a time."
- **Audience**: Security firms, facility managers, industrial inspectors, defense contractors, smart building operators.

---

## What is jabaro?
jabaro is an advanced autonomous mobile robot built for **Inspection and Security** operations. It combines:
- **AI Vision** (YOLOv8 + OpenVINO) for real-time human detection
- **Facial Recognition** (LBPH) to verify identities
- **Mecanum Wheels** for omni-directional movement (360° strafing)
- **Ultrasonic Sensors** (HC-SR04) for obstacle avoidance
- **Dual-Controller Architecture** (Arduino + Raspberry Pi or similar)
- **Dual Connectivity** (UDP for motion commands + WebSocket/HTTP for video streaming)

---

## Core Capabilities to Highlight
1. **Intrusion Detection** — YOLOv8 AI detects humans in real-time, triggers video recording
2. **Face Recognition** — LBPH algorithm distinguishes authorized vs unauthorized personnel
3. **Omni-Directional Mobility** — Mecanum wheels allow movement in any direction
4. **Autonomous Patrol** — Grid-based patrol with 90° obstacle evasion, no human needed
5. **Target Following** — Locks onto and follows a detected human at safe distance
6. **Live Video Stream** — Low-latency MJPEG stream for remote inspection
7. **Ultrasonic Shield** — Real-time distance sensing, auto-stop on obstacle

---

## Operational Modes (4 Modes)
| Mode | What It Does |
|---|---|
| Manual Override | Operator controls via WASD/QE keyboard interface |
| Autonomous Patrol | Self-navigates, sweeps facility, avoids obstacles |
| Follower Mode | Tracks and follows a target continuously |
| Verification Mode | Activates facial recognition at access points |

---

## Tech Stack (for "Under the Hood" section)
- **Computer Vision**: YOLOv8 (optimized with OpenVINO for edge inference)
- **Face Recognition**: LBPH Algorithm
- **Communication**: UDP (motion control) + WebSocket/HTTP (video & telemetry)
- **Sensors**: HC-SR04 Ultrasonic
- **Movement**: Mecanum Wheel Drive System
- **Streaming**: MJPEG live video
- **Logging**: Timestamped event logs with detection confidence scores

---

## Future Roadmap (Teaser Section)
- 🔥 **Thermal Imaging** — Fire detection & night vision
- 🗺️ **SLAM Mapping** — Autonomous mapping + return-to-base
- 🎙️ **Audio Intercom** — Remote voice communication

---

## Visual/Aesthetic Direction for the Landing Page
- **Theme**: Dark, military-industrial, high-tech. Think: dark backgrounds (#0a0a0f), neon accent colors (electric cyan #00d4ff or green #00ff88), terminal-like fonts.
- **Mood**: Authoritative, cutting-edge, trustworthy, futuristic
- **NOT**: Consumer-friendly, soft, pastel, playful
- **Sections to include**:
  1. Hero (robot name, tagline, CTA button)
  2. What is jabaro? (overview)
  3. Core Capabilities (icon cards)
  4. Operational Modes (tabs or grid)
  5. Tech Stack (logos/badges)
  6. Future Roadmap
  7. Footer with tagline

---

## Tone & Copy Voice
- Professional, confident, technical
- Short punchy sentences
- Use military/security terminology: "ISR", "perimeter", "target acquisition", "autonomous"
- Arabic-friendly: the brand name "jabaro" stays in Latin script always

---

## Important Notes for the AI
- The landing page is **single-page HTML** (one file, no frameworks needed)
- Use **Google Fonts** for typography (suggest: JetBrains Mono for code/tech elements + Rajdhani or Exo 2 for headings)
- All animations should be CSS-based (no heavy JS libraries)
- Must be **responsive** (mobile + desktop)
- Color palette: Deep black (#0a0a0f), Dark navy (#0d1117), Cyan accent (#00d4ff), Green accent (#00ff88), White text (#f0f0f0)
- Add subtle **scanline or grid overlay** effect for cyberpunk feel
- Robot capabilities should be shown as **animated stat cards**
- Include a **"Live Feed" mockup** section (static design, not real video)