# Write a scene as a function of time

[UltraUmbra](../../../../examples/ultraumbra/) uses one event to change the camera, reveal a mechanism and trigger a sound. A scene can also be as small as a single orbit.

```ultra
use UltraStudio/director

fn orbit (rig, f:CineFrame) effects(write)
  ball = f.parts[0]
  ball.x = 56.0*cine_cos (3.141592653589793*f.t)
  ball.z = 56.0*cine_sin (3.141592653589793*f.t)
  ball.y = 72.0
  ball.size = 28.0
  ball.rgb = 0xe98e32
  ball.metal = 0.8
  c = f.lens
  if !(cine_look_at c 0.0 115.0 (-245.0) ball.x ball.y ball.z); return 0; end
  c.focal_mm = cine_mix 35.0 52.0 (cine_ease f.u)
  c.aperture = 1.8
  return 1

fn main () effects(io,state,trap)
  film = film_script "Orbit"
  d = director film
  p = cine_program "Orbit" (cine_ms 2000) (fn_ref orbit) 0
  cine_actor p "Bead" STUDIO_SPHERE
  film_cinema film "Bead.uestudio" p 0 60
  return director_run d
```

## Sample in any order

1. Declare a program with a positive duration up to 180 seconds, a trusted Ultra function reference and its rig. The callback takes the rig and a `CineFrame` and returns 1 on success. Match the signature yourself. The indirect call cannot enforce the signature or that your rig stays immutable.
2. Register 1 to 32 named actors with `cine_actor`. It returns a zero-based slot or −1 on error. Use the seven [Studio shapes](../../runtime/editor/document/model.ultra). Declare up to 256 strictly increasing interior cut times with `cine_cut`. The first frame allocation or film binding freezes this layout.
3. Allocate one `f = cine_frame p` per observer. Call `cine_sample p ns f` for an instant in `[0, p.duration_ns)`. Each evaluation resets all poses, lens and light. Read `f.time_ns`, `f.duration_ns`, seconds `f.t` and normalized progress `f.u`. Write only the poses, lens and light. Treat the slot layout, time, and all shared inputs as read-only. Avoid an incremental clock, shared random sequence, simulation state or I/O inside the callback.
4. Use [time helpers](../../animation/time/) for ramps, easing, Bézier paths and shutters. Compute one event time and reuse it in [foley](../../audio/foley/). A failed callback or an invalid value rejects the sample. Never consume a failed buffer.

## What the camera sees

The camera looks along +Z at zero yaw and pitch. Y is up. Use `cine_look_at` with eye and target coordinates to set the orbit and focus. Looking nearly straight up or down is rejected. Set roll, focus and aperture after aiming. Positions use scene units and all Euler angles use radians.

| Record | Fields and limits |
| --- | --- |
| `f.parts[i]` | XYZ within ±4096, yaw, pitch and roll within ±50.26, size and minor radius 1–1024, RGB 0x000000–0xffffff, metal and glow 0–1 |
| `f.lens` | XYZ target within ±4096, yaw and roll within ±50.26, pitch within ±1.534, distance 1–50000, focal length 5–300 mm on a 24 mm high sensor |
| Focus and grade | Focus 0–50000, aperture radius 0–32 scene units, exposure −8 to +8 stops, saturation 0–3 |
| `f.light` | XYZ within ±4096 and linear RGB intensities 0–16. Black disables the extra point light. |

`cine_scout p first frames` measures actor centers at 1920 × 1080 on the edit clock. The [director](../../../UltraStudio/director/) reports signed margins, centers behind the camera and peak travel between frames, excluding cuts. This helps catch framing errors. It cannot detect occlusion or guarantee that a whole object fits.

## Render and hand off

`film_cinema film path p first frames` places a range of 1–240 complete 30 Hz source frames in the edit. Use unique relative scene paths, chain ranges for longer scenes and reuse a sequence with `film_sequence`. Film duration is capped at 5400 edit frames. Preview and export sample the code directly. Final motion blur evaluates 16 subframes on the same side of each explicit cut. A zero shutter freezes time.

`--save` bakes the program into editable scene keys at 30 Hz and stores the film and staged audio. The native editor opens those data files without running your callback. Scene units and angles are quantized, cuts land on edit frames and in-between motion uses interpolation. Keep your Ultra source and settings for an exact re-render of the original performance. Use the saved files to make a new edit.
