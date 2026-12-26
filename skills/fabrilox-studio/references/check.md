# Before you say it is done

Go back to the numbers you wrote down at the start, and check each against a measurement.

**A part**

1. `describe_document`: every solid feature reads `built`. `skipped`, `no-effect` or `unknown` is not done. `unverified` means that it is still building: ask again.
2. `measure`: the size and the volume against what you worked out. A mass needs a material. A figure called an estimate is reported as an estimate.
3. Holes: ask for the round faces, and compare each diameter and centre with the requirement. A hole reads BORE.

```js
await fabrilox.call("measure", { queries: [{ kind: "cylinders" }] });
```

4. Distances that matter (a wall, a gap, a centre distance): a `distance` query between two faces.
5. One screenshot, for the side and the direction.
6. If the person will make it, `fabrilox.call("describe_document", { report: true })` gives the mass, the thinnest wall, the findings and what was not checked.

**An assembly**: `check_assembly` for clashes and loose parts, `measure_assembly` for where each part stands, and for a mechanism the run (see `motion.md`).

**A drawing**: its review from `describe_document`, and one look at the sheet.

**Then tell the person, briefly**

- what you made, with the measured size, and the volume or mass
- each requirement and the measured value beside it, any miss first
- what you chose yourself
- what you did not check, and what still waits for their press

"Is it done right?" about a design you did not build is the same list: ask what it must do, measure, and answer with numbers.
