# Parts together: the Assembly workspace

## Make the parts

Work on one part at a time and finish each one, check included, before the next.

1. `fabrilox.call("open_workspace", { to: "assembly" })`, wait for the tools, then `fabrilox.call("create_part", { name: "Base" })`. It opens the new, empty part in the Model.
2. Build and check it there (see `model.md`).
3. `fabrilox.call("open_workspace", { to: "assembly" })` puts it back.
4. The same for the next part. The first part is grounded: it stays where it is, and the others are placed against it.

A part already open in the Model goes in with `add_to_assembly`, as a copy: later changes to the original do not reach it. To change a part that is in the assembly, use `open_part`. More of the same part: `copy_part`. Screws, nuts and washers: `insert_standard` with the full designation, such as `ISO 4762 M6×20`; one that is not in Studio's tables is refused, so do not model a look-alike without saying so.

Use names a person understands ("Left arm"), because every later call finds the part by its name.

## Place them

`mate_parts` ties two places together. Studio asks the person to press its button for each mate. Before the first one, tell them how many there will be.

- Think of one part as fully placed when it cannot move: usually a face on a face (`coincident`), then a hole on a hole (`concentric`), then one more thing against turning.
- Name what you mean: a hole by its size, a feature by its name in the part's tree, or a face by the way it looks.

```js
await fabrilox.call("mate_parts", {
  mateKind: "concentric",
  a: { component: "Left arm", feature: { kind: "hole", match: { diameter: 6.6 } } },
  b: { component: "Base", feature: "Hole 1", role: "axis", index: 2 },
});
```

If a part goes to the wrong side, take the mate back with `undo` and make it again with `aligned` the other way.

`fill_holes` seats a screw in every matching hole, with washer and nut if wanted. The person is asked once for the whole call.

## Check it

- `describe_document`: how many constraints are met, in conflict or floating. It does not look for clashes.
- `check_assembly`: which parts overlap, by name and by how much, and which can still move. When it says that interference was not checked, say that; it is not "no clash".
- `measure_assembly`: where each part stands. Compare it with where it should stand. Two parts can be free of clashes and still be in the wrong place.
- Screws: count them against the holes, and look at each one in a picture. A screw that stands upside down, or beside its hole, clashes with nothing.

## Mend a clash

Find out which of the two is wrong before you change anything: a size, or a place. Measure both. A wrong size is changed in the part (`open_part`, then `edit_feature`); a wrong place is changed in the mate. Then run `check_assembly` again, and look for a new clash that the change made elsewhere. A screw in a tapped hole overlaps its thread by nature: say so instead of moving it.

## Large assemblies

Work part by part and group by group, checking each group before the next. Ask `describe_document` for pages with `from` and `limit` rather than for everything at once.
