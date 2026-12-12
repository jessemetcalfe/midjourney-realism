---
name: midjourney-realism
description: Write, revise, and critique photographic Midjourney prompts using scene direction, version-aware controls, reference roles, and visual checks. Use for realistic portraits, products, interiors, environments, and cinematic stills, including prompts for authorized image edits. Produces prompts and review guidance; does not operate or automate Midjourney.
---

# Midjourney Realism

Write a usable photographic brief, then choose only the controls that serve it. The included recipes target V9. For a request for the newest/latest model, check the current official Version page; if live verification is unavailable, call V9 the last-verified model rather than asserting it is still current. This skill was researched on 11 December 2026; its examples are proposed starting points, not generation-tested presets.

## Establish the task

Distinguish a new image, an edit of a supplied image, and a critique of an existing result. Infer ordinary choices from the brief; ask only when missing information changes the intended image or required fidelity. Do not silently attach an earlier image or substitute another generator.

For new work, determine the subject and moment, capture style, framing, light, important materials, and delivery ratio. For edits, inspect the source if accessible and separate requested changes from protected features. If the image is unavailable, state that the edit is based on its description.

Keep fictional subjects and original settings in public examples. Use only references the user has rights to use. Do not turn a request for realism into a request to imitate a named creator or reproduce a recognizable third-party image.

## Direct the photograph

Describe the result in plain language, in a useful order:

1. **Subject and action:** who or what is present, what is happening, and essential spatial relationships.
2. **View:** shot size, viewpoint, subject distance, and visible surroundings. Lens language is an aesthetic cue, not calibrated optics or a real capture record.
3. **Light:** source position and apparent size, shadow softness, fill, and important background exposure. Several sources are valid when their effects agree.
4. **Materials and focus:** specify a few visible surface behaviours at the actual viewing distance and focal plane.
5. **Finish:** clean studio, ordinary candid, editorial, or cinematic, as requested. Grain, blur, wear, and high contrast are optional choices.

Start with the shortest description that preserves the important decisions. Add explicit relationships when needed; longer prompt support is not a reason to pad a simple scene. For new images describe the scene; for edits describe the requested change.

Read [photographic direction](references/photographic-direction.md) for diagnosis and material-specific choices. Do not use an obligatory pores/dirt/wrinkles pass. Clean products, smooth skin areas, and new clothes can be realistic. Never invent age, scars, damage, sweat, or makeup changes in a faithful edit.

## Choose controls and references

Read [controls](references/controls.md) before giving version-specific syntax. Use ASCII `--` flags after the descriptive text. A transparent starting suffix for a new photographic comparison is `--v 9 --raw --s 100 --c 0`, plus the requested aspect ratio. It is an experimental baseline, not an optimum.

Account settings matter. For a portable baseline, tell the user to check that optional Personalization, moodboards, Style References, and Attachments are unselected, with no extra custom suffix or experimental override active. Omitting their flags does not prove the interface has disabled them. Keep an explicitly requested profile or reference and record that dependency instead.

Use Raw as a candidate for closer photographic direction. If interpretation drifts, test one lower stylize value while holding other settings fixed. Test Thinking for a specific adherence problem; do not promise improved realism or correct counting. Choose resolution separately from descriptive words such as "8K."

Read [references and edits](references/references-and-edits.md) when images, identity, style consistency, or repairs are involved. A style reference, inspiration image, and edit input have different purposes. Prompt-only instructions cannot guarantee exact likeness, layout, lettering, or unchanged pixels.

## Iterate and review

Change one factor at a time: wording, Raw, stylize, Thinking, or a reference. Use matched seeds to reduce one source of variation, and more than one seed before making a general claim. A seed is not an identity lock.

Judge brief adherence and photographic believability separately. Review the whole image at its intended display size, then inspect the focal subject at native resolution:

- Subject count, actions, framing, identity if applicable, and required objects match the brief.
- Anatomy, grasp/contact, scale, occlusion, perspective, reflections, and light directions agree.
- Surfaces behave like their materials; detail follows focus and shot size instead of becoming uniform noise.
- Eyes, teeth, hair edges, fingers, seams, lettering, and small repeated objects remain plausible.
- Upscaling or editing has not introduced altered features or false detail. Return to an accepted source if a revision drifts.

Do not claim to have generated, inspected, or tested images that were not actually available. A beautiful selected example does not establish a reliable recipe. Preserve failures in any benchmark.

## Respond

Give the complete paste-ready prompt, including parameters, followed by a short note on settings/reference assumptions. For an edit, give the change instruction and the required attachment mode separately. Add one useful next comparison or the key unresolved issue when relevant. Use [examples](references/examples.md) as original illustrations, adapting the scene rather than adding every cue.

When only writing a prompt, say it is untested if performance is being discussed. When reviewing a supplied image, tie comments to visible evidence. Keep provider facts, community reports, and your own recommendations distinguishable.

This is a prompt-writing skill. It supplies no automation, scraper, unofficial API, or credential workflow. Generation remains a separate user action under the provider's current rules.
