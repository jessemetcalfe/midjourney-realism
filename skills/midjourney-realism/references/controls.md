# Controls and compatibility

Verified from official documentation on 11 December 2026. Prefer the current version-specific release and compatibility page over an older generic tutorial. Recheck if the requested model or interface differs. The general photographic workflow remains useful offline, but changed controls must not be described as freshly verified.

## V9 boundaries

[Version documentation](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version) identifies V9 as the default from 9 December 2026. It supports Raw, stylize, chaos, seeds, style references, inspiration images, personalization, moodboards, HD, and Thinking. It does not support Quality, Omni Reference/Omni Weight, text multi-prompts, or Turbo. Do not append `--q`, `--oref`, `--ow`, `--cref`, `--cw`, `--turbo`, or text `::` weights to a V9 recipe. Character Reference is an older workflow replaced by the [Edit Model](https://docs.midjourney.com/hc/en-us/articles/48495453462797-Edit-Model).

Use `--v 9` to make the intended generator explicit. Niji is a separate model family; do not substitute it for photographic V9 work without a reason.

## Working controls

| Control | Documented function | Practical use, not a proven optimum |
|---|---|---|
| `--raw` | Reduces automatic aesthetic interpretation; simple prompts can become more photo-like. [Raw](https://docs.midjourney.com/hc/en-us/articles/32634113811853-Raw) | Compare against Standard; it does not make every image realistic. |
| `--s N` | Stylize range 0–1000, default 100. Lower is more literal; higher allows more artistic interpretation. [Stylize](https://docs.midjourney.com/hc/en-us/articles/32196176868109-Stylize) | Start at 100; compare 50 or 0 if an unwanted look dominates. No universal best value is established. |
| `--c N` | Chaos/Variety range 0–100, default 0. [Chaos](https://docs.midjourney.com/hc/en-us/articles/32099348346765-Chaos-Variety) | Keep 0 during comparisons; increase deliberately for exploration. |
| `--seed N` | Integer 0–4294967295; controls initial noise. [Seeds](https://docs.midjourney.com/hc/en-us/articles/32604356340877-Seeds) | Record it for comparisons. Changed prompts, settings, models, and service updates can change results. |
| `--ar W:H` | Sets proportions using whole numbers, not output pixel dimensions. [Aspect ratio](https://docs.midjourney.com/hc/en-us/articles/31894244298125-Aspect-Ratio) | Match the composition and delivery format. Do not append decimals. |
| `--thinking` | V9 can use Thinking during generation. [V9 release](https://www.midjourney.com/updates/version-9) | Try it when a specific relationship or framing request is repeatedly missed. Measure the actual result. |
| `--hd` / `--sd` | Native higher/standard resolution; the V9 release confirms HD support. [Parameters](https://docs.midjourney.com/hc/en-us/articles/32859204029709-Parameter-List), [release](https://www.midjourney.com/updates/version-9) | Choose explicitly for comparisons. Words like "high resolution" do not select the mode. |
| `--no item1, item2` | Requests exclusions. Moderation reads each word independently. [No](https://docs.midjourney.com/hc/en-us/articles/32173351982093-No) | Use a short list of unwanted elements. Avoid multiword phrases that can exclude wanted things, such as "extra fingers" or "modern clothing." Describe wanted anatomy/clothing positively. |

The V9 page lists a maximum ratio of 14:1, or 4:1 for HD. Prefer ordinary photographic ratios unless the task needs an extreme format. The new 4K upscale replaces the older Subtle/Creative pair. Inspect the saved file for actual dimensions; do not assume every ratio has a 4096-pixel long edge. [Version](https://docs.midjourney.com/hc/en-us/articles/32199405667853-Version)

Put text first and parameters last, separated with normal spaces. Use `--`, not an em dash copied from a social post. Avoid punctuation after numeric parameter values. Comma-separated exclusions are a documented exception. [Parameter syntax](https://docs.midjourney.com/hc/en-us/articles/32859204029709-Parameter-List)

## Text and settings

Enclose intended lettering in double quotes and describe its placement. Inspect every character rather than assuming text improvements guarantee correct labels. [Text generation](https://docs.midjourney.com/hc/en-us/articles/32502277092109-Text-Generation)

Profile selection, moodboards, and style settings can persist in the interface. Record what was active. Stylize also changes personalization/moodboard influence, so a stylize comparison with a profile is not a pure base-model comparison. [Personalization](https://docs.midjourney.com/hc/en-us/articles/32433330574221-Personalization), [Moodboards](https://docs.midjourney.com/hc/en-us/articles/39193335040013-Moodboards)

Thinking, resolution, upscaling, and speed modes can affect usage. Check current displayed usage and the [GPU-time documentation](https://docs.midjourney.com/hc/en-us/articles/32016412137741-GPU-Speed-Fast-Relax-Turbo) before running batches. Do not import V8.2 Thinking-rerun costs as a guaranteed V9 price.

## Known documentation transition

The generic [Upscalers](https://docs.midjourney.com/hc/en-us/articles/32804058614669-Upscalers) page still describes V8.2 and its older choices. The [Quality](https://docs.midjourney.com/hc/en-us/articles/32176522101773-Quality) page explains V7 values. Neither overrides V9 compatibility. Generic seed guidance is cautious even though the V9 chart advertises high repeatability; this skill promises neither pixel identity nor cross-version repeatability.
