# 🏎️ Porsche 911 GT3 RS - WebGL 3D Configurator

An enterprise-grade, real-time 3D configurator for the Porsche 911 GT3 RS. 
Built from scratch focusing on high performance, photorealistic materials, and seamless UX across desktop and mobile devices.

<img width="3834" height="1786" alt="image" src="https://github.com/user-attachments/assets/93e2c1ec-b668-4cf6-936c-8b58a8a864e3" />


## ✨ Core Features
*   **High-Performance Rendering:** Optimized, maintaining visual fidelity without frying mobile GPUs.
*   **Seamless Camera Transitions:** Custom transition manager masking viewpoint changes (Exterior <-> Interior) with synchronized fade overlays.
*   **Real-Time Material & Color Changes:** Instantaneous updates across all paint finishes, wheel options, and interior trims with zero delay or lag (unlike traditional web configurators).
*   **Smart Hotspots & Auto-Focus:** UI interactions (e.g., changing seatbelt colors) automatically trigger camera animations to the optimal viewing angle.

## 🛠️ Tech Stack
*   **Core:** React + TypeScript + Vite
*   **3D Engine:** Three.js + React Three Fiber (R3F)
*   **3D Utilities:** `@react-three/drei`
*   **Performance Monitoring:** `r3f-perf`

---

## 📦 Asset Pipeline & Optimization

To achieve fast loading times, this project relies on a strict asset optimization pipeline.

### 1. 3D Models (`gltfjsx`)
The base model is processed via `gltfjsx` to generate declarative React components, allowing imperative control over materials, geometry, and shadow properties directly in the JSX.
Run the generator using:
```bash
npm run generate
```

### 2. Texture Compression (KTX2)
Textures are heavily compressed into the `KTX2` format (UASTC/ETC1S) to drastically reduce VRAM usage and network payload. 
The custom compression script (`scripts/compressTextures.js`) uses `toktx`.

**How to use the compression script:**
Currently, the script is configured manually per folder. To compress a new batch of textures:
1. Open the script.
2. Update the `RAW_DIR` and `OUT_DIR` variables to target your specific texture folder.
3. Run the script:
```bash
npm run compress
```

---

## ⚠️ Important Technical Notes (Gotchas)

### 1. Three.js r182 & SoftShadows Crash
Currently, the project is strictly pinned to version `three@0.181.0`. 
Updating to release `0.182.0` or higher causes a fatal WebGL compiler crash (`Shader Error: 'unpackRGBAToDepth' no matching function overload found`). This is due to an ongoing incompatibility between the `<SoftShadows />` component from `@react-three/drei` and the new native Depth Textures system introduced in r182. 
**Do not update `three` until the official `drei` repository patches this for WebGPU/r182.**

### 2. KTX2 Compression on Normal Maps
When compressing Normal Maps using `toktx`, **do not use the `--normal_mode` flag**. 
The `--normal_mode` flag strips the Z-coordinate for optimization, assuming the shader will reconstruct it. However, Three.js's `MeshPhysicalMaterial` requires the Z-coordinate to correctly calculate light bounces. Using that flag will result in flat, broken materials. This script explicitly uses standard UASTC encoding for normal maps to preserve the Z-axis.

---

## 🚀 Local Setup

1. Clone the repository:
   ```bash
   git clone [https://github.com/yourusername/porsche-configurator.git](https://github.com/yourusername/porsche-configurator.git)
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

## 🤝 Credits & Acknowledgements
*   **3D Base Model:** [Porsche GT3 RS](https://sketchfab.com/3d-models/porsche-gt3-rs-e738eae819c34d19a31dd066c45e0f3d) by [BlackSnow02](https://sketchfab.com/BlackSnow02) on Sketchfab, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Modified and optimized for this project.
*   **Carbon Fiber Twill:** [Fabric004](https://ambientcg.com/view?id=Fabric004) by ambientCG (CC0).
*   **Carbon Fiber Forged:** [Automotive Carbon Fibre: The 1K Carbon Collection](https://partmanpartmachine.gumroad.com/l/ffNXi) by Part Man. Part Machine.
*   **Aluminum:** [Metal009](https://ambientcg.com/view?id=Metal009) by ambientCG (CC0).
*   **Leather:** [leather_red_02](https://polyhaven.com/a/leather_red_02) by Poly Haven (CC0).
*   **Media/HDRI References:** LR media on YouTube.

The MIT license covers the source code of this project. Third-party assets remain under their respective licenses.
