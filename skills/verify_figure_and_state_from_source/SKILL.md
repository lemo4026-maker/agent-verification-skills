# Verify Figures and States From the Source View

## Read expiry figures from the breakdown page

- Open the detail or breakdown page for the account before you state any expiry figure.

- Read each dated row on that page and report the amount that expires on that date.

- Never present a summary total or a balance total as the amount expiring on one date.

- State the page you read and the rows you used so the user can check the same figures.

## Read send states from the log or queue

- Open the reservation record, queue or log before you state a send state.

- Read the actual status field and report only the state it shows.

- Treat a request to send or delete as no evidence that the send or delete happened.

- Distinguish requested, queued, sent, failed and deleted states in plain words.

## Author scheduled jobs to count at runtime

- Never bake a volatile count into a scheduled or recurring job body. Remaining stock, items left, days until exhaustion and alert dates all go stale when the underlying ledger changes.

- Write the counting method into the job body instead. Name the ledger or log to open at runtime, the rows that count as used and unused, and the threshold rule to apply to the counted result.

- Keep fixed facts in the job body only when they cannot change, such as the item assigned to that run, its time and its approved copy.

- When the underlying stock or ledger changes, search the future job bodies for baked counts and stale thresholds before the next run fires. Replace each stale number with the runtime counting method rather than a newly correct number.

- Verify every edited job by reading it back, and confirm the assigned item, time and copy stayed untouched.

## Report only what the source view shows

- Cite the page or record you opened in the same message as the figure or state.

- Mark a figure or state you could not open as unverified and say what is missing.

- Correct a wrong figure or state at once and replace it in every place it appeared.

- Never assert a figure or state from memory, from a summary or from an earlier round.

## Available connectors

- Use your agent's connector and skill search to find related skills and connectors.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up as a custom connector, or build one.

## Alternatives for better results

- Ask the user to open the detail page and read the rows aloud when the page will not load in session.

- Save the detail page rows to the task record so later reports read the saved rows instead of the summary.

- Recount from the ledger at report time when a scheduled job cannot be edited before its next run, and say in the report that the job body figure was stale.
