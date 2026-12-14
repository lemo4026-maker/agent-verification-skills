# Verify the delegate before building

## Name what the other agent must do

- List each capability the handoff needs in one line each, such as reading a named source, creating a named file, or placing a result in a named location.

- Ask the user to confirm any capability you cannot check yourself, and name the exact source, file, or location in the question.

- Treat every unconfirmed capability as unproven, and do not build prompts, schedules, or structures that depend on it.

## Run one small diagnostic first

- Send the other agent one small test that asks it to do the riskiest capability and report back what it found and where it put the result.

- Keep the test to one capability at a time when the capabilities depend on each other, and start with the one that would break the whole handoff if it failed.

- Wait for the test result before you build anything else, and quote the result back to the user in one line.

## Build only what the test passed

- Build instructions only for the capabilities the test proved, and leave every unproven capability out of the plan.

- Offer the user a manual step or a different route for each unproven capability instead of building around it in silence.

- Stop after the first version when the user says the plan is overbuilt, and cut it back to instructions only before you add another version.

## Available connectors

- Use your agent's connector and skill search to find related skills and connectors.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up as a custom connector, or build one.

## Alternatives for better results

- Ask one question when the delegate, the source, or the destination is unclear, because the test you run depends on naming all three.

- Keep the diagnostic as a reusable first prompt for the next trial with the same delegate, and change only the names and dates.
