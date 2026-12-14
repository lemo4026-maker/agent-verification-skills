# Label Uncalibrated Estimates Before You Present Them

## Separate measured results from guesses

- List every number, weight, formula and threshold a computed result depends on before you present the result.

- Trace each item to a named source you actually read, and mark any item with no source as uncalibrated and provisional in the same place the result appears.

- Never present a hard coded weight, a guessed formula or a single unsourced claim as a measured judgement.

- When the user asks what evidence a result rests on, stop and gather sources before you defend the result.

## Never fabricate a fallback value

- Show a missing measurement as unmeasurable instead of filling it with a plausible looking number.

- Never add random jitter, hash derived filler or any other invented variation to make a sparse measurement look complete.

- Leave a zone, a score or a total blank and labelled unmeasured when fewer than the required inputs exist, and say what input would complete it.

- Treat a detection step that cannot see the feature as unproven, and say so instead of scoring around the gap.

## Label the assumed spec on every spec dependent output

- Name the exact spec each spec dependent output assumes, such as the machine, the probability and the border, beside the output itself.

- When no spec is selected, show a clear banner that the output uses a default spec, name the default, and mark every derived figure as a reference value only.

- Hide a spec dependent output when the assumed spec is unknown and the output would mislead without it, or label it so the user cannot mistake it for a result for their machine.

- When a spec is selected, show the published figure beside the calculated figure and mark every derived or assumed item as derived or assumed.

## Verify against measured data before claiming accuracy

- Add a measured against predicted step for every estimate you claim is accurate, and report the error, the sample size and the uncertainty range.

- Never claim precision tighter than the sample supports, and state the sample size beside any accuracy claim.

- Recheck the calibration labels from the start after any fix, and do not carry a calibrated label forward from before the fix.

## Available connectors

- Use your agent's connector and skill search to find related skills and connectors.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up as a custom connector, or build one.

## Alternatives for better results

- Gather sources before you build when the user asks for an evidence based tool, so the first version already carries its calibration labels.

- Build the smallest verifiable slice first and confirm its numbers against a measured case before you extend the tool to more cases.

- Ask the user for the machine or spec before you compute a spec dependent figure, so the result never rests on a silent default.
