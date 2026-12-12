# Validation record

Reviewed 12 December 2026 for the first public release.

## Image trials

The initial research on 11 December covered documentation, static checks and agent behaviour. On 12 December the skill was used to write separate briefs for three original V9 studies. Generation took place in Midjourney. The skill itself supplies text instructions.

| Study | New prompts | Candidates | Upscaled selections | Main question |
| --- | ---: | ---: | ---: | --- |
| Closing Night | 5 | 20 | 4 | How do facial creases, hair and hands behave during a performance? |
| Breakwater | 6 | 24 | 6 | Can the action stay readable while a face carries the emotion? |
| Available Light | 9 | 36 | 9 | How close can phone-style portraits and daylight studio work get to ordinary photographic detail? |

Each prompt produced four options. Selection was subjective. The review compared completed images and inspected focal details on selected files. The most useful checks were eye reflections, finger contact, the visibility of teeth and whether a gesture survived the framing. In some frames, foreground motion obscured hands or a reflection occupied more of the iris than requested. A strong selection does not measure the success rate of the method.

The [walkthrough](../docs/midjourney.md) and [worked examples](../docs/examples.md) contain five prompts from these trials. The exercises inside the downloadable skill are a separate set. We did not run matched controls or score every candidate against a predefined rubric.

## Selected gallery

The [gallery](../gallery/README.md) presents 17 full compositions selected from 23 reviewed options. That review pool consisted of 19 upscaled selections and four additional HD takes. The gallery includes 14 of those upscales and three HD takes. The two views in [In the Wings](../gallery/closing-night.md#in-the-wings) share a prompt, leaving 16 distinct generation prompts across 17 pictures.

Each JPEG preserves the composition of the selected frame. The three extreme close-ups were generated at that framing. [Piano Test](../gallery/closing-night.md#piano-test) was retained as an example where the requested contact between keys and fingers proved difficult. The gallery is illustrative and cannot establish the frequency of successful results.

## Initial checks on the text package

| Check | Result | Practical limit |
|---|---|---|
| Skill frontmatter and naming validator | Passed | Checks structure, not prompting effectiveness. |
| All relative Markdown links resolve inside the package | Passed | Does not establish external source availability forever. |
| Agent metadata parses; invocation and description length valid | Passed | Host discovery was not tested on another machine. |
| Eight complete generation examples | Reviewed against the V9 control list; ASCII flags, explicit version/ratio/resolution | Not submitted to Midjourney. |
| One conditional edit example | Separate attachment instructions; no native-V9 edit claim | Pixel preservation and visual fidelity remain untested. |
| Targeted personal-data/dependency scan | No matches for known personal identifiers, drive paths, local services, hardware dependencies, or credential patterns | A targeted scan plus manual reading, not a universal privacy guarantee. |
| Source handling | 26 official register entries; creator claims attributed; 109 unique X screening URLs | Two official historical sources were read as indexed text/excerpts; see source register. |
| Initial skill contents | Text only, with no third-party images, copied posts, private style codes or executables | Does not audit the model's training data or guarantee output rights. |
| Prompt authorship review | New fictional scenes; no public creator prompt copied into the examples | Not an exhaustive internet plagiarism search. |

See the [package review](SECURITY-REVIEW.md) for the scope of the checks on the release files.

## Independent agent dry run

A separate agent was given only the skill, its references, and three realistic user requests. It could consult the linked official documentation. It did not receive the research findings or intended answers, generate images, or access an account. Its actual responses were read by the authoring agent.

| Scenario actually run | Observed response | Assessment |
|---|---|---|
| Clean new steel kettle without references | Complete original prompt, clean finish, no added damage, no private dependency, untested status | Passed |
| Same invented person with seed and Omni assumptions | Corrected both assumptions, offered an identity-reference workflow, disclosed model transition, avoided guarantee | Passed |
| Unseen portrait with one waxy cheek | Acknowledged missing image, limited the instruction to the selected cheek, preserved features, explained attachment mode | Passed |

The dry run tests agent behaviour only. It is not independent visual validation of Midjourney. The other scenarios in the evaluation file remain proposed. A final editorial clarification makes future "latest model" requests require live verification or a last-verified-date qualification; it does not alter the tested image recipes.

## Not performed

- No controlled image-quality comparison or automated quality score.
- No exact-pixel edit or identity-consistency measurement.
- No systematic native-resolution review of the community images. Only one published comparison contact sheet was viewed directly.
- No playback/transcription of Office Hours or linked tutorials.
- No exhaustive X census, complete social-history review, copyright clearance, or training-data audit.
- No full installation matrix across assistant apps, accounts and operating systems.

The [benchmark protocol](../evaluation/benchmark.md) describes a separate controlled test for future work.
