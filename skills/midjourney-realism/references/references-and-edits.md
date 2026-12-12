# References and edits

## Pick the reference role

| Need | Route | Limit |
|---|---|---|
| Broad subject, composition, or colour influence | Inspiration image, formerly Image Prompt | Creates a new interpretation; not an exact identity or layout lock. |
| A visual treatment | Style Reference | Guides colour, texture, medium, and lighting rather than copying a person or object. |
| A collection defining a look | Moodboard | Aesthetic influence; not a character reference. |
| A specific change or reference-based subject | Edit Model | Verify fidelity and the output model after editing. |

The updated Attachments menu defaults to **Edit with prompt**. Select **Use for inspiration** when that is the intended role. Attachment use disables the prompt preview. Inspiration weight `--iw` ranges from 0 to 3 in V9, default 1. [Inspiration Images](https://docs.midjourney.com/hc/en-us/articles/32040250122381-Inspiration-Images)

Style Reference uses `--sref` and overall influence `--sw` (0–1000, default 100). Multiple references blend. These numerical settings are not realism scores. Do not infer V9 `--sv` defaults from sections explicitly describing V6/V7. [Style Reference](https://docs.midjourney.com/hc/en-us/articles/32180011136653-Style-Reference)

Moodboards use `--p`; the documented moodboard controls do not use `--sw` or `--sv`. Profile and moodboard codes can change with their content, so record the actual code in private experiment records when used. Public baseline examples omit them. [Moodboards](https://docs.midjourney.com/hc/en-us/articles/39193335040013-Moodboards)

## Edit a supplied image

V9 image edits currently run through the V8.2 Edit Model. Report that boundary instead of describing the output as a native V9 edit. [Version](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version)

The Edit Model takes up to four reference images. In Discord, instructions precede `--edit` and the image URL(s). It normally follows the first input's ratio unless `--ar` is supplied. Raw can increase textual control. [Edit Model](https://docs.midjourney.com/hc/en-us/articles/48495453462797-Edit-Model)

Give each input a role: subject identity, product geometry, environment, or permitted lighting/style influence. Describe the requested change and the important features to keep. For localized corrections, use the current selection tools and inspect protected regions and boundary joins. [Modifying Your Creations](https://docs.midjourney.com/hc/en-us/articles/33329329805581-Modifying-Your-Creations)

If exact pixels, labels, or likeness are required, a generative prompt alone is insufficient. Preserve the accepted source and verify the output. Do not keep editing a drifted face in the hope that more texture will restore it.

## Source use

Use your own material or references with the necessary permission. Do not distribute a source image merely because its post is public. Before uploading confidential imagery, check the actual account's visibility and the provider's current terms; a private local file does not imply a private cloud result. [Editor responsibilities](https://docs.midjourney.com/hc/en-us/articles/32764383466893-Editor), [Terms](https://docs.midjourney.com/hc/en-us/articles/32083055291277-Terms-of-Service)
