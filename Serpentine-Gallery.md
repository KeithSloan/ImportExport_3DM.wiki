# Serpentine Gallery — checking the sample imports against Serpentine3D

Each sample Rhino `.3dm` in the openNURBS V1–V6 set is imported with
**import3DM** (the [[Import Gallery|Import-Gallery]] thumbnails) and, on the
same page, rendered independently by **Serpentine3D** so the two
interpretations of the file can be eyeballed side by side. Two different
kernels (FreeCAD/OCCT vs Serpentine3D) reading the same file should agree on
what is visible, which makes this a useful two-way check on import fidelity.

> **Updated for Serpentine3D 0.10.3.** The original run was made against
> Serpentine3D 0.9.0 and is preserved at
> [[Serpentine Gallery (0.9.0)|Serpentine-Gallery-0.9.0]]. The thumbnails
> below are from that run, pending a full 0.10.3 re-capture.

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
</tr></table>

## Fixed in Serpentine3D 0.10.x

The 0.9.0 run found two faults, both since fixed upstream — Serpentine3D
[issue #10](https://github.com/chisomobanzi/Serpentine3D/issues/10) (closed):

- **Six files hung or crashed** Serpentine's `.3dm` importer — `v4_Gear`,
  `v4_RhinoPhone`, `v4_Wheel_PG`, `v5_ring`, `v5_clip`, `v5_disk_brake`. The
  cause was extrusion faces with a seam, walked twice so the boundary never
  closed; the importer now uses the trim loops the file already carries
  (0.10.2). **All six import on 0.10.3** — verified individually.
- **"Needs a fresh start"** — a Rhino point object had no importer branch, so a
  hidden point left a shapeless object that then poisoned every later read of
  the scene. Fixed in 0.10.3.

## Layer / object visibility

Serpentine3D 0.9.0 **ignored** Rhino layer visibility — every layer arrived
visible — so the 0.9.0 captures hid the Rhino-invisible layers via the layers
RPC after import.

**0.10.3 honours visibility**: files with hidden Rhino objects (for example
`v4_Wheel_PG`'s inner parts) import as hidden, matching the file's saved view,
so that post-import layer-hiding workaround is no longer needed.

## What the cross-check has caught

Running both importers against the same files has surfaced faults on **each**
side — which is the point of the gallery:

- **Serpentine3D** — the six hanging files and the scene-poisoning point, all
  fixed in 0.10.x (above).
- **import3DM** — hidden-layer construction surfaces no longer leak into
  imports; open-profile extrusions import as surfaces; and **annular (pipe)
  extrusions now import hollow instead of filled** — an outer-plus-inner-circle
  extrusion was being solidified into a plain cylinder (spotted on
  `v5_extrusions`, since fixed).

## The interactive gallery

The complete comparison — **138 rows**, one per sample — is generated into the
repository at
[`serpentine_gallery/index.html`](https://github.com/KeithSloan/ImportExport_3DM/tree/Main/serpentine_gallery)
(open the downloaded `index.html` in a browser; the two image folders sit next
to it). The 0.9.0 run captured **132 of 138** — the six above showed a "not
captured" cell. Regenerated against **0.10.3**, all 138 capture.
