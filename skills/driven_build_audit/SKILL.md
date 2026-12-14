# Drive a Build Before You Call It Done

## Add hooks for rare states

- Ship a URL debug hook that forces each rare state the build must show, such as a rare spawn, a result screen or a boss state.

- Keep each hook narrow so it forces only the next occurrence and leaves the normal rates and flow unchanged.

- Name each hook in the build notes so the audit can drive the exact state without waiting for chance.

## Drive the build in play

- Drive the build through the real controls from start to finish instead of reading the source alone.

- Drive each debug-hook state through the same controls a player uses and watch the full transition.

- Drive the longest and the shortest path the build offers and confirm each one reaches its ending.

- Treat a builder self-report as a claim to test and let the driven result win when the two disagree.

## Capture and check the visible result

- Capture the rendered screen at the smallest supported width and at the height a phone shows.

- Confirm each element the build promises is visible in the capture and not pushed out of view by layout.

- Check labels and symbols at the captured size and fix any clipping or overlap before you report.

- Reuse the exact on-screen renderer for any share or result image so the exported image matches the screen.

## Report what you drove

- List each path you drove and each capture you checked in the completion report.

- List each rare state you reached through a hook and the result you saw in play.

- Mark any path or state you could not drive as untested and say what blocks it.

- Never report a build complete from source review or a builder report alone.

## Available connectors

- Use your agent's connector and skill search to find related skills and connectors.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up as a custom connector, or build one.

## Alternatives for better results

- Build the smallest playable slice first and drive it before you extend the build to the full set.

- Keep a short checklist of the states each build must show and drive the same checklist on every revision.
