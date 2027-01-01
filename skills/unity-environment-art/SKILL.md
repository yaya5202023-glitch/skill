---
name: unity-environment-art
description: "Plan and verify Unity environment art passes for realistic atmospheric spaces, lighting and material coherence. Use for scene art iteration rather than gameplay mechanics."
---

# Unity environment art pass

Preserve the working scene and choose one repeatable route before changing a whole level. Separate architecture, materials, lighting and UI so failures can be isolated.

1. Check spatial logic first: doors connect to plausible rooms, windows belong to exterior walls, repeated corridors have controlled variation. An infinite route need not loop to its starting point.
2. Set darkness with local sources rather than a global bright fill. Keep silhouettes and navigation readable. For storm scenes, use brief exterior flashes with plausible glass response, not a permanent bright wash.
3. Distinguish concrete, wood and glass by roughness, normals and sound as appropriate. Avoid uniformly glossy floors and copied dressing.
4. Compare a dark section, a lit doorway and a lightning flash with HUD disabled. Then test the same route with UI enabled at common aspect ratios.
5. Profile the actual target build if effects are expensive. Record scene, settings, screenshots and unverified assumptions; propagate only the approved pass.
