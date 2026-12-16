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
- `addTaperedCutterPart(doc,x,y,size,addTo,cutterHeight,baseHeight=2,wall=0.5)`: a tapered tube, `Part::Cone` with radius `size+0.5` at the base and `size` at the top, plus a straight bore of radius `size-wall`. `cutterHeight` is a parameter, not a global. It has no square holes.
- `addPlateSquareHole(doc,x,y,squareHoleSize,baseHeight,addTo)`: a vertical square hole `Part::Box` through the base plate, appended to `inners`.
- `addPusherPart(doc,x,y,size,lineWidth,addTo,baseHeight,cutterHeight)`: a pusher pole, radius `size-2.5*lineWidth`. Height is `cutterHeight + baseHeight + 0.75`, so it follows the cutter height.
- `addBaseHolePart(...)`: a hole cut from the plate, radius `size+0.5`.
- `extrudeBase(shape,height,addTo)` appends to `addTo['bases']`.
- `groupHolesIntoStencil(addTo,name)` builds outers minus inners and sets the label. The object name gets an underscore (`Cutter_01`), not the space in the label.

## Art Deco Fan Stencil

- Holder/stencil and pusher are full size. Cutters are split into groups.
- `groupHoles` uses capacity-limited k-means (k = ceil(holes / `maxHolesPerCutter`)), so each cutter is compact and no stray holes are left far from their group. Don't go back to greedy nearest-neighbour grouping, as it left isolated holes. The user changed this from 6 to 35 because 47 cutters was too many. The user is experimenting with this value, so the cutter count (currently 14) is expected to vary. Don't flag it as a problem.
- Each cutter is a convex plate around its own holes, extended by `cutterPlateMargin`. Every other hole is cut out of that plate with `addBaseHolePart`, so no cutter covers a hole it doesn't own.
- Cutter plates may overlap each other. Only one cutter goes in the clay at a time.
- Top-level settings: `baseHeight`, `cutterHeight`, `maxHolesPerCutter`, `cutterPlateMargin`, `cutterWall` (1mm), `pusherMargin` (6mm, applied to the left edge only via `leftMargin`), `minPusherRadius` (0.5), `squareHoleCount` (3), `squareHoleSize` (2mm), `squareHoleBand` ((0.05, 0.20, 0.40): min, aim, max as fractions of the way from a cutter's centre to its edge), `labelFont`, `labelSize` (stencil numbers, 6mm), `cutterLabelSize` (cutter numbers, 3mm), and `minCutterLabelSize` (1.5mm).
- Each cutter's base plate has `squareHoleCount` vertical square holes, placed by `findFreeSpot` spread round the plate, aiming at `squareHoleBand`'s middle value and kept within its min and max. They are `inners` of that cutter's own layer. Square holes are not in the tube walls.
- Each cutter's number is engraved 0.4mm deep (`cutterLabelDepth`) into the top of its own base plate by `createCutterPieces`. The stencil numbers use the same 0.4mm recess depth, but cut into the holder underside (z=0, the cutter side, which faces away from the clay). Both are recesses, not through-cuts. Cutter numbers sit in the same corner of every plate (the plate's top-left bounding corner), so numbers line up across cutters. If it doesn't fit, it shrinks by 0.5mm steps down to `minCutterLabelSize`, and it logs a message if it still doesn't fit.
- `findFreeSpot(hull, target, avoid, radius, edgeMargin, step)` is the shared placement helper. It returns the nearest grid point inside the hull that is clear of every avoided circle `(x,y,r)`, or None.
- Registration marks: `addCutterLabels` recesses each stencil number into the holder underside (z=-1 to 0.4) at the same XY spot as its cutter's number. Then `flipStencilBesideCutters` rotates the holder 180° about X, so the recesses end up on top (print-up, facing the cutters) and it sits 10mm beyond the cutters' right edge. The flat face is now at the bottom, on the clay. `createCutterPieces` returns those spots as `labelSpots`. Holes may cut through a recessed number, so only the holder's hole field plus an 8mm margin and other numbers are avoided. Labels are `Part::Feature` shapes made by `makeLabelShape`/`addLabelPart` in `lib.py`, using the font at `labelFont`. Each stencil label is Y-mirrored with `transformGeometry` (a `Matrix` with `A22=-1`) before placement. `Shape.mirror` does not modify the shape in place, and `Part.Compound` has no `mirrored`, so the result must be assigned back. The pre-mirror corrects the text as seen from the cutter side after the flip. The user has not yet confirmed this visually.
- `createFan2(cutterHeight, squareHoleCount, squareHoleSize, squareHoleBand, labelFont, labelSize, cutterLabelSize, cutterLabelDepth, ...)` takes these as parameters. `createFan2` is the active layout; `createFan3` is an older duplicate kept for reference. Values flow through parameters, not globals, as the user asked.
- `createLineOfHoles` skips any pusher pole whose radius is below `minPusherRadius`. It logs a warning with the position, radius and hole size, so small holes can be found in the Report view.
- Pass settings into each function as parameters (for example `createFan2(cutterHeight)` → `createCutterPieces(cutterHeight)`). Don't read top-level variables from inside functions.
- Verification: run headlessly, check that each cutter's shape is valid, and check `common` volume against foreign hole cylinders (radius `size+0.5`) is zero.
- Known open item: the `Box` object wasn't found under that name in the last check. It hasn't been investigated.
- Known issue: running from "Macro > Recent Macros" does nothing, but "Macro > Macros" works. Not investigated.

## Conventions

- Only comment code that needs clarification.
- Don't commit without being asked.
