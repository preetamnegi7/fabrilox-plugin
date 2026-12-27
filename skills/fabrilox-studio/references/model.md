# One part: the Model workspace

## Directions

Lengths are in mm unless a tool's input says otherwise (a script uses the part's own unit), angles in degrees. Z is up.

| Plane | u runs along | v runs along | Extrude goes | `offset` is the plane's |
|---|---|---|---|---|
| `top` | X | Y | up, +Z | Z |
| `front` | X | Z | toward the viewer of the front, -Y | Y |
| `right` | Y | Z | +X | X |

A hole drills the other way: from `top` down, from `front` toward +Y, from `right` toward -X. So a hole in the back wall of a part gets the `front` plane with `offset` at the Y of the wall's front face.

After the first solid on a plane, compare the box in `measure` with the place you meant. It is the quickest way to find a part built on the wrong side.

## The usual order

Sketch, solid, cuts and holes, then rounds and bevels last. Centre the part on the origin when it is symmetric: holes and mirrors become easy.

A plate 80 × 50 × 8 with four 6.6 mm holes is one call:

```js
await fabrilox.call("run_script", {
  name: "Mounting plate",
  source: `
const plate = extrude(sketch("top", [centerRect([0, 0], 80, 50)]), 8);
hole("top", [[-32, -17], [32, -17], [32, 17], [-32, 17]], 6.6, { offset: 8 });
fillet("vertical", 5);
`,
});
```

The `name` in `run_script` names the folder in the tree, not the design. Name the design with `rename_part` or `name_design`, whichever the page has.

Expected: a box of 80 × 50 × 8, and a volume a little under 80 × 50 × 8 = 32000 less four holes of 274 each.

## A script or single tools

- `run_script` for more than about three features, anything that repeats, and for `loft`, `circularPattern`, `linearPattern` and `mirror`, which have no single tool. All or nothing: a failing line changes nothing and is told back with its number. Correct it and run the whole script again.
- Its words are in the tool's own input, in the description of `source`. Read the tool as section 2 of the skill shows for `hole`, with `run_script` in its place. Read it once before your first script.
- Single tools for a few features, and for what a script does not have: text on the part, sheet metal, surfaces, colour, sketch editing, a hole or a sketch on a named face.

A loft through four sections. Its sides are straight between them, with a crease at each:

```js
await fabrilox.call("run_script", {
  name: "Lofted body",
  source: `
const sizes = [[0, 60, 40], [30, 50, 34], [60, 36, 26], [90, 20, 16]];
loft(sizes.map(([z, w, d]) => sketch("top", [centerRect([0, 0], w, d)], { offset: z })));
`,
});
```

For a body that runs smoothly through three or more sections, add `{ smooth: true }` after the list, if the script tool's words name `smooth`. If they do not, build it as above and change it in the page: ask the person to double-click the loft in the tree, choose Smooth and press OK (two single clicks do not open it). Then measure again: the volume changes.

## Changing what is there

- `edit_feature` with no arguments lists the features with their sizes. Its outcome then reads `refused`, because nothing was changed: the list is in `message`. The values you can set have the names of the tool that makes the feature: `distance` for an extrude, `diameter`, `thread`, `depth` or `offset` for a hole, `radius` for a round. For example: `fabrilox.call("edit_feature", { feature: "Extrude 1", set: { distance: 12 } })`.
- **After a change of thickness, move what stood on the old face**: a hole drilled from the top has its own `offset`, so give it the new height too, then compare the volume.
- `remove_feature` takes a feature out, with everything built on it. The answer names what went.
- `parameters` gives a size a name and ties sizes together: `fabrilox.call("parameters", { list: true })` shows them all.

## Holes

- `hole` drills from a plane. Give the height of the face with `offset`, or name the face with `onFace`, so the hole follows it.
- For a screw, say what it is for: `clearanceFor: 6` for a bolt to pass, `thread: "M6"` for a tapped hole, `holeType: "counterbore"` for a sunk head. Studio takes the size from its tables, and `diameter` is then replaced.

## Rounds and bevels

- `scope` takes a whole set of edges. `top` means the outer edges of the top face, not the rims of its holes; for those use `top-and-holes` or `hole-rims`.
- **An inside corner, as where a bracket's two legs meet: name that one edge.** In a script `fillet([{ at: { x: 0, y: 22, z: 8 } }], 3)`, in the single tool `on: [{ at: { x: 0, y: 22, z: 8 } }]`: a point on the edge, with ALL THREE coordinates, away from its ends. Two coordinates fit several edges and are refused. Do not use the scope `concave` or `convex`: an older Studio takes every edge for it and answers `ok`. After it, compare the volume: a fillet inside a corner ADDS (1 - 0.785) × radius² × length.
- For single edges use `on`, naming what you know: `{ diameter: 20, at: { z: 30 } }`. If the name fits several edges, the refusal lists them.
- If a round comes back `skipped`, the reason is in the answer; often the radius is larger than the wall allows. Choose a smaller one and say so.

## Material and standards

Set the material before you speak of mass: `fabrilox.call("set_material", { material: "6061" })`. A name that fits several is refused with the list: take one in full from it, such as "Steel AISI 1018 (mild)", and say which you took. A design has no standard until the person wants one; `set_domain` sets general engineering in ISO metric.
