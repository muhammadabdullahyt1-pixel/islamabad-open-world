# Islamabad Open World

A browser-based third-person 3D exploration prototype inspired by Islamabad, Pakistan.

## Run locally
This project loads Three.js from jsDelivr, so an internet connection is required.

```bash
python -m http.server 8000
```
Open `http://localhost:8000`.

## Controls

### PC
- `W`, `A`, `S`, `D` or arrow keys: move
- `Shift`: run
- `Space`: jump
- Drag the mouse over the game: rotate the camera

### Mobile
- Landscape orientation is recommended.
- Use the on-screen joystick to move.
- Drag the game view to rotate the camera.
- Tap **JUMP** and hold **RUN**.
- Tap **LANDSCAPE MODE** to request fullscreen and landscape orientation where supported.

## Included in this first prototype
- Procedural hilly terrain
- Islamabad-inspired sector road grid
- Procedural low-rise and mid-rise buildings
- Trees and park areas
- Margalla-inspired northern hills
- Rawal Lake approximation
- Simplified Faisal Mosque and Pakistan Monument landmarks
- Third-person player character and follow camera
- Keyboard and touch controls

## Map accuracy
This is an early geographic-inspired prototype based on the supplied map screenshot. It is not an exact GIS reconstruction, surveyed map, or photogrammetric copy. Later development can replace the procedural layout with properly licensed geographic/building data and more detailed 3D assets.
