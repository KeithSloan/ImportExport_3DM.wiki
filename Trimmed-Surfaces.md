# Trimmed surfaces: export limitation & the separate trim importer

## Exporting trimmed surfaces from FreeCAD is lossy
rhino3dm's Python bindings expose **no API to author Brep trim topology**, so a trimmed
FreeCAD face cannot be written back as a true trimmed Rhino Brep. `export3DM` therefore
writes the underlying **untrimmed NURBS surface** *plus* its trim boundary as **separate
NURBS curves**. The surface and its edges are both preserved and the face can be
re-trimmed on the Rhino side, but the exported `.3dm` does **not** contain a trimmed Brep.
Full trimmed-Brep export awaits trim-authoring support in rhino3dm.

## Two importers, and why the trim one exists
- **import3DM** (pure Python, rhino3dm ≥ 8.32) reads Rhino trimmed Breps via the official
  trim-topology API and reconstructs them natively with FreeCAD `Part`. Since 0.5.0 the
  OCCT **`Part.Shell` sew is guarded by `ImportSewFaceLimit`** (default 8): small face
  sets are sewn normally, while larger Breps are imported as a valid compound of their
  faces — so `v4_DVDCase_Solid` and `v5_ring` no longer produce invalid solids or hang.
- **import_trim_3DM** (the "3DM trimmed" import type) reads trimmed Breps through the
  **`trim3dm` C++/OpenNURBS extension**, which is more robust on exactly those complex
  trimmed solids (it imported the entire openNURBS V1–V6 set, including DVDCase and
  v5_ring, with no failures). Use it for trimmed-surface / FreeCAD-exported files.

## Building the `trim3dm` extension
The compiled extension (`trim3dm*.so` / `.pyd`) is **not committed** — it is
platform/Python-specific, so a fresh clone must build it:

```bash
brew install cmake          # macOS; needs Xcode CLT for a C++17 compiler
PYTHON=/Applications/FreeCAD_1.1.app/Contents/Resources/bin/python \
  trim3dm/build.sh          # clones OpenNURBS + pybind11, builds, copies the .so next to README
```

Then copy the resulting `trim3dm*.so` into the installed module's `trim3dm/` folder (or
leave it in the repo's `trim3dm/`), and the "3DM trimmed" importer becomes available. If
the `.so` is missing, `import_trim_3DM` reports the extension is not built and does nothing.
