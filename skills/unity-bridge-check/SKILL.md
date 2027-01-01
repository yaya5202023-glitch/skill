---
name: unity-bridge-check
description: "Verify a Unity editor bridge and safely resume an existing local project. Use when connecting through MCP or another editor integration, before modifying a live project."
---

# Unity bridge verification

A reachable endpoint does not prove the intended editor or project is active. Start with read-only checks.

1. Identify the active editor version, project root, loaded scene and unsaved changes. Compare with the requested project. If disconnected, report the specific endpoint or editor state rather than assuming a sync occurred.
2. Preserve the baseline and avoid concurrent scene edits. Use a disposable scene or branch for experiments. Do not overwrite user changes.
3. Apply the requested change in small coherent batches. Check editor compilation and console errors after each batch; save only intended assets.
4. Validate the relevant interaction in Play mode and, when requested, a target build. Check input restoration and save/load where the change touches state.
5. Report actual paths, build results and remaining untested behavior. If the bridge drops, inspect state before retrying a write; avoid duplicate imports or destructive resets.
