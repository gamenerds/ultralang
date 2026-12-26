# RFD 0056 · Play a scene and edit the performance

## Decision

Connect the [game clock](../../pkg/UltraEngine/animation/events/), [actor rules](../../pkg/UltraEngine/runtime/behavior/) and [film writer](RFD0048-film-scripting.md) with a [scene program](../../pkg/UltraEngine/runtime/program/). Authors write Ultra. The native window supplies input. The editor opens ordinary keyframes, without running a game or loading executable project code.

## Three representations

1. A program owns a serialized starting scene, roles, timed events and per-state property tracks. The first performance seals the program. Multiple actors can share rules while retaining separate clocks. Every property on a part has at most one writer. Unclaimed properties continue to follow the original animation.
2. A take owns its actor instances and a bounded input log. Use it to play, record and seek. On each integer frame advance timers, deliver cues in declaration order, then deliver player inputs in insertion order. Sample property curves on the local state clock. Rewinding rebuilds actor state from the beginning and samples only the requested pose. This makes early edits deterministic and preserves later presses. A deadline wins a tie with an input.
3. A bake samples every bound object at every frame into a new scene, restores the take cursor and retains sparse keys elsewhere. A cut can reuse complete child edits. Append validates capacity and path ownership before copying cues and embedded stages. The result is a flat, independently editable timeline. Editing a child later leaves earlier exports unchanged.

[UltraRelay](../../examples/ultrarelay/) exercises this path. Its tests reopen the baked scene and compare every object across all 192 frames in a scrambled order. For geometry alone [mesh export](../../pkg/UltraEngine/assets/glb/) writes a static GLB with flat normals and vertex colors.

## Limits and next work

A scene holds 32 objects for up to 240 frames at 30 Hz. Split longer films into shots. Treat the take's working document as read-only. Store the Ultra source and parameter values alongside a .utake for reproducible replay. The recording checks duration and structure but cannot detect changed rules. A baked scene is the durable motion snapshot.

This first implementation targets short deterministic performances. Longer gameplay needs indexed cue dispatch and checkpoints. The next authoring problems are inspecting live actor state in the editor, controlling camera and lens curves per take, and preserving animated hierarchies, rigs and materials for interchange. Static GLB and baked object motion cover different parts of that pipeline.
