# Your first image in Midjourney

[Home](../README.md) · [Install](install.md) · [More examples](examples.md)

You will use two windows. Your assistant writes the brief. [Midjourney Create](https://www.midjourney.com/imagine) generates the image when you submit the brief there. The skill does not need a Midjourney login or an API key.

## 1. Describe the moment to your assistant

> Use Midjourney Realism. A woman has just come out of the sea and her friend catches her laughing. Give me a vertical phone photo in natural beach shade. I care about the wet hair, fingers and believable teeth. Give me one complete prompt for V9 and a short checklist.

You can change the scene, time of day or viewpoint. Mention what matters most. The assistant should keep any advice outside the block you paste into Midjourney.

## 2. Copy just the prompt

Here is the exact prompt used for **Sea Air** in a V9 trial. [View the selected frame](../gallery/images/sea-air.jpg) or [compare all eight daylight examples](../gallery/README.md#available-light). You can copy this block now. Your assistant may phrase its own version differently.

```text
An unposed iPhone picture at the beach just after a swim. A striking 30-year-old Filipina woman with wet black hair laughs straight at her friend behind the camera, winding one stray lock behind her ear with her fingertips. A faded blue towel is wrapped snugly around her shoulders. Very close vertical frame, forehead touching the top edge, her hand and the fold of the towel just inside the picture. Bright coastal daylight in the shade of a sun umbrella, light bouncing off pale sand into her eyes. Water beads still cling to the fine hairs at her temple, tiny creases beside her eyes and slightly uneven teeth. A narrow strip of beach in the distance. Normal iPhone rear camera photo, everyday colour, everything nearby in focus. --ar 3:4 --v 9 --raw --s 30 --c 0 --hd
```

The first sentence sets the moment. The edges of the picture tell Midjourney how close the camera should feel. The shade and reflected light explain why the eyes stay bright. The camera name is a cue about appearance.

## 3. Set up the Create page

1. Sign in to [Midjourney Create](https://www.midjourney.com/imagine) and choose **Image**. Check your available plan and [generation time](https://docs.midjourney.com/hc/en-us/articles/32016412137741-GPU-Speed-Fast-Relax-Turbo) before submitting. HD and upscaling can use more time.
2. For this example clear optional attachments, styles, moodboards and personalization. Check for saved custom settings or suffixes. The example uses text alone.
3. Paste the full prompt into the **Imagine bar**, including the parameters at the end. Leave out the code fences, your request and the assistant’s notes.
4. Check the displayed version, ratio and resolution. Press **Enter** or the send icon once. Wait for the four candidates to finish. See the [official getting started guide](https://docs.midjourney.com/hc/en-us/articles/33329261836941-Getting-Started-Guide).

| Part of this prompt | Why it is there |
| --- | --- |
| `--ar 3:4` | Vertical framing. Reverse the numbers for a horizontal macro study. |
| `--v 9` | Requests the model used for this example. |
| `--raw` | Reduces automatic styling so the scene description has more influence. |
| `--s 30` | A low stylize setting used for this trial. Other subjects can benefit from a different value. |
| `--c 0` | Keeps the variety control low. Separate runs still differ. |
| `--hd` | Requests HD generation. For an SD experiment replace this flag with `--sd`. |

Use the [V9 control notes](../skills/midjourney-realism/references/controls.md) and the [version chart](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version) if Midjourney rejects a parameter.

## 4. Choose a frame

Start with the whole image. Does the smile feel like a reaction to a friend? Is there just enough beach to locate her? Then zoom in. Trace the fingers to the ear, check where wet hair touches the skin, and inspect the variation in the teeth. The chosen trial frame caught her looking slightly past the lens. It still conveyed the laugh.

If you like a frame, save the original. Open it and choose **Upscale (4K)** if you need a larger copy. Compare the enlarged version with the original before keeping it. Fine detail can change.

## 5. Ask for one revision

> Keep the same subject, gesture, light, ratio and V9 settings. The background is too blurred. Change only the background direction so the beach and waterline are easy to recognise. Return the complete revised prompt.

This is a new generation and can change the person or composition. For a specific correction to an existing image, tell the assistant that it is an edit and provide an image you have permission to use. Distinguish **Edit with prompt** from **Use for inspiration**. V9 image edits currently use the V8.2 Edit Model. See [references and edits](../skills/midjourney-realism/references/references-and-edits.md) and [Midjourney’s version guide](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version).

## Quick fixes

- **Skin looks polished or waxy.** Remove beauty-retouching language. Describe where light hits and where the skin is smoother.
- **Wrong crop.** Name what touches the top and bottom of the frame. Keep the requested ratio consistent with that view.
- **Confusing fingers.** Simplify the contact to one hand and one clear gesture. Inspect all four candidates before enlarging.
- **Unexpected styling.** Check active style and personalization controls, then try a lower stylize value with other choices held constant.
- **You want the same person back.** A seed alone cannot guarantee identity. Ask for a reference or edit workflow before proceeding.
