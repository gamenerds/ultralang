# RFD 0057 · Direct the camera inside a shot

## Decision

Put a sparse, ordered [camera track](../../pkg/UltraEngine/runtime/editor/shot/) on the scene. A shot keeps its original timing when a film trims, repeats or moves it. [Live takes](RFD0056-performances.md) preserve the camera when baking object motion. Camera authoring uses Ultra. Studio follows the keys when opening the project and lets the editor switch to a manual or preset viewpoint without changing the shot.

## File and history

Scenes without keys continue to use version 1 of the project format. Version 2 appends the key count and one eight-word row per key to the object records. Each row stores a frame number, orbit angles, distance, target height, focus distance, aperture and outgoing interpolation. Count, ordering, ranges and exact length are checked before replacement. The same encoder backs undo and redo. Removing the final key restores a version 1 file. Earlier builds can only open version 1.

## Time and optics

Sample at 1/256 frame resolution. Hold outside the track and interpolate unwrapped angles, so an author can spin through multiple turns. A hold interval cuts at the next key. During a cut, a shutter slice that would see the other camera uses the center-time pose. Keep default focus and aperture values discrete. Explicit positive focus or nonnegative aperture on the output camera takes precedence over the track.

At 30 fps, [UltraRelay](../../examples/ultrarelay/) changes views at frames 69 and 119. The camera controls an orbit around the world Y axis with adjustable height. Free-flight translation, roll, variable field of view and direct key editing in the graphical timeline remain separate work.
