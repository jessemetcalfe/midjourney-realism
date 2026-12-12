# References and edits

## Pick the reference role

| Need | Route | Limit |
|---|---|---|
| Broad subject, composition, or colour influence | Inspiration image, formerly Image Prompt | Creates a new interpretation; not an exact identity or layout lock. |
| A visual treatment | Style Reference | Guides colour, texture, medium, and lighting rather than copying a person or object. |
| A collection defining a look | Moodboard | Aesthetic influence; not a character reference. |
| A specific change or reference-based subject | Edit Model | Verify fidelity and the output model after editing. |

The Attachments menu defaults to **Edit with prompt**. Select **Use for inspiration** when that is the intended role. Attachment use disables the prompt preview. Inspiration weight `--iw` ranges from 0 to 3 in V9, default 1.

Style Reference uses `--sref` and overall influence `--sw` (0–1000, default 100). Multiple references blend. These numerical settings are not realism scores. Leave older style version settings out of a V9 prompt unless compatibility is confirmed.

Moodboards use `--p`; the moodboard controls do not use `--sw` or `--sv`. Profile and moodboard codes can change with their content, so record the actual code in private experiment records when used. Public baseline examples omit them.

## Edit a supplied image

V9 image edits currently run through the V8.2 Edit Model. Report that boundary instead of describing the output as a native V9 edit.

The Edit Model takes up to four reference images. In Discord, instructions precede `--edit` and the image URL(s). It normally follows the first input's ratio unless `--ar` is supplied. Raw can increase textual control.

Give each input a role: subject identity, product geometry, environment, or permitted lighting/style influence. Describe the requested change and the important features to keep. For localized corrections, use the current selection tools and inspect protected regions and boundary joins.

If exact pixels, labels, or likeness are required, a generative prompt alone is insufficient. Preserve the accepted source and verify the output. Do not keep editing a drifted face in the hope that more texture will restore it.

## Keep the change local

For a cheek that looks too polished, start with the accepted image. If selection is available, keep the boundary clear of the lashes and lip edge. Ask for the existing side light to reveal a small change in texture beside the nose. Keep the same complexion, marks and makeup. Compare both sides of the boundary as well as the whole face.

If the brief says “describe her in words” or “use a different person”, carry over only the requested visible qualities. Leave earlier images detached. If the user needs continuity, keep the approved image separate from later attempts so a failed edit never becomes the new baseline.

## Privacy

Use images the user has permission to use. Keep confidential images, identifying information, private links and profile codes out of public examples. Before sharing a file with an image service, the user should check who can see it. A file stored privately on a device may be visible to others after upload.
