# AquaVerse: An Interactive 3D Underwater World

**Course:** Fundamentals of Computer Graphics (BCS501)  
**Project type:** Browser-based 3D graphics demonstration  
**Student:** _Add student name and USN_  
**Institution:** _Add institution and department_

## 1. Abstract

AquaVerse is an interactive underwater exploration application implemented with JavaScript, Three.js and WebGL 2. The scene contains a generated seabed, reefs, rocks, sea plants, underwater particles, bubbles and five types of marine creatures. A visitor can orbit and zoom the camera, move the view with the keyboard, select creatures for a short description, switch among three depth zones and discover three landmarks. Procedural geometry and a generated sand texture avoid reliance on downloaded models. The project demonstrates transformations, hierarchical modelling, perspective projection, lighting, material properties, texture mapping, particle systems, raycasting and time-based animation.

## 2. Objectives

- Create a navigable 3D underwater scene in a browser.
- Apply core computer graphics concepts from BCS501 to a cohesive environment.
- Model recognizable marine animals from grouped geometric parts and animate their motion.
- Provide direct user interaction through camera navigation, selection and environment controls.
- Organize the implementation into modules suitable for study and extension.

## 3. WebGL Resources and Technologies

The application uses HTML5 for the canvas and interface structure, CSS3 for responsive styling, ES modules for organization, Three.js for scene construction and WebGL 2 rendering, and Vite for local development. `WebGLRenderer` is configured to request WebGL 2; unsupported environments receive an explanatory message. Node.js and npm are needed to install dependencies and run Vite. Scene geometry, creature forms and the seabed texture are generated locally at runtime. No external 3D model assets are required.

## 4. System Architecture and Modules

- `index.html` contains the opening screen, HUD, discovery toast, creature card and settings panel.
- `src/main.js` initializes rendering and camera, composes modules, handles input and raycasting, drives animation, updates interface state and handles resizing.
- `src/environment.js` creates terrain, sand texture, rock formations, coral, seaweed, bubbles, particles, sunlight rays and depth-zone appearance.
- `src/lighting.js` defines ambient, hemisphere, directional and point lights.
- `src/creatures/index.js` builds the five procedural creature types and stores their animation parts and field-guide data.
- `src/objects/treasures.js` creates the sunken vessel and treasure chest; the grotto landmark is positioned with the environment cave.
- `src/ui/style.css` provides the opening screen, responsive glass panels, controls and interface states.

## 5. Implementation Highlights

The environment combines broad-scale structure (basin pinnacles and large rocks) with smaller coral and seaweed clusters. A generated canvas texture adds sand grain variation. Fish, sharks, turtles, jellyfish and stingrays are built from scaled and transformed meshes under `THREE.Group` parents. Animation uses `THREE.Clock` elapsed time and frame delta: fish swim in looping schools with tail oscillation, sharks and turtles follow smooth paths, turtle flippers move, jellyfish pulse and ray wings undulate. Floating points and bubbles move continuously; seaweed sways. The shallow, mid and deep presets change background, fog and light intensity. Click selection uses `THREE.Raycaster`; landmarks update a three-item discovery counter and show a notification.

## 6. Graphics Functions Used

- **Projection:** `THREE.PerspectiveCamera` with aspect-ratio updates on resize.
- **Geometry and modelling:** `THREE.SphereGeometry`, `BoxGeometry`, `CylinderGeometry`, `ConeGeometry`, `TorusGeometry`, `PlaneGeometry`, `IcosahedronGeometry`, `TubeGeometry`, plus `THREE.BufferGeometry` for particle positions.
- **Transforms:** mesh/group `position.set()`, rotation properties and `scale.set()` / `scale.setScalar()`; child transforms animate fins and tails.
- **Materials and texture:** standard and physical materials with color, roughness, metalness, opacity, transmission and emissive settings; a generated `CanvasTexture` on the sand floor.
- **Lighting and atmosphere:** ambient, hemisphere, directional and point lights, plus zone-dependent fog.
- **Particles:** `THREE.Points`, `BufferGeometry` and `PointsMaterial`; bubbles reuse sphere geometry and material.
- **Interaction:** `THREE.Raycaster` and `Vector2` pointer coordinates for creature and landmark selection.
- **Animation:** `THREE.Clock`, delta-time integration, sine-based motion and `requestAnimationFrame`.

## 7. Features of the Project

- Full-screen opening experience and responsive field-exploration interface.
- Three depth zones with distinct lighting, fog and color atmosphere.
- Five selectable creature types with animated movement and descriptions.
- Orbit, zoom, keyboard movement and reset view.
- Pause/resume, particle, bubble and sunlight-ray controls.
- Three discoverable landmarks with notification and count.
- WebGL 2 support check and responsive rendering on resize.

## 8. Output Screenshots

Insert actual captures after running the completed application. Suggested captures:

1. **Opening screen:** `screenshots/opening.png`
2. **Shallow reef and creature card:** `screenshots/creature-selection.png`
3. **Mid-ocean view:** `screenshots/mid-ocean.png`
4. **Deep exploration and discovery:** `screenshots/deep-discovery.png`

_These are placeholders; add genuine application screenshots before submission._

## 9. How to Run the Project

Install Node.js 18+ and npm. From the project directory run:

```sh
npm install
npm run dev
```

Open the Vite URL shown in the terminal, typically `http://localhost:5173`. For a production build, run `npm run build`; `npm run preview` serves the build locally.

## 10. Limitations and Future Enhancements

Creature appearance is procedural and stylized, so it does not reproduce fine biological detail. The navigation is bounded but does not perform full collision detection. Discoveries are not persisted after reload, and there is no audio, multiplayer or touch-specific navigation. Future extensions could add authored PBR textures, more detailed creature rigs, sound, save data, accessibility settings, touch controls and additional exploration regions.

## 11. Conclusion and References

AquaVerse demonstrates how fundamental graphics techniques can work together in a real-time interactive scene. Geometry and hierarchical transformations form the environment and animals; lighting, materials, fog and texture mapping establish underwater depth; animation and raycasting make the scene responsive to the visitor.

**References**

- Three.js documentation, https://threejs.org/docs/
- MDN Web Docs, WebGL API, https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API
- Vite documentation, https://vite.dev/guide/

## 12. GitHub Repository

Repository URL: _Add the URL after creating and publishing the repository._
