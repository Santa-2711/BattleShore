# BATTLESHORE development roadmap

## Milestone 0 — project setup
- [x] Create public GitHub repository.
- [x] Confirm visual direction: stylized 3D.
- [x] Confirm Tekken-inspired side-perspective camera.
- [x] Set initial roster target to two fighters.
- [ ] Establish reproducible PS3 toolchain in GitHub Actions.

## Milestone 1 — native boot test
- [ ] Compile a minimal PSL1GHT application.
- [ ] Produce a PS3 executable and, once packaging is configured, a PKG.
- [ ] Confirm the application starts and exits correctly on PS3 Slim with HEN.

## Milestone 2 — 3D arena prototype
- [ ] Initialize RSX graphics and frame presentation.
- [ ] Draw a test floor and simple arena geometry.
- [ ] Add a side-perspective camera with controlled depth movement.
- [ ] Establish frame timing and a stable update loop.

## Milestone 3 — fighting prototype
- [ ] Add two placeholder fighters.
- [ ] Implement idle, walk, step, attack, hit and guard states.
- [ ] Implement movement boundaries, hitboxes and hurtboxes.
- [ ] Add health bars, round timer and round reset.

## Milestone 4 — game modes
- [ ] Add basic CPU opponent behavior.
- [ ] Add two-player local input.
- [ ] Add character selection and match flow.

## Milestone 5 — supplied content
- [ ] Import and optimize the first two fighter models.
- [ ] Add fighter rigs, animations, materials and ability data.
- [ ] Import the first user-supplied arena.
- [ ] Add stage collision, boundaries, lighting and ambient details.

## Milestone 6 — console optimization
- [ ] Profile CPU, RSX and memory use.
- [ ] Reduce geometry, texture sizes and draw calls where necessary.
- [ ] Test on actual PS3 hardware.
- [ ] Produce a versioned PKG only after a successful build and install test.

## Definition of done
A milestone is complete only when its output has been built and its stated checks have passed. CI success alone does not prove the game runs on a physical PS3.
