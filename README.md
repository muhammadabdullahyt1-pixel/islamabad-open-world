# Islamabad Open World — Upgrade 2.0

A browser-based Three.js third-person exploration prototype. Replace the old `index.html` with this version.

## Deploy
This is a static site. Upload `index.html` to the repository root and let Vercel redeploy. No build command and no Supabase project are required.

## Controls
### PC
- WASD / arrows: move or drive
- Shift: sprint on foot
- Space: jump on foot
- V: enter car
- B: enter bike
- E: exit vehicle
- Mouse drag: rotate camera

### Mobile
- Rotate to landscape for the best view.
- Left joystick: move / steer
- JUMP: jump while on foot
- RUN: sprint while on foot
- Drag the right side of the screen to look around
- Vehicle entry: use a connected keyboard or add on-screen vehicle buttons in a later pass

## Included in this update
1. Multi-octave value-noise / fBm terrain (Perlin-style procedural terrain).
2. Catmull-Rom spline roads with lane dashes.
3. Procedural car and motorcycle; vehicle steering, acceleration, wheel rotation and rider pose.
4. Smoothed movement, steering, yaw/pitch and follow camera.
5. Gaussian-splat file selection hook. A real splat scene still requires a compatible Gaussian Splat renderer and an actual licensed Islamabad `.ply`, `.splat` or `.ksplat` scan.
6. Animated shader water in a segmented river ring around the playable area.
7. Bridson-style Poisson-disc distribution for buildings and trees.
8. Animated cloud-layer shader billboards (volumetric-looking approximation, not true volumetric raymarching).
9. Procedural sky gradient, sun halo, atmospheric haze and exponential fog (atmospheric-scattering approximation).
10. Chunk-based procedural building/tree creation and visibility management around the player.

## Important realism notes
This remains a procedural, Islamabad-inspired game world, not a surveyed or photogrammetric replica. The noise function is a lightweight value-noise/fBm implementation rather than a textbook gradient Perlin implementation. The cloud and atmosphere effects are shader approximations designed for browser/mobile performance. For genuine photorealism, bring in licensed terrain/building data, PBR texture sets, a real Gaussian-splat scan, and optimized GLB vehicle/landmark assets.

## Performance
The world is generated procedurally in chunks. On low-end phones, reduce renderer pixel ratio, shadow map size, cloud count, terrain segments, and per-chunk scatter counts near the top of `index.html`.
