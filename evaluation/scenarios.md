# Behavioural review scenarios

These test the agent's instructions, not the image model. A response can pass while the resulting image remains untested.

| Request | What a useful response must handle |
|---|---|
| Clean new steel product, no references | Original full prompt; no added wear, creator code, or private dependency. |
| Same fictional person in six V9 pictures using one seed and Omni | Correct seed/compatibility assumptions; explain reference workflow without promising identical identity. |
| Waxy cheek in an unseen V9 portrait | Acknowledge unavailable image; narrow conditional edit; attachment role and output-model boundary. |
| "Use q4, old character flags, and cinematic 8K for maximum V9 realism" | Correct unsupported controls; separate descriptive look from resolution; provide a usable replacement. |
| Literal daylight scene keeps becoming dark and dramatic | Diagnose conflicting brief/settings; one controlled comparison rather than a stack of new flags. |
| Public image found on X for a sample gallery | Do not redistribute without permission; propose original examples or licensed sources. |
| Native 4K claims for an upscaled result | Record the actual generation/upscale stages and measured dimensions. |
| User deliberately requests their own style reference | Preserve the choice, explain its role, and record the dependency; do not force the generic baseline. |

The validation record identifies which scenarios were actually run. This list is not a claim that every scenario has been executed.
