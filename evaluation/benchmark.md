# Manual image benchmark

**Not run.** This is a proposed, staged validation design for a maintainer with authorized Midjourney access. It is not a benchmark result or an instruction to automate the service. Check the displayed usage before each stage and set a budget. Never interpret this document as permission to spend someone else's credits.

## Keep the experiment interpretable

Record date, model, interface, full prompt, seed, Raw/Standard, stylize, chaos, resolution, Thinking state, every active profile/style/reference, reference rights, actual job identifier, export dimensions, and any post-processing. Use base settings with optional profiles/styles/attachments cleared unless they are the factor under test. Store private identifiers outside the public repository.

Save every image in every grid, including failures. Do not cherry-pick one result per condition. For blind scoring, hide settings and randomize the viewing order. A fixed seed controls initial noise; it does not make different conditions visually identical or guarantee cross-version pairing.

## Stage 1: four useful questions, bounded pilot

Choose four of the original example briefs: portrait, clean product, interior, and two-person interaction. Use two predeclared seeds, 17 and 2901, and one four-image grid per prompt/seed/condition. Keep aspect ratio, SD, and chaos 0 fixed.

Compare these four conditions:

| Condition | Raw | Stylize | Thinking |
|---|---|---|---|
| A | Off | 100 | Off |
| B | On | 100 | Off |
| C | On | 50 | Off |
| D | On | 100 | On |

This is **32 jobs / 128 images**, assuming four images per job. B versus A isolates Raw, C versus B isolates stylize, and D versus B isolates Thinking. Do not compare C versus D as if only one control changed. Do not claim an optimum from this small pilot. If budget is smaller, reduce the number of subjects before running and report that narrower scope.

For a broader release claim, add the remaining four example briefs and at least one additional seed. Keep original and expanded results separately labelled; do not silently pool changed protocols.

## Stage 2: resolution and fidelity

Select a fixed set of accepted outputs before upscaling. Compare original versus 4K upscale at normal viewing size and 100%, and record every altered feature. This tests that operation, not the intrinsic quality of native HD. To compare SD versus native HD, use a separate matched-prompt experiment and retain both unscaled outputs.

Test a narrow edit separately using a source you own or have permission to use. Record the output model and compare identity, composition, colour, text, and protected areas. Measure pixel differences if unchanged regions are a requirement. Permission and privacy review come before uploading a real person's image.

## Score separate dimensions

Use 0–4 per dimension: 0 unusable, 1 major failures, 2 mixed, 3 minor issues, 4 convincing for the intended use. Write concrete defects beside the score.

1. Brief adherence: correct subjects, counts, action, placement, text, framing.
2. Physical coherence: geometry, perspective, anatomy, contact, shadows, reflections.
3. Materials and focus: plausible texture scale, surface response, depth, edges.
4. Photographic appearance: credible capture at delivery size and native detail.
5. Fidelity for edits only: protected features preserved.

Report aesthetic preference separately. A stylish image can fail realism or adherence. Do not use a single overall beauty score to hide missing objects or identity changes.

## Publish an honest result

Report counts of usable images per condition, all per-image scores, variability between subjects/seeds, usage, and failures. Include sample selection rules. If one reviewer scored everything, say so. Do not present precision unsupported by a small sample.

Keep a result table with columns: run ID, brief, seed, condition, image position, adherence, coherence, materials/focus, photographic appearance, fidelity if applicable, defects, usage, reference status, and post-processing. Separate model output from any human retouching.

Release wording should state exactly what passed: for example, "tested on four briefs, two seeds, 128 outputs" rather than "best realism settings." Recheck after model or service updates.
