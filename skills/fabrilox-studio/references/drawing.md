# Drawing sheets: the Drawing workspace

1. Finish and check the part or the assembly first. A drawing of a wrong part is a wrong drawing.
2. Open it: `fabrilox.call("open_workspace", { to: "drawing" })` for the part in the Model, `fabrilox.call("open_workspace", { to: "drawing", of: "assembly" })` for the assembly. Wait for the tools.
3. Drawing several sheets can take a minute or more: start it and look again later, as SKILL.md shows.
4. `create_drawing` makes the sheet: views, hole notes, dimensions and the title block. For an assembly, `draw_all_parts` makes the assembly's sheet with its parts list, and a sheet for each made part. Without `open_sheet`, bring a sheet to the front by its tab at the top of the page, then read it with `describe_document`.
5. `describe_document` reads the review of the sheet in front: how ready it is, errors, warnings, and each finding by name. If its inputs have `sheets`, one call with `{ sheets: true }` gives every sheet at once: its name, the part it draws, its title block, its errors and its worst findings. Start there. Work through the errors. On an assembly sheet, a missing size of a hole or an edge belongs on that part's own sheet: say so instead of adding it here.
6. Take a screenshot and read it as the person in the workshop would: is every size there that they need to make the part, does any text cover another, is the title block right?

What you can change with tools: a detail view, an auxiliary view, a flat pattern view, a view's scale and place, the sheet's name, and how dimension lines are drawn. If an assembly's sheet lacks its overall sizes, `auto_dims` puts them on, if the page has it. If the page has them, `open_sheet` brings another sheet to the front and `title_block` fills in its title, part number and the like. Do a set of sheets in one script: for each, bring it to the front, then name it and fill its title block. Write only what the person told you or the design holds; leave an unknown number empty and say so. For a section view, single dimensions and notes there is no tool; `fabrilox.cannot()` names them. Work those on the page as a person does, or tell the person.

Tolerances, geometric tolerances and manufacturing notes are never put on by `create_drawing`. They wait for the person's approval in the Drawing assistant. Tell them how many are waiting; do not invent a tolerance.

The PDF is the person's press: Export, then PDF.
