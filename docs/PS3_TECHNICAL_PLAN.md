# PS3 technical plan

## Target
- Hardware: PlayStation 3 Slim.
- Environment: PS3 GameOS homebrew, with HEN on the user's console.
- SDK direction: open-source PS3DEV toolchain and PSL1GHT.
- Graphics direction: native RSX rendering; avoid assuming desktop OpenGL, DirectX or a PC game engine is available.

PSL1GHT is an open-source SDK for PS3 GameOS homebrew. The PS3DEV project combines the toolchain, libraries and PSL1GHT environment. Official references:
- https://github.com/ps3dev/ps3dev
- https://github.com/ps3dev/PSL1GHT

## Proposed runtime layers
1. **Platform:** application entry, system callbacks, controller input, timing and shutdown.
2. **Renderer:** RSX initialization, frame buffers, camera transforms, geometry submission and materials.
3. **Game loop:** fixed or bounded simulation step, input sampling and state updates.
4. **Combat:** fighter state machines, movement, attacks, guard, hit resolution, health and rounds.
5. **Content:** stage definitions, fighter definitions, mesh data, textures, animation clips and audio.

## Camera and combat
The camera uses a Tekken-inspired side view. Fighters can move laterally across the stage and step in/out of the screen depth within bounded arena limits. The camera tracks the match while keeping both fighters readable.

## Performance rules for the first prototype
- Begin with simple placeholder meshes and low-cost materials.
- Keep the initial arena small and avoid unnecessary background geometry.
- Prefer compact textures and reuse materials.
- Keep collision and combat calculations separate from rendering.
- Measure frame time and memory before increasing visual complexity.
- Do not assume a target frame rate until the first hardware measurements are available.

## Asset handoff
### Fighter
Provide the character name, reference image(s), visual details, move/ability descriptions and any available front/side/back views. A playable fighter requires a mesh, rig, animation clips, collision shapes and gameplay tuning.

### Stage
Provide the stage name, reference image(s), environment description and desired arena boundaries. A playable stage requires geometry, materials, lighting, collision and a defined fighting area.

## Build and validation policy
GitHub Actions will be used for repeatable builds so the project owner does not need to install the PS3 toolchain locally. The toolchain setup must be verified before a workflow is treated as a real PS3 build. A successful build artifact must still be installed and tested on the physical console.
