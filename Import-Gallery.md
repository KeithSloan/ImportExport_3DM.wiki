# Import Gallery — openNURBS V1–V6 samples

Each thumbnail is the result of importing the corresponding Rhino `.3dm` sample via **import3DM** (FreeCAD 1.1, rhino3dm 8.32). Rendered isometric, white background. Use this to eyeball for obvious import problems.

> Rendered with **import3DM 0.5.0** (2026-09-08). Each sample has also been
> checked side-by-side against Serpentine3D on the [[Serpentine Gallery|Serpentine-Gallery]] page. The problems documented on the
> earlier version of this page are fixed: point/point-cloud files render as
> visible points ([#4](https://github.com/KeithSloan/ImportExport_3DM/issues/4));
> objects on invisible Rhino layers are hidden, removing the Camera spiky panels,
> the Soccer stray wireframe and other construction clutter
> ([#7](https://github.com/KeithSloan/ImportExport_3DM/issues/7),
> [#9](https://github.com/KeithSloan/ImportExport_3DM/issues/9)); broken faces no
> longer import ([#8](https://github.com/KeithSloan/ImportExport_3DM/issues/8));
> and multi-face Breps are sewn under a guarded `ImportSewFaceLimit`, so `v5_ring`
> and `v4_DVDCase_Solid` import without hanging / invalid solids
> ([#10](https://github.com/KeithSloan/ImportExport_3DM/issues/10)). Files that
> legitimately contain no geometry — `my_spot_light` / `my_viewports`
> (lights & named views only) and the empty V6 `my_surfaces` — still render
> Light objects themselves are skipped ([#5](https://github.com/KeithSloan/ImportExport_3DM/issues/5)) — the
> spot-light samples' 20×20 target surface does import. Files whose only content
> is non-geometric (named-view/light-only files, and the header-only V6
> `my_surfaces`, [#6](https://github.com/KeithSloan/ImportExport_3DM/issues/6))
> display a "No geometry to import" thumbnail. Open-profile Rhino extrusions
> (uncapped swept surfaces in `v5_extrusions`) now import as surfaces rather
> than being dropped. See the [[Home]] page.

## V1

<table><tr>
<td align="center"><img src="images/v1_Camera.png" width="220"><br><sub>v1_Camera</sub></td>
<td align="center"><img src="images/v1_DeformCubes.png" width="220"><br><sub>v1_DeformCubes</sub></td>
<td align="center"><img src="images/v1_DeformSpheres.png" width="220"><br><sub>v1_DeformSpheres</sub></td>
<td align="center"><img src="images/v1_Flow1.png" width="220"><br><sub>v1_Flow1</sub></td>
</tr><tr>
<td align="center"><img src="images/v1_Flow2.png" width="220"><br><sub>v1_Flow2</sub></td>
<td align="center"><img src="images/v1_Flow3.png" width="220"><br><sub>v1_Flow3</sub></td>
<td align="center"><img src="images/v1_HumanHead1.png" width="220"><br><sub>v1_HumanHead1</sub></td>
<td align="center"><img src="images/v1_HumanHead2.png" width="220"><br><sub>v1_HumanHead2</sub></td>
</tr><tr>
<td align="center"><img src="images/v1_Hypercycloid.png" width="220"><br><sub>v1_Hypercycloid</sub></td>
<td align="center"><img src="images/v1_Lightbulb.png" width="220"><br><sub>v1_Lightbulb</sub></td>
<td align="center"><img src="images/v1_MatchSrf.png" width="220"><br><sub>v1_MatchSrf</sub></td>
<td align="center"><img src="images/v1_Patch.png" width="220"><br><sub>v1_Patch</sub></td>
</tr><tr>
<td align="center"><img src="images/v1_RhinoLogo.png" width="220"><br><sub>v1_RhinoLogo</sub></td>
<td align="center"><img src="images/v1_SketchOnMesh.png" width="220"><br><sub>v1_SketchOnMesh</sub></td>
<td align="center"><img src="images/v1_Smooth.png" width="220"><br><sub>v1_Smooth</sub></td>
<td align="center"><img src="images/v1_Soccer.png" width="220"><br><sub>v1_Soccer</sub></td>
</tr><tr>
<td align="center"><img src="images/v1_Speeder.png" width="220"><br><sub>v1_Speeder</sub></td>
<td align="center"><img src="images/v1_SphericalSpiral.png" width="220"><br><sub>v1_SphericalSpiral</sub></td>
<td align="center"><img src="images/v1_Stearman.png" width="220"><br><sub>v1_Stearman</sub></td>
<td align="center"><img src="images/v1_T-Joint1.png" width="220"><br><sub>v1_T-Joint1</sub></td>
</tr><tr>
<td align="center"><img src="images/v1_T-Joint2.png" width="220"><br><sub>v1_T-Joint2</sub></td>
<td align="center"><img src="images/v1_Terrain.png" width="220"><br><sub>v1_Terrain</sub></td>
<td align="center"><img src="images/v1_UntrimmedSurfaces.png" width="220"><br><sub>v1_UntrimmedSurfaces</sub></td>
<td align="center"><img src="images/v1_five_solids.png" width="220"><br><sub>v1_five_solids</sub></td>
</tr><tr>
<td align="center"><img src="images/v1_three_curves.png" width="220"><br><sub>v1_three_curves</sub></td>
<td align="center"><img src="images/v1_three_points.png" width="220"><br><sub>v1_three_points</sub></td>
</tr></table>

## V2

<table><tr>
<td align="center"><img src="images/v2_23_points.png" width="220"><br><sub>v2_23_points</sub></td>
<td align="center"><img src="images/v2_5_curves.png" width="220"><br><sub>v2_5_curves</sub></td>
<td align="center"><img src="images/v2_Camera.png" width="220"><br><sub>v2_Camera</sub></td>
<td align="center"><img src="images/v2_DeformCubes.png" width="220"><br><sub>v2_DeformCubes</sub></td>
</tr><tr>
<td align="center"><img src="images/v2_DeformSpheres.png" width="220"><br><sub>v2_DeformSpheres</sub></td>
<td align="center"><img src="images/v2_Flow1.png" width="220"><br><sub>v2_Flow1</sub></td>
<td align="center"><img src="images/v2_Flow2.png" width="220"><br><sub>v2_Flow2</sub></td>
<td align="center"><img src="images/v2_Flow3.png" width="220"><br><sub>v2_Flow3</sub></td>
</tr><tr>
<td align="center"><img src="images/v2_HumanHead1.png" width="220"><br><sub>v2_HumanHead1</sub></td>
<td align="center"><img src="images/v2_HumanHead2.png" width="220"><br><sub>v2_HumanHead2</sub></td>
<td align="center"><img src="images/v2_Hypercycloid.png" width="220"><br><sub>v2_Hypercycloid</sub></td>
<td align="center"><img src="images/v2_Lightbulb.png" width="220"><br><sub>v2_Lightbulb</sub></td>
</tr><tr>
<td align="center"><img src="images/v2_MatchSrf.png" width="220"><br><sub>v2_MatchSrf</sub></td>
<td align="center"><img src="images/v2_Patch.png" width="220"><br><sub>v2_Patch</sub></td>
<td align="center"><img src="images/v2_RhinoLogo.png" width="220"><br><sub>v2_RhinoLogo</sub></td>
<td align="center"><img src="images/v2_SketchOnMesh.png" width="220"><br><sub>v2_SketchOnMesh</sub></td>
</tr><tr>
<td align="center"><img src="images/v2_Smooth.png" width="220"><br><sub>v2_Smooth</sub></td>
<td align="center"><img src="images/v2_Soccer.png" width="220"><br><sub>v2_Soccer</sub></td>
<td align="center"><img src="images/v2_Speeder.png" width="220"><br><sub>v2_Speeder</sub></td>
<td align="center"><img src="images/v2_SphericalSpiral.png" width="220"><br><sub>v2_SphericalSpiral</sub></td>
</tr><tr>
<td align="center"><img src="images/v2_Stearman.png" width="220"><br><sub>v2_Stearman</sub></td>
<td align="center"><img src="images/v2_T-Joint1.png" width="220"><br><sub>v2_T-Joint1</sub></td>
<td align="center"><img src="images/v2_T-Joint2.png" width="220"><br><sub>v2_T-Joint2</sub></td>
<td align="center"><img src="images/v2_Terrain.png" width="220"><br><sub>v2_Terrain</sub></td>
</tr><tr>
<td align="center"><img src="images/v2_UntrimmedSurfaces.png" width="220"><br><sub>v2_UntrimmedSurfaces</sub></td>
<td align="center"><img src="images/v2_my_brep.png" width="220"><br><sub>v2_my_brep</sub></td>
<td align="center"><img src="images/v2_my_curves.png" width="220"><br><sub>v2_my_curves</sub></td>
<td align="center"><img src="images/v2_my_mesh.png" width="220"><br><sub>v2_my_mesh</sub></td>
</tr><tr>
<td align="center"><img src="images/v2_my_mesh_with_material.png" width="220"><br><sub>v2_my_mesh_with_material</sub></td>
<td align="center"><img src="images/v2_my_spot_light.png" width="220"><br><sub>v2_my_spot_light</sub></td>
<td align="center"><img src="images/v2_my_surfaces.png" width="220"><br><sub>v2_my_surfaces</sub></td>
<td align="center"><img src="images/v2_my_trimmed_surface.png" width="220"><br><sub>v2_my_trimmed_surface</sub></td>
</tr><tr>
<td align="center"><img src="images/v2_my_viewports.png" width="220"><br><sub>v2_my_viewports</sub></td>
<td align="center"><img src="images/v2_point_with_user_Data.png" width="220"><br><sub>v2_point_with_user_Data</sub></td>
</tr></table>

## V3

<table><tr>
<td align="center"><img src="images/v3_Camera.png" width="220"><br><sub>v3_Camera</sub></td>
<td align="center"><img src="images/v3_DeformCubes.png" width="220"><br><sub>v3_DeformCubes</sub></td>
<td align="center"><img src="images/v3_DeformSpheres.png" width="220"><br><sub>v3_DeformSpheres</sub></td>
<td align="center"><img src="images/v3_Flow1.png" width="220"><br><sub>v3_Flow1</sub></td>
</tr><tr>
<td align="center"><img src="images/v3_Flow2.png" width="220"><br><sub>v3_Flow2</sub></td>
<td align="center"><img src="images/v3_Flow3.png" width="220"><br><sub>v3_Flow3</sub></td>
<td align="center"><img src="images/v3_HumanHead1.png" width="220"><br><sub>v3_HumanHead1</sub></td>
<td align="center"><img src="images/v3_HumanHead2.png" width="220"><br><sub>v3_HumanHead2</sub></td>
</tr><tr>
<td align="center"><img src="images/v3_Hypercycloid.png" width="220"><br><sub>v3_Hypercycloid</sub></td>
<td align="center"><img src="images/v3_Lightbulb.png" width="220"><br><sub>v3_Lightbulb</sub></td>
<td align="center"><img src="images/v3_MatchSrf.png" width="220"><br><sub>v3_MatchSrf</sub></td>
<td align="center"><img src="images/v3_Patch.png" width="220"><br><sub>v3_Patch</sub></td>
</tr><tr>
<td align="center"><img src="images/v3_RhinoLogo.png" width="220"><br><sub>v3_RhinoLogo</sub></td>
<td align="center"><img src="images/v3_SketchOnMesh.png" width="220"><br><sub>v3_SketchOnMesh</sub></td>
<td align="center"><img src="images/v3_Smooth.png" width="220"><br><sub>v3_Smooth</sub></td>
<td align="center"><img src="images/v3_Soccer.png" width="220"><br><sub>v3_Soccer</sub></td>
</tr><tr>
<td align="center"><img src="images/v3_Speeder.png" width="220"><br><sub>v3_Speeder</sub></td>
<td align="center"><img src="images/v3_SphericalSpiral.png" width="220"><br><sub>v3_SphericalSpiral</sub></td>
<td align="center"><img src="images/v3_Stearman.png" width="220"><br><sub>v3_Stearman</sub></td>
<td align="center"><img src="images/v3_T-Joint1.png" width="220"><br><sub>v3_T-Joint1</sub></td>
</tr><tr>
<td align="center"><img src="images/v3_T-Joint2.png" width="220"><br><sub>v3_T-Joint2</sub></td>
<td align="center"><img src="images/v3_Terrain.png" width="220"><br><sub>v3_Terrain</sub></td>
<td align="center"><img src="images/v3_UntrimmedSurfaces.png" width="220"><br><sub>v3_UntrimmedSurfaces</sub></td>
<td align="center"><img src="images/v3_my_brep.png" width="220"><br><sub>v3_my_brep</sub></td>
</tr><tr>
<td align="center"><img src="images/v3_my_curves.png" width="220"><br><sub>v3_my_curves</sub></td>
<td align="center"><img src="images/v3_my_mesh.png" width="220"><br><sub>v3_my_mesh</sub></td>
<td align="center"><img src="images/v3_my_mesh_with_material.png" width="220"><br><sub>v3_my_mesh_with_material</sub></td>
<td align="center"><img src="images/v3_my_points.png" width="220"><br><sub>v3_my_points</sub></td>
</tr><tr>
<td align="center"><img src="images/v3_my_spot_light.png" width="220"><br><sub>v3_my_spot_light</sub></td>
<td align="center"><img src="images/v3_my_surfaces.png" width="220"><br><sub>v3_my_surfaces</sub></td>
<td align="center"><img src="images/v3_my_trimmed_surface.png" width="220"><br><sub>v3_my_trimmed_surface</sub></td>
<td align="center"><img src="images/v3_my_viewports.png" width="220"><br><sub>v3_my_viewports</sub></td>
</tr><tr>
<td align="center"><img src="images/v3_point_with_user_Data.png" width="220"><br><sub>v3_point_with_user_Data</sub></td>
</tr></table>

## V4

<table><tr>
<td align="center"><img src="images/v4_DVDCase_Solid.png" width="220"><br><sub>v4_DVDCase_Solid</sub></td>
<td align="center"><img src="images/v4_DinerMug.png" width="220"><br><sub>v4_DinerMug</sub></td>
<td align="center"><img src="images/v4_Fluted_Cup.png" width="220"><br><sub>v4_Fluted_Cup</sub></td>
<td align="center"><img src="images/v4_Gear.png" width="220"><br><sub>v4_Gear</sub></td>
</tr><tr>
<td align="center"><img src="images/v4_MechPartA.png" width="220"><br><sub>v4_MechPartA</sub></td>
<td align="center"><img src="images/v4_MechPartB.png" width="220"><br><sub>v4_MechPartB</sub></td>
<td align="center"><img src="images/v4_PerfumeBottle_Solid.png" width="220"><br><sub>v4_PerfumeBottle_Solid</sub></td>
<td align="center"><img src="images/v4_Prarie_settle.png" width="220"><br><sub>v4_Prarie_settle</sub></td>
</tr><tr>
<td align="center"><img src="images/v4_RhinoPhone.png" width="220"><br><sub>v4_RhinoPhone</sub></td>
<td align="center"><img src="images/v4_SaltAndPepper.png" width="220"><br><sub>v4_SaltAndPepper</sub></td>
<td align="center"><img src="images/v4_SolidHandle.png" width="220"><br><sub>v4_SolidHandle</sub></td>
<td align="center"><img src="images/v4_TreeFrog.png" width="220"><br><sub>v4_TreeFrog</sub></td>
</tr><tr>
<td align="center"><img src="images/v4_Wheel_PG.png" width="220"><br><sub>v4_Wheel_PG</sub></td>
<td align="center"><img src="images/v4_WishBone.png" width="220"><br><sub>v4_WishBone</sub></td>
<td align="center"><img src="images/v4_example_file.png" width="220"><br><sub>v4_example_file</sub></td>
</tr></table>

## V5

<table><tr>
<td align="center"><img src="images/v5_clip.png" width="220"><br><sub>v5_clip</sub></td>
<td align="center"><img src="images/v5_disk_brake.png" width="220"><br><sub>v5_disk_brake</sub></td>
<td align="center"><img src="images/v5_dril.png" width="220"><br><sub>v5_dril</sub></td>
<td align="center"><img src="images/v5_example_file.png" width="220"><br><sub>v5_example_file</sub></td>
</tr><tr>
<td align="center"><img src="images/v5_extrusions.png" width="220"><br><sub>v5_extrusions</sub></td>
<td align="center"><img src="images/v5_my_brep.png" width="220"><br><sub>v5_my_brep</sub></td>
<td align="center"><img src="images/v5_my_curves.png" width="220"><br><sub>v5_my_curves</sub></td>
<td align="center"><img src="images/v5_my_mesh.png" width="220"><br><sub>v5_my_mesh</sub></td>
</tr><tr>
<td align="center"><img src="images/v5_my_mesh_with_material.png" width="220"><br><sub>v5_my_mesh_with_material</sub></td>
<td align="center"><img src="images/v5_my_point_with_user_data.png" width="220"><br><sub>v5_my_point_with_user_data</sub></td>
<td align="center"><img src="images/v5_my_points.png" width="220"><br><sub>v5_my_points</sub></td>
<td align="center"><img src="images/v5_my_spot_light.png" width="220"><br><sub>v5_my_spot_light</sub></td>
</tr><tr>
<td align="center"><img src="images/v5_my_surfaces.png" width="220"><br><sub>v5_my_surfaces</sub></td>
<td align="center"><img src="images/v5_my_trimmed_surface.png" width="220"><br><sub>v5_my_trimmed_surface</sub></td>
<td align="center"><img src="images/v5_my_viewports.png" width="220"><br><sub>v5_my_viewports</sub></td>
<td align="center"><img src="images/v5_rhino_logo.png" width="220"><br><sub>v5_rhino_logo</sub></td>
</tr><tr>
<td align="center"><img src="images/v5_teacup.png" width="220"><br><sub>v5_teacup</sub></td>
<td align="center"><img src="images/v5_teapot.png" width="220"><br><sub>v5_teapot</sub></td>
<td align="center"><img src="images/v5_ring.png" width="220"><br><sub>v5_ring</sub></td>
</tr></table>

## V6

<table><tr>
<td align="center"><img src="images/V6_annotation.png" width="220"><br><sub>V6_annotation</sub></td>
<td align="center"><img src="images/my_curves.png" width="220"><br><sub>my_curves</sub></td>
<td align="center"><img src="images/my_mesh.png" width="220"><br><sub>my_mesh</sub></td>
<td align="center"><img src="images/my_mesh_with_material.png" width="220"><br><sub>my_mesh_with_material</sub></td>
</tr><tr>
<td align="center"><img src="images/my_points.png" width="220"><br><sub>my_points</sub></td>
<td align="center"><img src="images/my_spot_light.png" width="220"><br><sub>my_spot_light</sub></td>
<td align="center"><img src="images/my_surfaces.png" width="220"><br><sub>my_surfaces</sub></td>
<td align="center"><img src="images/my_trimmed_surface.png" width="220"><br><sub>my_trimmed_surface</sub></td>
</tr><tr>
<td align="center"><img src="images/my_viewports.png" width="220"><br><sub>my_viewports</sub></td>
<td align="center"><img src="images/v6_rhino_logo.png" width="220"><br><sub>v6_rhino_logo</sub></td>
<td align="center"><img src="images/v6_rhino_subd_logo.png" width="220"><br><sub>v6_rhino_subd_logo</sub></td>
</tr></table>
