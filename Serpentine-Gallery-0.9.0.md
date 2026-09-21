# Serpentine Gallery (0.9.0 — archived)

> **Archived run against Serpentine3D 0.9.0.** The current page, updated for
> 0.10.3, is at [[Serpentine Gallery|Serpentine-Gallery]]. The six "failed
> Serpentine imports" listed at the bottom were fixed in Serpentine3D
> 0.10.2 / 0.10.3 and now import — see the current page for details.

Each sample Rhino `.3dm` in the openNURBS V1–V6 set is imported with
**import3DM** (the [[Import Gallery|Import-Gallery]] thumbnails) and, on the
same page, rendered independently by **Serpentine3D 0.9.0** so the two
interpretations of the file can be eyeballed side by side. This is a useful
second opinion when reviewing import fidelity: two different kernels
(FreeCAD/OCCT vs Serpentine3D) reading the same file should agree on what is
visible.

The complete interactive comparison — **138 rows**, one per sample — lives in
the repository at
[`serpentine_gallery/index.html`](https://github.com/KeithSloan/ImportExport_3DM/tree/Main/serpentine_gallery)
(open the downloaded `index.html` in a browser; the two image folders sit next
to it). **132 of 138** files were captured on the Serpentine side; the
remaining six are listed under [Failed Serpentine imports](#failed-serpentine-imports)
below and show a "not captured" cell.

A few representative rows:

<table><tr>
<td align="center"><img src="images/v1_Camera.png" width="220"><br><sub>import3DM — v1_Camera</sub></td>
<td align="center"><img src="images/Serpentine-v1_Camera.png" width="220"><br><sub>Serpentine3D — v1_Camera</sub></td>
<td align="center"><img src="images/v1_HumanHead1.png" width="220"><br><sub>import3DM — v1_HumanHead1</sub></td>
<td align="center"><img src="images/Serpentine-v1_HumanHead1.png" width="220"><br><sub>Serpentine3D — v1_HumanHead1</sub></td>
</tr><tr>
<td align="center"><img src="images/v1_Soccer.png" width="220"><br><sub>import3DM — v1_Soccer</sub></td>
<td align="center"><img src="images/Serpentine-v1_Soccer.png" width="220"><br><sub>Serpentine3D — v1_Soccer</sub></td>
<td align="center"><img src="images/v4_TreeFrog.png" width="220"><br><sub>import3DM — v4_TreeFrog</sub></td>
<td align="center"><img src="images/Serpentine-v4_TreeFrog.png" width="220"><br><sub>Serpentine3D — v4_TreeFrog</sub></td>
</tr><tr>
<td align="center"><img src="images/v5_extrusions.png" width="220"><br><sub>import3DM — v5_extrusions</sub></td>
<td align="center"><img src="images/Serpentine-v5_extrusions.png" width="220"><br><sub>Serpentine3D — v5_extrusions</sub></td>
<td align="center"><img src="images/v1_Flow2.png" width="220"><br><sub>import3DM — v1_Flow2</sub></td>
<td align="center"><img src="images/Serpentine-v1_Flow2.png" width="220"><br><sub>Serpentine3D — v1_Flow2</sub></td>
</tr></table>

## Checking with Serpentine — side-by-side

For a fair comparison the two sides are made to show the **same "saved view"**:

- **FreeCAD / import3DM** honours Rhino layer visibility
  (`ImportRespectLayerVisibility`): objects on invisible layers are hidden, so
  a file that keeps its construction history hidden (the Camera build, the
  HumanHead eye tutorials, the Soccer wireframe) imports as the finished
  model only.
- **Serpentine3D 0.9.0's `.3dm` importer ignores layer visibility** — every
  layer arrives visible — so its captures hide the Rhino-invisible layers via
  the layers RPC after import. Its viewport is captured isometric, shaded,
  zoom-to-fit on a **white background** for a clear comparison against the
  white FreeCAD thumbnails.

What the comparison has caught so far (fixed in import3DM):

- Hidden-layer construction surfaces no longer leak into FreeCAD imports
  (Camera's spiky/untrimmed-looking intermediate surfaces, etc.).
- Open-profile Rhino extrusions (uncapped swept surfaces, `v5_extrusions`)
  now import as surfaces instead of being silently dropped.
- The [[Import Gallery|Import-Gallery]] documents the rest.

## Failed Serpentine imports

The following files crash or hang Serpentine3D 0.9.0's own `.3dm` importer, so
there is no right-hand image for them in the gallery:

| File | Behaviour in Serpentine3D 0.9.0 |
|---|---|
| `v4_Gear.3dm` | crashes / hangs the import |
| `v4_RhinoPhone.3dm` | hangs / crashes the import |
| `v4_Wheel_PG.3dm` | import never returns (timeout) |
| `v5_ring.3dm` | import never returns (timeout) |
| `v5_clip.3dm` | import hangs past a long timeout in a fresh instance (captured by an earlier run) |
| `v5_disk_brake.3dm` | import hangs past a long timeout in a fresh instance (captured by an earlier run) |

These are limitations of the Serpentine3D importer under test, not of the
`.3dm` files — import3DM imports all six. All of them were reported upstream
in the Serpentine3D batch-import issue draft kept in the repository at
`tools/serp_gallery/SERPENTINE3D_ISSUE_DRAFT.md` (session-state pollution over
long import sessions, files that hang even in a fresh instance, and the
ignored Rhino layer visibility).
