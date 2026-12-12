# Midjourney V9 realism research

Research date: **11 December 2026**. Provider release date: 9 December 2026. This is an early release snapshot, not a mature consensus.

## Scope and evidence standard

The work combined direct X browsing, official documentation, the company's launch announcement and X profile, and an audit of general realism principles for portability. It screened **109 unique non-ad search-result posts**, then expanded selected method posts and their relevant replies. The [coverage CSV](x-search-coverage.csv) records that search sample; the [source register](SOURCES.md) distinguishes direct reading, preview-only leads, and the limited image inspection.

This is not every post on X. Search is ranked, personalized, dynamic, and incomplete; long posts were often truncated in results. Searches included English methods and realism terms, Japanese/Chinese/Korean terms, and a dedicated Korean-language query. The sample is disproportionately English and launch-day content. Likes and views were not treated as evidence of effectiveness. Ads, unrelated roundups, and simple enthusiasm were excluded from method conclusions, although non-ad weak leads remain in the coverage count.

For technical controls, official current documentation outranks creator reports. A creator's own test is primary evidence for what they report, not proof of general behaviour. The repository labels its photographic advice as heuristics. No generation was performed in this research session.

## Findings for realistic prompting

### 1. Use a concrete capture brief

The strongest transferable approach is to specify the subject's action and position, camera viewpoint, illumination, material response, and focal plane. The official [Prompt Basics](https://docs.midjourney.com/hc/en-us/articles/32023408776205-Prompt-Basics) encourages clear descriptions and explicit important details. Community film and portrait examples also combine such choices, but do not isolate which words caused the result.

The public skill therefore teaches scene direction and creates new examples. It does not reproduce a successful creator's wording, sell their aesthetic as a secret formula, or depend on their profile. Specific appearance beats an indiscriminate list of "realism" adjectives as a working hypothesis, not as a measured V9 law.

### 2. Raw is a supported candidate, not a guarantee

Midjourney says [Raw](https://docs.midjourney.com/hc/en-us/articles/32634113811853-Raw) reduces its automatic creative interpretation and can make simple prompts more photographic. That supports trying it for a literal brief. It does not establish that Raw always beats Standard, or that every subject needs stylize zero.

Several showcase posts use relatively high stylize or combined styles. Their results do not justify a universal numerical recipe because subject, profiles, prompts, seeds, and selection vary. The skill starts comparisons transparently and changes one factor at a time.

### 3. Thinking needs a specific test objective

The [V9 launch announcement](https://www.midjourney.com/updates/version-9) presents Thinking for challenging work. One [creator's disclosed 48-image comparison](https://x.com/leexqxx/status/2131072796700836126), with [settings, prompts, and a contact sheet](https://x.com/leexqxx/status/2131073070165266840), reports better depiction of a physical poster and a daylight background, but small changes in counting and label placement.

The contact sheet was viewed in X's image viewer. The visible broad background/framing differences are consistent with the report. Individual letter accuracy, all object counts, original files, metadata, and the author's scoring were **not** independently verified. Raw was off in that experiment, so it does not answer whether Raw could achieve the same gain. The sample has two prompts and three seeds; it is useful evidence for a hypothesis, not a general benchmark.

Resulting recommendation: test Thinking when a particular scene requirement fails. Keep its benefit, added usage, and counting accuracy as separate questions.

### 4. Reference role is a major source of mistakes

The updated [Inspiration Images](https://docs.midjourney.com/hc/en-us/articles/32040250122381-Inspiration-Images) article clarifies that attachments default to editing. Users seeking broad composition influence must choose inspiration deliberately. [Style Reference](https://docs.midjourney.com/hc/en-us/articles/32180011136653-Style-Reference) is aesthetic guidance, not an identity guarantee.

The release says older profiles, moodboards, and style codes are compatible; a [creator's early thread](https://x.com/TheoMediaAI/status/2130763647597359326) nevertheless reports style-reference breakage. Compatibility and identical appearance are different claims. Neither old codes nor unnamed account defaults belong in a portable baseline.

### 5. Editing and upscaling need their own acceptance checks

The current [Version page](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version) makes clear that edits of V9 images output V8.2. This affects continuity claims and the provenance recorded for final assets. Users should review a revision against the accepted source before assessing its added texture.

A [TischEins post](https://x.com/tisch_eins/status/2130767780869743098) usefully proposes comparing full framing and native-scale details, including fabric, hair, and lettering. Its proposed tests are advice, not completed controlled trials. The skill adopts the review principle and writes its own test scenes.

Higher resolution is not proof of recovered true detail. Realistic new pores, stitches, or letters can still be inventions. The package does not promise exact likeness, pixel preservation, or label accuracy from a prompt.

### 6. Realism is not mandatory damage or macro texture

Some shared portrait recipes stack blemishes, scars, pores, and fine hair. A [Michael Rabone example](https://x.com/michaelrabone/status/2130920459017322748) also introduces a recognizable fictional character in its reply. This is a useful illustration of why attractive public examples should not simply be copied into a generic skill.

The repository keeps the general concept of material-specific detail but avoids that character, the recipe, and indiscriminate imperfection cues. It preserves clean finishes and apparent age. This is a fidelity and usability decision, not a controlled claim that imperfections always reduce realism.

## Claims deliberately not promoted

| Claim or shortcut | Decision |
|---|---|
| One universal stylize/Raw/Thinking combination is best | Unsupported; provide comparisons instead. |
| A shared seed guarantees the same person | Rejected by the scope of seed control; use appropriate reference workflows and inspect fidelity. |
| V9 image edits remain native V9 | Contradicted by current version documentation. |
| Older Quality or Omni flags can be pasted into V9 | Excluded by the version compatibility matrix. |
| A camera brand or aperture string guarantees optical simulation | Not established; treat it as descriptive conditioning. |
| A 4K upscale proves native 4K capture or real recovered detail | Not established; record generation and upscale separately. |
| All non-square 4K exports have a 4096-pixel long edge | Not established. A community report gives different dimensions; inspect actual exports. |
| Exact 4,000-character limit, fixed generation speed, or all-user free credits | Inconsistent/unconfirmed in the reviewed primary material; omitted. |
| More permissive moderation or a larger training dataset | Unsubstantiated creator assertions; not used. |
| A public post licenses its images or prompt pack for redistribution | Not assumed. Cite, summarize, and author new examples. |
| An improved image proves superiority over competing models | Selected examples cannot establish a general ranking. |

## Documentation conflicts resolved

- The generic Upscalers and parts of Modifying Your Creations still describe older Subtle/Creative controls. Use the V9-specific compatibility/release guidance for V9; do not erase their relevance to older workflows.
- Prompt Basics favours concise prompts, while V9 supports longer descriptions. These are compatible: include meaningful constraints without padding.
- The version chart advertises very high seed repeatability; Seeds still warns about changes across sessions and settings. Preserve the narrower claim: seeds support comparisons, not universal identity or pixel guarantees.
- Personalization pages contain version-specific legacy sections. Do not generalize old global-profile behaviour or style-reference-version defaults to V9.
- The billing page's Thinking-rerun row is labelled V8.2. It does not establish V9 Thinking cost.

## Public-package audit

The draft is a fresh, standalone Midjourney prompting skill. General photographic and preservation principles were retained; vendor-specific production workflows, personal asset references, local infrastructure, host instructions, and third-party cue collections were excluded. No private skill files or source images are shipped.

All eight new-generation examples are original fictional scenes. No private profile IDs, specific creator style codes, hardware requirements, local paths, credentials, automated generation tools, or external skill dependencies are needed. Research citations identify public sources only.

The [Terms](https://docs.midjourney.com/hc/en-us/articles/32083055291277-Terms-of-Service) require necessary rights in inputs and make output rights subject to applicable law and third-party rights. The [Community Guidelines](https://docs.midjourney.com/hc/en-us/articles/32013696484109-Community-Guidelines) prohibit unauthorized reposting and unauthorized service automation. These inform the package's conservative source handling and prompt-only scope. This is a provenance review of the package, not a legal opinion or certification of the model's training data.

## Remaining validation

Run the [manual benchmark](../evaluation/benchmark.md) before claiming effective settings. Record all outputs rather than only winners, distinguish visual fidelity from aesthetic preference, and retain the model/version and settings for each run. The current [validation record](VALIDATION.md) describes static and behavioural checks separately from image testing.
