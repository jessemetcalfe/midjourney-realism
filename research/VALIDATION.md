# Validation record

Reviewed 12 December 2026. Version 0.2.0 changes how people install the skill. The original image trials and photographic reference guides are unchanged.

## App packages

All variants start from the [portable skill](../skills/midjourney-realism/SKILL.md). The four reference guides are identical across the downloads. In the two self-contained formats they follow the instructions in the same document. App-specific additions concern how to return the prompt, where the host finds the files or what appears in its interface.

| Download | Layout and app behaviour | Verification |
| --- | --- | --- |
| Claude | One enclosing skill folder with four reference files. The prompt gets its own copyable block. | Checked ZIP structure and references. |
| Claude Code | Project folder under `.claude/skills/`. The `argument-hint` field gives a brief cue in command completion. | Parsed frontmatter and checked command folder. |
| Codex | Original skill under `.agents/skills/` with `agents/openai.yaml`. | Codex CLI 0.177.1 reported exactly one enabled project skill with the expected UI name and no parser errors in an isolated repository. |
| ChatGPT | One skill folder with a self-contained `SKILL.md` and license. The four file links become section references. | Checked the inline guides and metadata. Uploader availability and accepted formats depend on the workspace. |
| Gemini app | `SKILL.md` at ZIP root, four Markdown references and `LICENSE.md`. The instructions return a text prompt. | Checked root layout, filenames and size. |
| Antigravity | Project under `.agents/skills/`. The prompt is delivered in chat without workspace edits. | Checked layout and references. An isolated CLI session required authentication before discovery could be verified. |
| Gemini CLI | Project under `.gemini/skills/` with guidance for a clean terminal copy. | Checked layout and references. |
| Plain text | The ChatGPT body and four guides with the license appended. | Checked that all guide text is present and no local reference links remain. |
| Portable | Seven original text files under `midjourney-realism/`. | Byte-for-byte match to the v0.1.0 download. |

Each ZIP was extracted in a separate test directory. The checks covered filenames, paths, frontmatter, reference content, archive integrity and checksums. Native discovery in Codex is distinct from a live model run. We did not upload the packages to hosted accounts or conduct a cross-model quality comparison. See [installation instructions and provider documentation](../docs/install.md).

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
