# OpenGL Rendering Engine

A 3D renderer I wrote in C++ and OpenGL without a game engine. It has up to 8 lights, a chrome sphere with live reflections, scenes defined in Lua, and an editor for changing everything while it runs.

![Reflection Sphere](Images/Reflection.gif)

## Overview

The engine loads 3D scenes described in Lua scripts, so I can change a scene without rebuilding. It supports up to 8 lights with per-pixel diffuse shading, a reflective sphere that re-renders the scene into a cubemap every frame, and an ImGui panel for tweaking values while it runs. The camera controls copy Maya's.

![Editor Overview](Images/editor_overview.png)

---

## Features

### Dynamic Multi-Light System

Up to 8 simultaneous lights with full control over position, color, intensity, and attenuation. Supports both point lights and directional lights with real-time toggling. Light gizmos visualize positions and directions directly in the viewport.

![Lighting Demo](Images/Lighting.gif)

### Real-Time Cubemap Reflections

A metallic reflection sphere captures the entire scene into a 256x256 cubemap each frame, then renders it with Fresnel-based chrome shading and sharp Blinn-Phong highlights. The highlights are only on this sphere; the rest of the scene is diffuse. Reflectivity, position, and scale are adjustable in real-time.

### Maya-Style Viewport Controls

The camera works like Maya: Alt+LMB to orbit, RMB+WASD to fly, MMB to pan, and the scroll wheel to zoom. You can select an object and drag it with the translate gizmo.

![Camera & Gizmo Controls](Images/Cam&Gizmos.gif)

### Lua Scene Scripting

Scenes, meshes, textures, and lights are defined in plain Lua files, so changing them doesn't need a recompile. Everything lives in two files: `config.lua` and `scene.lua`.

```lua
scene = {
    mesh_instances = {
        {
            name = 'Koenigsegg',
            position = { 3.0, 0.0, -1.0 },
            rotation = { -90.0, 0.0, 0.0 },
            scale    = { 0.12, 0.12, 0.12 },
            mesh = 'car'
        },
    },
    lights = {
        {
            enabled = true,
            position = { 3.0, 4.0, 3.0, 1.0 },
            diffuse = { 1.0, 0.92, 0.82, 1.0 },
            intensity = 2.0,
            atten_const = 1.0,
            atten_linear = 0.07,
            atten_quad = 0.01
        },
    }
}
```

### Live ImGui Editor

An inspector panel with sections for shader settings, each light, mesh transforms, the reflection sphere, and the camera. Changes show up right away.

![ImGui Editor](Images/imgui_editor.png)

---

## Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Windowing & Input | **SDL 3.4** | Cross-platform window, events, OpenGL context |
| Rendering | **OpenGL 4.1** + **GLEW** | Modern programmable pipeline, VAO/VBO/FBO |
| Shading | **GLSL 4.10** | Vertex, fragment, and reflection shaders |
| Math | **GLM** | Matrices, vectors, transformations |
| 3D Import | **Assimp** | OBJ/FBX/Blend model loading |
| UI | **Dear ImGui** | Immediate-mode editor interface |
| Scripting | **Lua 5.4** + **Sol2** | Scene and config definition |
| Textures | **STB Image** | PNG/JPG texture loading |
| Build | **MSVC v143** (VS 2022) | C++17, MSBuild |

---

## How a frame is drawn

1. **Cubemap pass:** render the scene six times from the reflection sphere's position into a 256x256 cubemap.
2. **Main pass:** draw the scene with diffuse lighting from up to 8 lights.
3. **Reflection pass:** draw the chrome sphere, sampling the cubemap with Fresnel.
4. **Overlays:** light gizmos, the translate gizmo, and the ImGui panel.

Scene data comes from `config.lua` and `scene.lua`, loaded through Sol2.

GPU time for the scene passes is measured with `GL_TIME_ELAPSED` timer queries and shown in the window title, along with draw call and triangle counts.

### Performance

Measured on my own PC at 2560x1440 on September 4, 2026:

| Triangles per frame | GPU time |
|---|---|
| 17.5M | 1.5 ms |
| 51.8M | 3.0 ms |
| 103M | 8.1 ms |
| 205.9M | 14.1 ms |

In the largest test, about 29M of those triangles are in the main view. The rest are the six reflection passes.

---

## Getting Started

### Prerequisites

- **Visual Studio 2022** (v143 toolset, C++17)
- **Windows 10/11** (x64)

### Build & Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/JakeeUp/Engine_OpenGLProject.git
   cd Engine_OpenGLProject/angd-6372-gl
   ```

2. **Open the solution:** `angd-6372-gl.sln`

3. **Set configuration** to `Debug | x64`

4. **Build and run.** Prebuilt x64 import libraries and DLLs for SDL3 3.4.2, GLEW 2.3.1, Assimp 6.0.4 (vc143), and Lua 5.4.8 are committed in `lib/x64/`, and their headers are in `include/`. The post-build step copies the DLLs next to the executable automatically. No extra setup is required.

### Adding Your Own Models

Drop any `.obj` file into `assets/`, then register it in `config.lua`:

```lua
config = {
    meshes = {
        my_model = 'assets/MyModel.obj'
    }
}
```

And instance it in `scene.lua`:

```lua
{
    name = 'My Model',
    position = { 0.0, 0.0, 0.0 },
    rotation = { 0.0, 0.0, 0.0 },
    scale    = { 1.0, 1.0, 1.0 },
    mesh = 'my_model'
}
```

---

## Controls

| Input | Action |
|-------|--------|
| **Alt + LMB Drag** | Orbit camera around target |
| **RMB + WASD** | Fly camera (FPS-style) |
| **RMB Drag** | Orbit (without WASD held) |
| **MMB Drag** | Pan camera |
| **Scroll Wheel** | Zoom in/out |
| **Q / E** (+ RMB) | Move camera down / up |
| **LMB** on gizmo arrow | Drag to translate selected object |
| **Escape** | Quit |

---

## Project Structure

```
Engine_OpenGLProject/angd-6372-gl/
├── angd-6372-gl.sln
├── angd-6372-gl/
│   ├── main.cpp                  # Application entry, rendering, UI, camera
│   ├── Shader.cpp / .h           # Shader compilation & uniform management
│   ├── Mesh.h                    # Mesh data structure
│   ├── SampleRange.h             # Performance sampling utility
│   ├── assets/
│   │   ├── shaders/
│   │   │   ├── basicVert.glsl    # Vertex shader (transforms + normals)
│   │   │   ├── basicFrag.glsl    # Fragment shader (multi-light diffuse)
│   │   │   └── reflectionFrag.glsl # Cubemap reflection + Fresnel + chrome
│   │   ├── Scripts/
│   │   │   ├── config.lua        # Mesh & texture paths, window settings
│   │   │   └── scene.lua         # Scene graph, lights, instances
│   │   ├── InteriorTest.obj      # Living room environment
│   │   ├── Koenigsegg.obj        # Car model
│   │   └── FinalBaseMesh.obj     # Human figure
│   └── imgui/                    # Dear ImGui (SDL3 + OpenGL3 backends)
├── include/                      # Third-party headers (SDL3, Sol2, STB, etc.)
├── lib/x64/                      # Prebuilt libraries & DLLs
└── glm/                          # GLM math library headers
```

---

## Lighting Setup

The default scene ships with a 5-point studio lighting rig:

| Light | Role | Color | Intensity |
|-------|------|-------|-----------|
| Key | Primary warm light, upper-right | Warm white | 2.0 |
| Fill | Cool blue, left side | Blue | 1.2 |
| Rim | Bright back light, above | White | 1.8 |
| Bounce | Subtle warm from below | Warm yellow | 0.5 |
| Accent | Dramatic side color | Magenta | 0.8 |

Three more lights are set up but turned off. You can turn them on from the UI.

---

Started as my project for ANGD 6372 at the University of the Incarnate Word.
