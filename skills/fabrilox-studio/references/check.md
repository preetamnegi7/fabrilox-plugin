# Before you say it is done

Go back to the numbers you wrote down at the start, and check each against a measurement.

**A part**

1. `describe_document`: every solid feature reads `built`. `skipped`, `no-effect` or `unknown` is not done. `unverified` means that it is still building: ask again.
2. `measure`: the size and the volume against what you worked out. A mass needs a material. A figure called an estimate is reported as an estimate.
3. Holes: ask for the round faces, and compare each diameter and centre with the requirement. Read "A round is not always a hole" below before you count.

```js
await fabrilox.call("measure", { queries: [{ kind: "cylinders" }] });
```

4. Distances that matter (a wall, a gap, a centre distance): a `distance` query between two faces.
5. One screenshot, for the side and the direction.
6. If the person will make it, `fabrilox.call("describe_document", { report: true })` gives the mass, the thinnest wall, the findings and what was not checked. The first answer is its headline; add `reportPage: 1`, 2 and so on for the rest.

**A round is not always a hole.** An inside fillet, a slot's end and a groove are hollow rounds too. Never pass on the summary's count of holes by itself:

- Where each round has `turnDeg`, a hole is one that goes more than half way round (a whole one reads 360) and reads BORE. An inside fillet reads PART-ROUND, about 90.
- Where it has none, an older Studio is counting every hollow round as a hole. Take out the ones you know: a BORE whose Ø is twice the radius of a fillet or slot you or the person made (R3 reads Ø6), and whose centre is not one of the hole places.
- The number of holes to report is the number of BOREs that stand at a hole's place. Compare it with the places the hole features hold. If the two differ, say so and find out which round it is before you report.
- Name the others as what they are: "six Ø6.6 holes and one R3 inside fillet".

**An assembly**: `check_assembly` for clashes and loose parts, `measure_assembly` for where each part stands, and for a mechanism the run (see the page on how it moves).

**A drawing**: its review from `describe_document`, and one look at the sheet.

**Then tell the person, briefly**

- what you made, with the measured size, and the volume or mass
- each requirement and the measured value beside it, any miss first
- what you chose yourself
- what you did not check, and what still waits for their press

"Is it done right?" about a design you did not build is the same list: ask what it must do, measure, and answer with numbers.
