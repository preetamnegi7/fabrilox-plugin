# Bent sheet parts

Build sheet parts with the sheet metal tools, in the Model workspace. A part extruded to look like a bent sheet has no flat pattern.

1. **Decide the sheet first**: thickness, inside bend radius, and the K-factor. Ask for the K-factor if the workshop has one; otherwise say which you used.
2. **The base.** Draw the flat's outline with `add_sketch`, then `sheet_base`. A closed outline makes a plate; an open line of straight lines makes a bent strip.
   The answers give the ids the next calls need: `data.sketchId` from `add_sketch`, `data.featureId` from `sheet_base`. Unless you say otherwise, the outline you draw and a flange's length are outside sizes.
3. **Flanges** with `sheet_flange`: name the edge by a point on it, in the base sketch's u and v, away from the corners.

```js
await fabrilox.call("sheet_flange", { edge: { of: "<featureId from the base's answer>", at: { u: 60, v: 0 } }, length: 25, angle: 90 });
```

   The same tool makes hems, jogs, sketched bends and broken corners through `form`.
4. **Holes and cut-outs** after the flanges they belong to. Keep them clear of the bends.
5. **Sizes shared by the whole part** (thickness, radius, reliefs, corners) with `sheet_settings`.
6. **Read the flat** with `flat_pattern`: the blank's size, its holes, and each bend with its angle, radius and allowance. If the part has no flat pattern it says why.

A solid with one even wall can become a sheet part with `sheet_convert`.

A flange's length runs from the outer corner of the bend to its end, so a U made from a 60 mm base and two 25 mm flanges is not 110 mm long when flat. Quote the blank from `flat_pattern`, never from adding the sides.
