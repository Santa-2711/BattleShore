# BATTLESHORE
### FIGHT BEYOND THE SHORE

BATTLESHORE is an original 3D one-versus-one fighting game project targeting **PlayStation 3 (PS3 Slim with HEN)**.

## Creative direction
- **Visual style:** stylized 3D, with readable silhouettes and detailed game-ready materials.
- **Camera:** Tekken-inspired side perspective, with depth movement inside the arena.
- **Initial roster:** two playable fighters.
- **Modes planned:** local versus CPU and two-player local versus.
- **World:** coastal beaches, seaside cities and urban arenas. Final stages and fighters will be based on references supplied by the project owner.

## Technical direction
The target is native PS3 homebrew, not a PC game port. The initial technology investigation is based on the open-source **PSL1GHT / PS3DEV** toolchain and direct RSX rendering. The project will favor compact assets, controlled polygon counts, small texture sets and predictable memory use.

## Development milestones
1. **Foundation:** repository layout, PS3 SDK/toolchain and repeatable GitHub Actions build.
2. **Boot prototype:** native PS3 application that starts, displays a test screen and exits cleanly.
3. **Arena prototype:** camera, floor, lighting/material test and stage boundaries.
4. **Fighting prototype:** two placeholder fighters, movement, attacks, blocking, hit detection, health and round timer.
5. **Modes:** CPU opponent, local two-player controls and character selection.
6. **Content:** replace placeholders with the supplied fighters, abilities and stages.
7. **PS3 validation:** test on PS3 Slim with HEN, optimize and package as an installable PKG.

## Important scope notes
- A reference image is not automatically a playable 3D character. Each fighter needs a 3D model, rig, animations, materials, collision shapes and gameplay data.
- A stage needs 3D geometry, materials, lighting, collision and arena boundaries.
- The first prototype will use simple placeholder geometry. Art and animation quality will increase in controlled steps.
- A successful CI build is not the same as a confirmed console test. A PKG will only be called PS3-tested after it has actually been installed and launched on hardware.

## Current status
**Milestone 0 — project setup.** The repository is ready for the technical foundation. No playable build exists yet.

See [the roadmap](docs/ROADMAP.md) and [PS3 technical plan](docs/PS3_TECHNICAL_PLAN.md).
