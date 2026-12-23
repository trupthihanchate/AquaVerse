# AquaVerse — An Interactive 3D Underwater World

AquaVerse is a procedural, browser-based underwater exploration experience built for a Fundamentals of Computer Graphics (BCS501) demonstration. It combines a layered reef environment, animated marine life, three selectable depth zones, discovery landmarks and a glass-style expedition interface. All scene models and textures are generated in JavaScript; there are no paid or downloaded 3D assets.

## Objectives

- Demonstrate 3D modelling, hierarchical transforms, perspective projection, materials, lighting and animation in a practical scene.
- Build a navigable underwater environment with distinct shallow, mid-water and deep-water moods.
- Provide mouse and keyboard navigation, creature identification and a simple discovery system.
- Keep the implementation modular and approachable for a student project.

## Technologies and requirements

- HTML5 and CSS3
- JavaScript ES modules
- Three.js (WebGL 2 renderer)
- Vite development server
- A current Chrome, Safari, Firefox or Edge browser with WebGL 2 and hardware acceleration
- Node.js 18 or newer and npm

## Install and run

From the project directory in macOS Terminal:

```sh
npm install
npm run dev
```

Open the local URL Vite prints (usually `http://localhost:5173`). For a production build use `npm run build`; to serve that build locally run `npm run preview`.

## Controls and interactions

- Click **Start Exploration** to enter the world.
- Drag on the scene to orbit; scroll to zoom. Camera pitch and distance are clamped to keep the view above the seabed.
- Use W/A/S/D or arrow keys to move the view target.
- Click a fish, shark, turtle, jellyfish or stingray to show its field identification card. Click elsewhere or the × button to close it.
- Choose Shallow, Mid ocean or The deep to change the environment palette, fog, sunlight and viewing destination.
- Pause/resume animation, reset the view, and toggle particles, bubbles and sunlight rays in the control dock.
- Click the sunken ship, treasure chest or blue grotto to record a discovery. The counter updates once per landmark.
- Use **?** for a compact controls guide.

## Project structure

```text
index.html                  Opening screen, HUD and controls
src/main.js                 WebGL renderer, camera, animation, input and UI wiring
src/environment.js          Seabed, rocks, reefs, seaweed, fog, particles and bubbles
src/lighting.js             Ambient, hemisphere, directional and point lights
src/creatures/index.js      Procedural fish, shark, turtle, jellyfish and stingray models
src/objects/treasures.js    Sunken vessel and discoverable treasure landmarks
src/ui/style.css            Responsive opening screen and expedition interface
public/assets/              Reserved for optional future assets
```

## Main implementation and graphics concepts

The application creates a `THREE.Scene`, `THREE.PerspectiveCamera`, `THREE.WebGLRenderer` with an explicit WebGL 2 check, and a `THREE.Clock` driven `requestAnimationFrame` loop. Procedural geometry uses spheres, cylinders, cones, toruses, planes and custom curve tubes. A generated canvas texture maps fine sand variation onto the seabed. A triangulated height field adds terrain variation; rocks and coral are instanced as grouped meshes with varied transforms.

Creature models are built from grouped meshes. Their parts move with parent-child transforms: fish tails oscillate, turtle flippers flap, jellyfish bells pulse, and ray wings undulate. Creature trajectories use elapsed time and delta time, so movement remains smooth across refresh rates. The environment has `THREE.Points` particles and reusable bubble meshes. Lighting combines ambient, hemisphere, directional and point lights; zone changes update scene background, fog and light intensity.

A `THREE.Raycaster` resolves clicks against creature meshes and landmarks. The selected animal is highlighted and its generated field-guide information appears in the interface. The camera uses spherical coordinates for damped orbit and zoom, with keyboard movement and distance/pitch bounds.

## Screenshots for the report

Capture actual screenshots after launching the app in a browser (macOS: **Shift–Command–4** to select an area, or **Shift–Command–5** for screenshot options). Suggested frames:

1. Opening screen before starting.
2. Shallow reef with creature information panel open.
3. Mid-ocean zone with the HUD and control dock.
4. Deep zone showing jellyfish and discovery counter after finding a landmark.

Save the images under `screenshots/` and update the corresponding placeholders in `PROJECT_REPORT.md`. Screenshots are intentionally not fabricated or included by default.

## Limitations and future enhancements

The models and textures are procedural and stylized rather than photorealistic. The world uses a compact local region and a basic raycast discovery system; it does not include sound, saved progress, mobile touch gestures, asset streaming or collision-aware navigation. Further work could add authored PBR textures, richer skeletal creature rigs, audio, accessibility options, touch controls, and persistent discoveries. The external Google Fonts import is optional; system fonts remain available if offline.
