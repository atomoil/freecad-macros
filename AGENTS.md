# AGENTS.md

Notes for working on this repo: FreeCAD macros for making clay stencils, cutters and pushers.

## Layout

- `hole-cutter/` holds the FreeCAD macros (`*.FCMacro`) and the shared helpers in `lib.py`.
- `Leaf.FCMacro` is the reference pattern for cutter/pusher/holder layering.
- `Art Deco Fan Stencil.FCMacro` is the main, most recently changed macro.
- `.idea/` and `.DS_Store` are local IDE/OS files. Don't touch or commit them.

## Running macros

- FreeCAD 1.1 is at `/Applications/FreeCAD.app`. Macros are run from the Macros window, where the macro path is `hole-cutter/`.
- Headless runs work with `/Applications/FreeCAD.app/Contents/MacOS/FreeCAD -c "<python>"`. Use `runpy.run_path` after `FreeCAD.newDocument(...)`, because macros call `App.activeDocument()`.
- The `3DconnexionNavlib` dlopen error on startup is harmless.
- Macros must `import FreeCAD as App` before using `App.`.
- Macro files use tab indentation.

## lib.py helpers

- `getEmptyLayers()` returns `{'bases', 'inners', 'outers'}` lists.
- `addCutterPart(doc,x,y,size,lineWidth,addTo,baseHeight)`: the cutter tube, radius `size`, with a collar at `size+0.5`.
- `addTaperedCutterPart(doc,x,y,size,addTo,cutterHeight,baseHeight=2,wall=0.5)`: a tapered tube, `Part::Cone` with radius `size+0.5` at the base and `size` at the top, plus a straight bore of radius `size-wall`. `cutterHeight` is a parameter, not a global.
- `addPusherPart(doc,x,y,size,lineWidth,addTo,baseHeight,cutterHeight)`: a pusher pole, radius `size-2.5*lineWidth`. Height is `cutterHeight + baseHeight + 0.75`, so it follows the cutter height.
- `addBaseHolePart(...)`: a hole cut from the plate, radius `size+0.5`.
- `extrudeBase(shape,height,addTo)` appends to `addTo['bases']`.
- `groupHolesIntoStencil(addTo,name)` builds outers minus inners and sets the label. The object name gets an underscore (`Cutter_01`), not the space in the label.

## Art Deco Fan Stencil

- Holder/stencil and pusher are full size. Cutters are split into groups.
- `groupHoles` clusters holes by nearest neighbour, up to `maxHolesPerCutter` per group. The user changed this from 6 to 35 because 47 cutters was too many. The user is experimenting with this value, so the cutter count (currently 14) is expected to vary. Don't flag it as a problem.
- Each cutter is a convex plate around its own holes, extended by `cutterPlateMargin`. Every other hole is cut out of that plate with `addBaseHolePart`, so no cutter covers a hole it doesn't own.
- Cutter plates may overlap each other. Only one cutter goes in the clay at a time.
- Top-level settings: `baseHeight`, `cutterHeight`, `maxHolesPerCutter`, `cutterPlateMargin`, `cutterWall` (1mm), `pusherMargin` (6mm, applied to the left edge only via `leftMargin`), and `minPusherRadius` (0.5).
- `createLineOfHoles` skips any pusher pole whose radius is below `minPusherRadius`. It logs a warning with the position, radius and hole size, so small holes can be found in the Report view.
- Pass settings into each function as parameters (for example `createFan3(cutterHeight)` → `createCutterPieces(cutterHeight)`). Don't read top-level variables from inside functions.
- Verification: run headlessly, check that each cutter's shape is valid, and check `common` volume against foreign hole cylinders (radius `size+0.5`) is zero.
- Known open item: the `Box` object wasn't found under that name in the last check. It hasn't been investigated.
- Known issue: running from "Macro > Recent Macros" does nothing, but "Macro > Macros" works. Not investigated.

## Conventions

- Only comment code that needs clarification.
- Don't commit without being asked.
