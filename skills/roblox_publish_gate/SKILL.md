# Gate a Roblox Publish on Compile and Spawn Checks

## Compile before you publish

- Compile every server script and every client script with the official Luau compiler before you publish a place.

- Check register and language limits as part of that compile pass because a build can succeed while a script never starts.

- Fix every compile error and compile again before publishing. Never publish a revision whose syntax or limits you could not check and never ask the user to be the first compile test.

- Keep the working compiler route in the project notes so the next revision reuses it instead of rediscovering it.

## Screen assets and stop on account blocks

- Screen every image and audio asset before upload for photoreal human faces, group photos and profanity. Replace a flagged asset with a faceless, illustrated or back view version or with clean wording.

- Serialize bulk uploads under one coordinator across chats and games so one account level block stops the whole batch.

- Stop all uploads and publishes on the first account level 403 and check account status and violations before you assume a rate limit. Do not schedule parallel retries in other chats while the cause is unknown.

- Resume one game at a time after the block clears and confirm moderation approved from the assets API before you say an asset is live. An asset still Reviewing is not yet live or reflected.

## Verify the spawn view

- Put a visible version marker in the place so the user and you can tell the new revision from the old one at a glance.

- Check the first screen from the exact spawn position and facing. Confirm the entry, the team or start cue and the main controls are visible together and nothing blocks the view.

- Subtract guidance before you add more. Keep signs and HUD small enough that the play area stays readable and check every text surface for contrast, outline, wrapping and alignment.

- Verify client side sound and visibility yourself where the route allows it. A server side check does not prove the player hears or sees the result.

- Place comparison variants together in one place, in front of spawn, with name labels. Never scatter variants across places or behind the spawn point.

## Report the publish

- Report a revision as reflected only after compile passes, the publish operation completes and moderation is approved. A revision or asset still Reviewing is not yet reflected, and build success alone is not reflection.

- State the compile result for server and client, the revision, the moderation approved state and what you checked from spawn in the completion report.

- Mark any check you could not run as untested and name what blocks it instead of claiming the revision works.

- Include the experience entry link in every Roblox publish or fix report.

## Available connectors

- Use your agent's connector and skill search to find related skills and connectors.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up as a custom connector, or build one.

## Alternatives for better results

- Publish the smallest revision that proves the script starts and the spawn view reads, then layer density and effects onto that proven base.

- Keep a per game publish checklist with the compile route, the version marker location and the spawn checks, and run the same list on every revision.
