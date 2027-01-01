---
name: game-ui-art
description: "Design and implement restrained game UI from a visual master, including HUD, inventory, dialogue and transitions. Use when game interfaces feel like web pages."
---

# Game UI art

Separate visual master, reusable components and runtime behavior. The UI must communicate the primary action even before text is read.

- Establish hierarchy with scale, spacing and contrast before adding decoration. Use a consistent palette, sparse borders and stable anchors. Keep HUD lighter than modal menus.
- Rebuild flat reference elements as independent layers: panel, icons, labels, live values and transition overlay. Crops with baked backgrounds are reference only.
- Test inventory, dialogue, pause and critical status over both dark and bright gameplay. Check 16:9 and 16:10 and use safe areas.
- For a fog transition, expand opacity to cover the swap, change the interface, then dissipate. Ordinary pickups need no full-screen transition. Clear raycast blocking and restore input on completion or cancellation.
- Keep state and text dynamic. Test fast open/close, keyboard focus and pause restoration. Do not claim a static mockup is an integrated interface.
