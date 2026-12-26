# Direct a camera

Set the camera on a scene before you record a performance. [UltraRelay](../../../../../examples/ultrarelay/scene.ultra) uses six keys and two cuts. An uninterrupted actor performance can span the whole edit.

```ultra
use UltraEngine/runtime/editor/shot

test orbit_and_cut
  d = document_create
  assert_eq (document_add d STUDIO_CRYSTAL) 0
  assert document_begin d
  assert document_camera_key d 0 (-512) 200 410 100 385 2400 TRACK_EASE
  assert document_camera_key d 50 512 150 250 100 230 1300 TRACK_HOLD
  assert document_camera_key d 60 2048 70 320 100 0 (-1) TRACK_HOLD
  assert document_commit d
  assert document_seek d 60
  c = shot_camera
  c.move = 1
  c.lens = 1
  c.shutter = 180
  n = SHOT_WORDS*OPTIC_SLICES
  samples = ptr_cast(i32,buf_alloc (n*4))
  assert_eq (shot_write c d 3840 2160 samples n) OPTIC_SLICES
  assert_eq samples[4] (2048*OPTIC_UNIT)
end
```

## Place a key

`document_camera_key d frame yaw pitch distance aim focus aperture curve` inserts or replaces a key. `document_camera_remove d frame` removes it. Group edits in a transaction to undo them together. Frames are zero-based at 30 Hz.

| Parameter | Meaning |
| --- | --- |
| yaw, pitch | Angles in 4096 units per turn. Yaw can span several turns (−32768 to 32767). Pitch stays within ±1000. |
| distance, aim | The camera orbits (0, aim, 0). Distance is 1–50000, aim is ±50000. |
| focus | Focal distance 1–50000. Zero uses the lens preset. |
| aperture | Radius in thousandths, 0–32000. Zero gives a pinhole. Use −1 for the lens preset. |
| curve | The outgoing interval uses `TRACK_LINEAR`, `TRACK_EASE` or `TRACK_HOLD`. Hold cuts at the next key. |

The first and last poses hold outside the keyed interval. A switch to or from an automatic lens value happens at the key. Angles interpolate through the authored values, so a turn from 4000 through zero to 100 uses 4196 as the final yaw.

## Sample a shot

Use a nonzero lens and `c.move = 1` to follow scene keys. A scene without keys follows the built-in lens move. Use 2 for a forced preset and 0 for a manual viewpoint. Positive `c.focus` and nonnegative `c.aperture` override keyed values. In the native film renderer, final quality integrates depth of field and shutter motion.

Each shutter sample has its own fractional pose. On a hard cut the shutter stays on the same side of the cut as the center of the exposure. Camera time follows scene time, including a film clip's trim. Saving a film retains camera keys on its embedded scene. Editing actors or clipping a shot leaves the camera track untouched.

## Review a cut in Studio

Build [UltraRelay](../../../../../examples/ultrarelay/) and [UltraStudio](../../../../UltraStudio/) first. With both executables in the current directory, export either side of the reverse cut.

```sh
mkdir camera-review
./UltraRelay camera-review/Relay.ufilm --set record 1 --check --save
./UltraStudio --open camera-review/Relay.uestudio --camera-keys --4k --frame 68 --png camera-review/Before.png --frame 69 --png camera-review/After.png
```

The scene opens on Camera Keys. The mint marks above the tracks show the camera keys. Scrub to frame 69 to see the reverse angle. Orbit or zoom to switch to Manual from that pose. Cycle the camera selector to return to the authored shot. Camera selection leaves the saved keys intact.
