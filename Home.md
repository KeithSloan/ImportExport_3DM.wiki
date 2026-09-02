# ImportExport 3DM — Wiki

FreeCAD import/export for Rhino `.3dm` files, geometry preserved as true NURBS.

## Pages
- **[[Import Gallery|Import-Gallery]]** — rendered imports of the openNURBS V1–V6 sample set, for eyeballing import quality.
- **[[Gallery Utility|Gallery-Utility]]** — the `make_3dm_gallery` macro that builds a gallery for any folder of `.3dm` files.
- **[[Trimmed Surfaces|Trimmed-Surfaces]]** — FreeCAD's lossy trimmed-surface export, and the separate `import_trim_3DM` / `trim3dm` importer.

## Import types (File → Open / Import dropdown; first is the default)
1. **3DM** *(default)* — pure-Python `import3DM`. Native Rhino files: curves, NurbsSurfaces, trimmed Breps (official rhino3dm path). **SubD objects import as their smooth subdivided limit *surface* (mesh)** — complete and faithful — and the Rhino control-net meshes in the file are auto-hidden.
2. **3DM Trimmed via trim3dm** — `import_trim_3DM`, backed by the `trim3dm` C++/OpenNURBS extension. Robust on complex trimmed solids and FreeCAD-exported trimmed files (see [[Trimmed Surfaces|Trimmed-Surfaces]]). The `.so` is not committed — build per platform.

> **Experimental (not a menu option):** an exact **SubD-as-NURBS** reconstruction
> (`importSubD.makeSubD`) emits exact bicubic B-spline limit patches for the regular
> quad regions plus a control-net cage. It is geometrically exact where it exists but
> **incomplete at extraordinary vertices** (holes → blocky tessellation), so it is
> retained in the repo but **not registered** as an import type. Completing it (Stam
> evaluation → watertight NURBS → CAM-ready) is future work.

## Known import issues
- `v4_DVDCase_Solid` — reconstructs 542 faces but sews into an invalid solid (blank render).
- `v5_ring` — import3DM hangs in `Part.Shell` (OCCT sewing). Both share a fragile native-sew root cause; the trim importer handles both.
