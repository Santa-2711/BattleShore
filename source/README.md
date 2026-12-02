# Source code

The native PS3 application will be organized into small modules as the prototype grows.

Planned modules:
- `platform/` — PS3 startup, callbacks, input and timing.
- `render/` — RSX setup, camera, meshes and materials.
- `game/` — match flow, fighter states and arena rules.
- `combat/` — attacks, hit detection, guard and health.
- `ui/` — title screen, HUD and character selection.

The first source milestone is a minimal PSL1GHT boot test. Gameplay and 3D rendering will be added only after the build environment is verified.
