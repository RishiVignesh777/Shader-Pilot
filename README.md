# SHADER PILOT

Fly a fractal-generated ship through an infinite raymarched 3D world — rendered entirely by a live GLSL fragment shader, no pre-built assets. Beyond flying, you can talk to the shader itself: describe a visual change in plain English and Gemini rewrites the GLSL on the fly, or just drag sliders to tweak it yourself.

![screenshot](link-to-a-screenshot-or-gif)

## 🎮 Play it

👉 **[Play live here](https://rishivignesh777.github.io/Shader-Pilot/)**

## 🕹️ Controls

| Action | Key |
|---|---|
| Thrust forward / reverse | `W` / `S` |
| Strafe left / right | `A` / `D` |
| Ascend / descend | `Space` / `Shift` |
| Pitch and yaw (look) | Arrow keys |
| Toggle this shortcuts guide | `?` |

Touch users get an on-screen D-pad with the same controls. Press `?` any time to open an interactive flight-pad overlay showing exactly which keys are currently held.

## 🧠 Talk to the shader

Type a request like *"make it more blue"* or *"add a twist effect"* and Gemini decides how to handle it — adjusting existing sliders, writing a brand-new slider-controlled effect into the shader, or even rewriting the camera system to add flight controls to a static scene. Select any snippet of the shader code and ask for a plain-English explanation of what it does. Hit a compile error? One click sends it to Gemini to diagnose and fix.

## 🌍 Terraform the world

Hold the Terraform button (or its key) to let the fractal world itself gradually drift and reshape around you in real time — a slow-building power meter that nudges the underlying shader parameters as you hold it.

## 🚀 The ship

The ship isn't a model — it's a second raymarched SDF fractal, built from folding and twisting math, with engine glow, banking, and maneuvering lights that react live to how you're flying.

## 🔊 Procedural soundtrack

An ambient drone, generative arpeggios, and rhythm layer are synthesized live via the Web Audio API — and can be patched to your flight telemetry (speed, altitude, pitch, proximity to obstacles) so the music itself responds to how you fly.

## 💾 Sessions

Save your current shader, sliders, and ship/audio configuration as a session file, reload it later, or share a session via a URL. The example scene bundled with the game is a cyberpunk skyline built on a fractal technique originally shared by [@XorDev](https://x.com/XorDev/status/1631809422866489344).

## 🛠 Built with

- Google AI Studio
- React + TypeScript + Vite
- Raw WebGL2 (hand-written GLSL, no Three.js or other 3D engine)
- Gemini API for live shader generation, explanation, and error fixing
- Web Audio API for procedural, flight-reactive sound

## 💻 Run it locally

```bash
git clone https://github.com/RishiVignesh777/Shader-Pilot.git
cd Shader-Pilot
npm install --legacy-peer-deps
```
Create a `.env.local` file with `GEMINI_API_KEY=your_key_here` to enable the AI features, then:
```bash
npm run dev
```

## 📄 License

MIT
