# Trimmed surfaces: export limitation & the separate trim importer

## Exporting trimmed surfaces from FreeCAD is lossy
rhino3dm's Python bindings expose **no API to author Brep trim topology**, so a trimmed
FreeCAD face cannot be written back as a true trimmed Rhino Brep. `export3DM` therefore
writes the underlying **untrimmed NURBS surface** *plus* its trim boundary as **separate
NURBS curves**. The surface and its edges are both preserved and the face can be
re-trimmed on the Rhino side, but the exported `.3dm` does **not** contain a trimmed Brep.
Full trimmed-Brep export awaits trim-authoring support in rhino3dm.

## One importer with optional enhanced trim support
- **import3DM** (pure Python, rhino3dm ≥ 8.32) is the single import type. It reads
  Rhino trimmed Breps via the official trim-topology API and reconstructs them natively
  with FreeCAD `Part`; the OCCT **`Part.Shell` sew is guarded by `ImportSewFaceLimit`**
  (default 8), so `v4_DVDCase_Solid` / `v5_ring` cannot produce invalid solids or hang.
- **trim3dm** (the `trim3dm` C++/OpenNURBS extension) is used **automatically** by
  import3DM for Brep-only files that contain trimmed Breps whenever a build is present.
  It reads the real 2D trim data, so complex solids (the whole openNURBS V1–V6 set —
  TreeFrog, DVDCase, v5_ring, …) import completely with no lost faces. Mixed files
  (curves/meshes/points next to Breps) stay on the native path. Without a build the
  native reconstruction is used and startup reports
  `import 3DM - Trimmed Edges NOT SUPPORTED - Please build Trim3D`.

## Building the `trim3dm` extension
The compiled extension (`trim3dm*.so` / `.pyd`) is **not committed** — it is
platform/Python-specific, so a fresh clone must build it:

```bash
brew install cmake          # macOS; needs Xcode CLT for a C++17 compiler
PYTHON=/Applications/FreeCAD_1.1.app/Contents/Resources/bin/python \
  trim3dm/build.sh          # clones OpenNURBS + pybind11, builds, copies the .so next to README
```

Then copy the resulting `trim3dm*.so` into the installed module's `trim3dm/` folder (or
leave it in the repo's `trim3dm/`) and restart FreeCAD — startup will report
`Trimmed Edges SUPPORTED`, and Brep-only trimmed files are imported with the enhanced
reader automatically. If the `.so` is missing, startup prints
`import 3DM - Trimmed Edges NOT SUPPORTED - Please build Trim3D` and imports use the
native reconstruction.
