# GEM Grand Staircase: LiDAR reconstruction and navigation demo

This repo holds the repair, alignment, optimization, gap infill and PWA demo built from Polycam LiDAR scans of the Grand Egyptian Museum Grand Staircase. Coordinates use the frame `gem-great-hall-demo-v1` (metres, +Y up, ground floor at Y = 0).

| Folder | Contents |
|---|---|
| `Original/` | Untouched read-only copies of the source scans (primary, Erfan upper staircase, Additional1) and photos |
| `Working/` | Pipeline scripts (`Working/scripts/01…12`), alignment data, intermediate .blend files, logs |
| `Exports/` | Final deliverables: `gem_environment.glb` / `_draco.glb` / `.usdz` / `.blend`, `gem_environment_coordinates.json`, `demo/` (PWA) |
| `Documentation/` | Inspection, alignment, repair and reconstruction reports, validation, screenshots |

Start with `Documentation/reconstruction_report.md`. To run the demo, see `Exports/demo/README.md`.

## 3D files (scans, meshes, textures, .blend)

The large 3D files are not in the Git history. They are attached to the **[3D assets release](https://github.com/erfan-nada/gem-staircase-reconstruction/releases/tag/3d-assets)** as three archives:

| Archive | Contents |
|---|---|
| `gem-3d-original.zip` | Source scans and reference photos (`Original/`) |
| `gem-3d-working.zip` | Intermediate meshes, alignment data and .blend files (`Working/`) |
| `gem-3d-exports.zip` | Final .glb / .usdz / .blend exports and textures (`Exports/`) |

Unzip them into the repository root: each archive keeps its folder paths, so the files land where the scripts and reports expect them.

The repo itself still holds everything needed for the docs and the demo: report screenshots, demo icons, and the two models the demo loads (`Exports/gem_polished_draco.glb`, `Exports/gem_environment_draco.glb`).

Status: work in progress. Erfan's placement is an architecture-constrained estimate, the infill layers are estimates, and the exhibits are not yet identified.
