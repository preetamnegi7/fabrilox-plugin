# How it moves: joints, stops and motors

Motion lives in the Assembly workspace. A joint is a mate that leaves one movement free.

1. **Tie the parts with the right joint** through `mate_parts`: `pin` turns, `slider` slides, `cylinder` does both, `ball` turns every way, `fasten` holds still. The person presses for each one.
2. **Read the joints.** `describe_document` lists them as J1, J2 and so on. The later tools take these names.
3. **Stand it at its start.** `move_joint` slides or turns a joint from where it stands: `fabrilox.call("move_joint", { joint: "J1", byDeg: 30 })`. Do this before setting stops, because the place where it stands is zero.
4. **Set the stops** with `set_limits`, in degrees or mm. The person is asked.
5. **Add the motor** with `add_driver`: which joint, from where to where, in how many seconds. The person is asked. One motor for each free movement you want to drive.
6. **Measure the run**, do not judge it by eye:
   - `measure_run`: each joint's range and peak speed, and whether it reverses.
   - `scan_clearance`: contact anywhere in the run, not only at rest. It checks a number of positions; say how many. Contact between two of them can be missed.
   - `force_ratio`: what the mechanism multiplies, without friction and at slow speed. Say both.

Without a motor these three say so and measure nothing. That is not a pass.

They measure movement and contact. They do not tell what force the parts can carry.
