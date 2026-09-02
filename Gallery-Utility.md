# Gallery utility — `make_3dm_gallery`

A reusable FreeCAD macro that batch-imports **every `.3dm` under a chosen folder**
(recursively) and builds a self-contained HTML gallery of the imported results, so you
can eyeball a whole directory of Rhino files for obvious import problems.

Macro: **`macros/make_3dm_gallery.FCMacro`** in the repo.

## Run it
1. FreeCAD → **Macro → Macros…**, add the repo's `macros/` folder if needed, select
   `make_3dm_gallery.FCMacro`, **Execute**.
2. Pick the folder of `.3dm` files when prompted.
3. It renders each file (isometric, white background) and writes
   `<folder>/import_gallery/gallery.html`, then opens it in your browser.

## What it does / notes
- Imports through this addon's **import3DM** importer, one file per fresh document.
- Hides App::Part origins/datum planes before `fitAll` so real geometry is framed.
- An import that produces an **invalid shape renders blank** — that's a real import
  problem, not a macro bug (e.g. `v4_DVDCase_Solid`, see [[Known Issues|Home]]).
- A file that **hangs** the importer (rare OCCT sew hang, e.g. `v5_ring`) will hang the
  macro; add its basename to the `SKIP` set at the top of the macro to exclude it.

The [[Import Gallery|Import-Gallery]] page was produced with this utility over the
openNURBS V1–V6 sample set.
