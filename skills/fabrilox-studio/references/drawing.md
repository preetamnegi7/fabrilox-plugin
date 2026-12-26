# Drawing sheets: the Drawing workspace

1. Finish and check the part or the assembly first. A drawing of a wrong part is a wrong drawing.
2. Open it: `fabrilox.call("open_workspace", { to: "drawing" })`. For the assembly's drawing add `of: "assembly"`. Wait for the tools.
3. `create_drawing` makes the sheet: views, hole notes, dimensions and the title block. For an assembly, `draw_all_parts` makes the assembly's sheet with its parts list, and a sheet for each made part.
4. `describe_document` reads the sheet's own review: how ready it is, errors, warnings, and each finding by name. Work through the errors.
5. Take a screenshot and read it as the person in the workshop would: is every size there that they need to make the part, does any text cover another, is the title block right?

What you can change with tools: a detail view, an auxiliary view, a flat pattern view, a view's scale and place, the sheet's name, and how dimension lines are drawn. For a section view, single dimensions, notes and title fields there is no tool; `fabrilox.cannot()` names them. Work those on the page as a person does, or tell the person.

Tolerances, geometric tolerances and manufacturing notes are never put on by `create_drawing`. They wait for the person's approval in the Drawing assistant. Tell them how many are waiting; do not invent a tolerance.

The PDF is the person's press: Export, then PDF.
