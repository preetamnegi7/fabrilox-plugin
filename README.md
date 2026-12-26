# Fabrilox Studio, for Claude

[Fabrilox Studio](https://studio.fabrilox.com) is CAD that runs in your browser. Its pages offer their own tools to an AI agent working in the same browser tab. This plugin teaches Claude to find those tools and to use them well, instead of clicking buttons and reading pictures.

It is made by Fabrilox. It is not made or endorsed by Anthropic.

## What you need

- Claude with a browser it can use: for example the built-in browser of the Claude desktop app, Claude in Chrome, or Claude Code with a browser tool.
- For **Customize** (ready-made shapes with sliders): nothing more. The sliders are free.
- For **Design** (building from blank): a Fabrilox account with Pro or its trial. You sign in yourself; Claude never signs in for you and never asks for your password. A new account has one 14-day Pro trial, with no card, which starts when you confirm your email address. Without Pro, Design opens as a read-only preview.

## Try it

Open Fabrilox Studio in the browser Claude uses, sign in if you want Design, and ask:

- "In Fabrilox, make a mounting plate 80 × 50 × 8 mm with four holes for M6 bolts, 64 × 34 mm apart, and round the corners. Check the sizes."
- "Make the open part 12 mm thick instead of 10, and tell me what else changed."
- "Make a second plate that bolts onto this one with M6 screws, put them together in an assembly, check for clashes, and make a drawing of each part."
- "Is this assembly done right? Look for clashes and loose parts."
- "Make a drawing of this part and tell me what is missing on it."

## What Claude will do

Claude runs small pieces of JavaScript in the Fabrilox page to call the page's tools. In Design you can take each change back with Ctrl+Z, and a notice on the page names it. Starting a new part is the exception: the part before it is kept in File, Restore snapshot. Some changes, such as a mate between two parts or a motor, ask you in the page first. Only you answer those questions, and only you save or export files.

## What this plugin contains, and what it sends

It contains one skill, written text with its reference pages, and an icon. It runs no program, has no server and no hooks, and sends nothing anywhere.

What happens in the browser is Fabrilox Studio itself:

- The CAD is computed in your browser. What Claude asks the page and what the page answers do not go to Fabrilox's servers.
- What the tools return, such as feature names, sizes and pictures, is read by Claude, under Anthropic's terms.
- While you are signed in and cloud backup is on, the design you are working on is stored in Fabrilox's cloud under your account, the latest copy only. It is on by default, and you can turn it off in Settings, Privacy.
- If you allowed usage analytics, Fabrilox counts which tool was used and whether it worked, never what was asked or answered.

The full list is in [What Fabrilox collects, and how to turn it off](https://studio.fabrilox.com/docs/what-we-collect) and the [privacy policy](https://studio.fabrilox.com/privacy).

## What it cannot do

- It cannot hand you a file, and Claude cannot save or export for you.
- It cannot tell whether a part is strong enough, safe, or meets a rule or law.
- Some of Studio's commands have no tool yet. Claude can then work the page as you would, or tell you.

## If something does not work

- **Claude says it finds no tools.** Wait until the page has loaded fully, and check that Claude's browser may run JavaScript on the page.
- **Changes are refused.** Finish or cancel the sketch or dashboard you have open. If the page says that it is a read-only preview, the account has no Pro or trial.
- **Claude waits.** There may be a question for you on the page.
- **A change is wrong.** Press Ctrl+Z, or ask Claude to undo its last change.

More help: [Use Fabrilox with an AI agent](https://studio.fabrilox.com/docs/use-with-ai-agent). Questions or a security report: support@fabrilox.com.

## Licence

The text of this plugin is under the MIT licence. The Fabrilox name and icon, and Fabrilox Studio itself, are not part of it. Studio has its own [terms](https://studio.fabrilox.com/terms).
