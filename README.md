# 🌲 The First Night — Minecraft Survival Portfolio Website

[![Vite](https://img.shields.io/badge/vite-%23646CFF.svg?style=flat&logo=vite&logoColor=white)](https://vitejs.dev/)
[![React](https://img.shields.io/badge/react-%2320232a.svg?style=flat&logo=react&logoColor=%2361DAFB)](https://reactjs.org/)
[![Three.js](https://img.shields.io/badge/three.js-%23000000.svg?style=flat&logo=three.js&logoColor=white)](https://threejs.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg?style=flat)](#license)

An immersive, fully interactive **3D WebGL portfolio website** themed after a player's first night of survival in Minecraft. Developed as a first-person voxel adventure game, the experience is divided into **6 cinematic interactive scenes** representing survival milestones.

---

## 🎮 Explore the Live Demo
*(Insert your live URL link here!)*

---

## 🕹️ Gameplay & Navigation Controls
- **Scroll (Wheel/Swipe):** Seamlessly transition cinematically between scenes.
- **Mouse Look:** Click on the canvas to lock the pointer (Pointer Lock API) for standard Minecraft-style first-person look controls. (Press `ESC` to release).
- **Free Roam:** While in free roam mode, use the **[W][A][S][D]** keys to walk around within the bounds of the active scene.
- **Interactions (Left Click):** Punch the Oak Tree (Scene 2) or Mine the Cobblestone (Scene 4) with your hand/tool!

---

## 🌟 Key Features
- **Block Highlights:** Pixel-perfect selection outlines highlight target blocks when looked at or hovered, exactly like the block selector in real Minecraft.
- **Interactive HUD & Teleport Console:** Real-time XP Bar, hearts, food hunger shanks, F3 Telemetry coordinates overlay, and a bedrock console supporting commands like `/help`, `/time set day`, and `/tp [scene]`.
- **Procedural Pixel-Art Textures:** Voxel textures (dirt, grass, stone, wood, leaves, crafting table, and ores) are generated dynamically in memory on startup using canvas-based seed noise.
- **Dynamic Cave Water Cascades & Drips:** Waterfalls flow down the cave wall with point lighting and splash mist particles, and ceiling droplets fall, splashing into floor ripples.
- **Glowing Voxel Ores & Lava Pool:** Embedded Gold, Diamond, Lapis, and Redstone ores emit self-illumination (emissive map lighting) in the dark.
- **Swaying Leaves & Cloud Physics:** Oak tree leaves drop wind-blown leaf particles, and clouds in the sky drift naturally and wrap around.
- **Twinkling Starfield:** A custom starfield shader twinkles at sunset/night and stretches into warp-speed streaks during space wormhole travel.

---

## 🛠️ Tech Stack
- **Core Framework:** React 18, React Three Fiber (R3F), Three.js
- **Animation Engine:** GSAP (GreenSock Animation Platform)
- **State Management:** Zustand
- **Build System:** Vite
- **Styling:** Vanilla CSS3

---

## 📦 Getting Started & Running Locally
Follow these simple steps to run the project locally on your machine.

### Prerequisites
Make sure you have Node.js (version 16 or higher) and npm installed.

### Installation
1. Clone or download the repository:
   ```bash
   git clone https://github.com/your-username/the-first-night.git
   cd the-first-night
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Launch the development server:
   ```bash
   npm run dev
   ```
4. Open your browser and navigate to `http://localhost:5173`.

### Production Build
To compile the minified production assets, run:
```bash
npm run build
```

---

## 📄 License
This project is licensed under the **MIT License**. See the [LICENSE](./LICENSE) file for details.

## ⚖️ EULA
Usage of this project is governed by the **End-User License Agreement**. See the [EULA.md](./EULA.md) file for details.
