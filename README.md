# ShaderMap Sandbox 🎧🎨

**ShaderMap Sandbox** is a real-time, interactive 3D audio-visualizer and GLSL shader environment. It transforms audio frequencies into a live, scrolling 3D terrain map and allows users to dynamically edit the fragment shader to customize the visual experience directly in the browser.

## Spatial Audio Structure

The core audio-reactive engine is built on top of the Web Audio API and maps frequency data to physical 3D geometry dynamically:

*   **Audio Context & Analysis**: The application leverages `AudioContext` and an `AnalyserNode` with an FFT size of 512 to capture frequency data from uploaded or dropped audio files.
*   **Terrain History Pipeline**: The 3D terrain is rendered as a scrolling plane (64x64 segments). Each frame, frequency data updates the "front" edge of the terrain, while previous frames' data is shifted backwards, creating a continuous streaming landscape.
*   **Anti-Spike Frequency Mapping**: Frequencies are distributed across the terrain width using a custom bell-like distribution curve. Sub-bass frequencies balance along the outer wings, while mid-range frequencies sit smoothly across the center.
*   **Gaussian Smoothing**: To prevent harsh spikes and artifacts in the geometry, a Gaussian-bell smoothing dampener is applied to the raw frequency height calculations, resulting in a cohesive and visually pleasing physical topography.

## User Interactive Map Layout

The sandbox is designed with an intuitive, two-pane layout to balance code editing with 3D visualization:

*   **Sidebar Control Panel**:
    *   **Dropzone**: A prominent drag-and-drop area for users to easily load local audio files. Clicking it also opens a file picker.
    *   **Uniforms Reference**: A quick-reference guide detailing the available GLSL uniforms (e.g., `vHeight`, `u_time`, `u_audio`) accessible in the fragment shader.
    *   **Live GLSL Editor**: A built-in code editor for the fragment shader. As you type, the shader is recompiled and applied to the terrain instantly, allowing for live-coding visual effects without page reloads. Includes a dynamic error overlay that highlights compilation issues.
*   **3D Canvas Display**:
    *   **Interactive Viewport**: The main stage featuring the 3D terrain rendered with Three.js. It supports full camera controls via `OrbitControls`—left-click and drag to orbit, right-click to pan, and scroll to zoom.
    *   **HUD Overlay**: Provides quick keyboard and mouse instructions, ensuring users know how to navigate the 3D space and interact with the engine.
