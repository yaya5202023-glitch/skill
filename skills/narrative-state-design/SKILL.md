---
name: narrative-state-design
description: "Design and test branching game narrative state, inventory carryover, NPC resolution and replay unlocks. Use for chapter progression and multiple playthroughs."
---

# Narrative state design

Separate story facts from presentation and from save persistence. Write the conditions for each transition before adding events.

- Keep current inventory, unique NPC resolution IDs, chapter flags and persistent replay discoveries separate. A resolved NPC may remain in the world with a changed appearance.
- Make pickup and resolution idempotent. Repeating dialogue or reloading must not increment progress twice. Trigger a chapter change only once when its required distinct conditions are met.
- Distinguish optional ending clues from mandatory progression. Do not silently require an optional item for the normal route.
- Test with disposable saves: acquire an item in the previous chapter, enter the next, resolve one NPC, reload, then resolve the remaining unique NPCs. Check direct chapter launch and missing-item behavior.
- Treat an intentional visual distortion as narrative information, not broken UI. Keep the object recognizable. Report which routes actually ran and which remain design only.
