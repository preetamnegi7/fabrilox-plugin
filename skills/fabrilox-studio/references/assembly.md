# Parts together: the Assembly workspace

## Make the parts

Name everything at the start: the assembly, and each part. The parts list, the drawing sheets and the files take these names, and "Untitled" on a finished drawing means going back over every sheet.

Work on one part at a time and finish each one, check included, before the next.

1. `fabrilox.call("open_workspace", { to: "assembly" })`, wait for the tools, then `fabrilox.call("create_part", { name: "Base" })`. It opens the new, empty part in the Model.
2. Build and check it there (see the page on one part).
3. `fabrilox.call("open_workspace", { to: "assembly" })` puts it back.
4. The same for the next part. The first part is grounded: it stays where it is, and the others are placed against it.

A part already open in the Model gets its name first, then goes in with `add_to_assembly`, as a copy: later changes to the original do not reach it. To change a part that is in the assembly, use `open_part`. More of the same part: `copy_part`. Screws, nuts and washers: `insert_standard` with the full designation, such as `ISO 4762 M6×20`; one that is not in Studio's tables is refused, so do not model a look-alike without saying so.

`rename_component` gives a part in the assembly its name, if the page has it. For copies of one part, its input `part: true` names the part itself, so that the parts list has one name for them all. The assembly itself takes its name when the person saves it, if the page has no tool for that; say so, since "Untitled" would stand on its sheet.

Use names a person understands ("Left arm"), because every later call finds the part by its name.

## Place them

`mate_parts` ties two places together, and Studio asks the person to press its button. For mates that belong together use `mate_set`, if the page has it: the person sees them all in one list and presses once. Otherwise tell them before the first one how many there will be.

- Think of one part as fully placed when it cannot move: usually a face on a face (`coincident`), then a hole on a hole (`concentric`), then one more thing against turning.
- A part can also be placed by its own planes: `a: { component: "Post", plane: "right" }`, with `coincident` or `distance`. That is the way to say how far from the middle it stands.
- A `distance` is signed: it runs the way the second part's plane or face looks, so -35 is on its other side. Check the place with `measure_assembly`.
- Name what you mean: a hole by its size, a feature by its name in the part's tree, or a face by the way it looks.

```js
await fabrilox.call("mate_parts", {
  mateKind: "concentric",
  a: { component: "Left arm", feature: { kind: "hole", match: { diameter: 6.6 } } },
  b: { component: "Base", feature: "Hole 1", role: "axis", index: 2 },
});
```

Two plates bolted together, holes over holes: a face on a face, then two holes on two holes, then one screw for every hole.

```js
await fabrilox.call("mate_parts", { mateKind: "coincident", a: { component: "Cover", face: "bottom" }, b: { component: "Base", face: "top" } });
await fabrilox.call("mate_parts", { mateKind: "concentric", a: { component: "Cover", feature: "Hole 1", role: "axis", index: 1 }, b: { component: "Base", feature: "Hole 1", role: "axis", index: 1 } });
await fabrilox.call("mate_parts", { mateKind: "concentric", a: { component: "Cover", feature: "Hole 1", role: "axis", index: 2 }, b: { component: "Base", feature: "Hole 1", role: "axis", index: 2 } });
await fabrilox.call("fill_holes", { designation: "ISO 4762 M6×16", into: "Cover", count: 4 });
```

`into` is the part the heads sit on. The screw's length is what it passes through plus about its own diameter in the tapped part, and no more than that part is thick.

If a part goes to the wrong side, take the mate back with `undo` and make it again with `aligned` the other way.

`fill_holes` seats a screw in every matching hole, with washer and nut if wanted. The person is asked once for the whole call.

**After screws, check each one's seat**, not only the list of clashes. A screw that is upside down, or stands beside its hole, can be free of clashes.

1. Count them: as many screws as holes that should have one. The answer of `fill_holes` says how many it seated.
2. `measure_assembly` gives where each stands and how it is turned. All screws of one pattern are turned the same way, and seen along the screw their places are the holes' places. The height given is the screw's own origin, which need not be the seat of its head.
3. Take one screenshot from the side (click a face of the view cube, bottom right; `render` shows the view as it stands and takes no direction): heads on the outside, threads into the part that is tapped or has the nut.

## Check it

- `describe_document`: how many constraints are met, in conflict or floating. It does not look for clashes.
- `check_assembly`: which parts overlap, by name and by how much, and which can still move. When it says that interference was not checked, say that; it is not "no clash".
- `measure_assembly`: where each part stands. Compare it with where it should stand. Two parts can be free of clashes and still be in the wrong place.

## Mend a clash

Find out which of the two is wrong before you change anything: a size, or a place. Measure both. A wrong size is changed in the part (`open_part`, then `edit_feature`); a wrong place is changed in the mate. A part with no mate has none to change: tie it with the mate that puts it right, and say that you added one. Then run `check_assembly` again, and look for a new clash that the change made elsewhere. A screw in a tapped hole overlaps its thread by nature: say so instead of moving it.

## Large assemblies

Work part by part and group by group, checking each group before the next. Ask `describe_document` for pages with `from` and `limit` rather than for everything at once.
