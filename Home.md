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

## Import quality

The gallery below reflects **import3DM 0.5.0** (2026-09-08), which resolves the
previously tracked issues [#4](https://github.com/KeithSloan/ImportExport_3DM/issues/4)
… [#10](https://github.com/KeithSloan/ImportExport_3DM/issues/10):

- **#4 Points** — Rhino `Point` / `PointCloud` import as visible `Points::Feature`s.
- **#5 Lights & named views** — light objects are skipped with an informative Report View message; the spot-light samples' 20×20 target surface imports normally.
- **#6 Empty files** — `V6/my_surfaces` contains no geometry (header-only file); the gallery shows a "No geometry to import" thumbnail and the Report View explains.
- **#7 Trim edges** — invalid faces are dropped and untrimmed-fallback faces larger than ~3× their trim wire are rejected; layer-hidden construction objects no longer render.
- **#8 Wireframe** — Speeder LHS / SphericalSpiral stripes are genuine Rhino curves and surfaces, imported faithfully.
- **#9 Soccer stray box** — objects on invisible Rhino layers are hidden (`ImportRespectLayerVisibility`).
- **#10 Sew hang** — OCCT `Part.Shell` sewing is capped by `ImportSewFaceLimit` (default 8); larger Breps import as a valid compound, so `v5_ring` / `v4_DVDCase_Solid` no longer hang or go invalid.

Thumbnails that read "No geometry to import" are files whose only content is
non-geometric (lights/views) or empty — the Report View explains each.

The **3DM Trimmed via trim3dm** importer remains the more robust path for true
trimmed solids — see [[Trimmed Surfaces|Trimmed-Surfaces]].
