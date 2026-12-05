# Dad jokes

Claude Code's working words ("Dilly-dallying…") become dad jokes about code, coffee and computers. Nothing to look at in the window: it only changes the line Claude shows while it works.

## Build it

A mod with only a `mod.json`: no `view.js`, no slot.

- id `dad-jokes`, name "Dad jokes", kind `mod`, version `1.0.0`, api 1.
- Powers: `agents: ["spinner", "ask"]`. Nothing else: it runs no command, reads no file and reaches no site.
- `spinner.mode`: `replace`, so only these words show, never Claude's own.
- `spinner.ask`: "Short, clean dad jokes about programming, coffee and computers. Each one a single line, like a punchline you'd groan at." Coral asks the person's Claude for fresh ones with this text.
- `spinner.words`, these 25, each without a trailing "…" (Claude adds its own):
  - Reading a book on anti-gravity. Can't put it down
  - Using dark mode, since light attracts bugs
  - I'd tell a UDP joke, but you might not get it
  - Watching the stairs. They're always up to something
  - Writing on the whiteboard. It's remarkable
  - Telling a recursion joke. Telling a recursion joke
  - Sorting socks with bubble sort. Slow, but sure
  - Hiring an array. Must be good with indexes
  - Trying to catch fog. Mist
  - Brewing coffee. Java needs a warm start
  - Asking the calendar out. Its days are numbered
  - Fixing a broken pencil. Pointless
  - Looking for the bug. It's a feature in disguise
  - Naming variables. The hardest part of the job
  - Turning it off and on again
  - Making a belt out of watches. Waist of time
  - Planting a tree. Mostly binary
  - Giving the scarecrow an award. Outstanding in his field
  - Promoting the semicolon. It ends every argument
  - Reading the git log. Every commit tells a story
  - Teaching a cat to program. Purr programming
  - Counting the cows. Rounding up to the nearest herd
  - Ordering a byte to eat
  - Asking the server for a table. It said 404
  - Finding a fish with no eyes. Fsh

## Done when

`mods check dad-jokes` says ok, and a new Claude Code tab shows one of the jokes while it works.
