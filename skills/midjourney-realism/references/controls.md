# Controls and compatibility

## V9 boundaries

Use `--v 9` for new V9 images. Keep Niji and older model settings separate. Leave out `--q`, `--oref`, `--ow`, `--cref`, `--cw`, `--turbo` and text weights using `::`. If a user supplied one, explain the change briefly. For a request to keep a particular subject, consider an edit. For a quality request, decide which part of the image needs to be resolved and choose a suitable resolution.

## Working controls

| Control | What it changes | Where to start |
| --- | --- | --- |
| `--raw` | Reduces automatic styling | Try it when the prompt already gives clear photographic direction. Compare with Standard to judge the trade-off. |
| `--s N` | Stylize, 0–1000, default 100 | Lower values favour a literal interpretation. Compare 100 with 50 if the look is taking over. Keep intentional styling. |
| `--c N` | Variety across candidates, 0–100, default 0 | Use 0 for comparisons. Raise it when exploring compositions. |
| `--seed N` | Starting noise, integer 0–4294967295 | Match it within a comparison. A seed cannot guarantee identical pixels or the same person. |
| `--ar W:H` | Frame proportions in positive whole numbers | A 4:5 portrait can be a close-up or a distant full figure. Describe framing separately. The longer side can be up to 14 times the shorter one in SD or 4 times in HD. |
| `--thinking` | Extra interpretation of the request | Try it for a missed spatial relationship. Recheck object count and placement. |
| `--sd` or `--hd` | Standard or higher generation resolution | Pick one. Hold it fixed for comparisons. Writing “8K” does not select a resolution. |
| `--no item1, item2` | Excludes unwanted elements | Keep the list short. Each word may be read separately. Avoid excluding “extra fingers” when the hands need to show. Describe the grip. |

For a first comparison of a vertical shot, try `--ar 4:5 --v 9 --raw --s 100 --c 0 --sd`. Change one choice at a time. If the user asks for 6:1 in HD, explain the limit. Offer SD to keep the shape, or 4:1 to stay in HD. Do not silently crop or stretch the composition.

## Text and settings

Put the description first. Use ordinary spaces and a pair of ASCII hyphens before each parameter. Keep punctuation off the last value. Check the 4,096-character V9 ceiling and any shorter user limit, including the flags. Remove filler before cutting the action, framing, focal detail or requested settings. Avoid repeat flags and permutation braces for a single job.

Put required lettering in double quotes. Describe its surface, size and position. Inspect every character in the result. For exact branding, keep the approved artwork separate.

Check active profiles, moodboards, styles, resolution and saved suffixes. A profile can persist even if its code is absent from the prompt. Stylize can change its influence too. Record the settings for each comparison without sharing private codes.

Check the displayed usage before choosing Thinking, HD, a speed mode, a batch or an upscale. For a larger version, try Upscale (4K) on an accepted frame and check the saved dimensions. Compare the original and upscale at the same display size, then at native size around eyes, fine edges and text.
