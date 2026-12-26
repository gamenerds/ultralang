# Cinema time

Use signed `i64` nanoseconds for edit points, shutter samples and animation keys.
All helpers are pure. Each frame and beat is measured from zero, so seeking
directly to a shot gives the same time as playing from the beginning.

```ultra
use UltraEngine/animation/time

// Follow a cubic arc for four beats, sampling the same side of each cut.
fn camera_height (frame, sample) -> f64 effects(pure)
  center = cine_frame_ns frame 24
  stop = cine_beat_ns 4 120
  t = cine_shutter_ns center 24 180 sample 8 0 stop
  u = cine_ease (cine_ramp t 0 stop)
  return cine_bezier 1.0 4.0 4.0 1.5 u
```

## Time and exposure

- `cine_ms n` converts integer milliseconds to nanoseconds. `cine_seconds ns`
  gives the elapsed seconds as an `f64`.
- `cine_frame_ns frame fps` and `cine_beat_ns beat bpm` take integer indices,
  including negative indices for preroll. Times round to the nearest
  nanosecond, with ties away from zero. Conversions saturate at the signed
  64-bit limits. Rates outside 1–240 fps or below 1 bpm return zero.
- `cine_frame_at ns fps` finds the frame containing `ns`. The rounded
  boundary belongs to the new frame. At 24 fps, 41,666,666 ns is in frame
  zero and 41,666,667 ns starts frame one.
- `cine_shutter_ns center_ns fps degrees index count start_ns end_ns`
  divides a centered exposure into 1–64 equal slices and samples the
  midpoint of slice `index`, counting from zero. A 360° shutter spans one
  frame. Zero degrees, one sample, or invalid settings use the center.
  Samples clamp to `[start_ns, end_ns)`. Empty intervals return `start_ns`.

## Animation

`cine_ramp ns start_ns end_ns` gives a clamped linear fraction. An empty
or reversed interval steps from zero to one at the start. `cine_ease u`
applies smoothstep with zero velocity at both ends.

`cine_mix a b u` interpolates linearly. `cine_bezier a b c d u` evaluates
one coordinate along a cubic Bézier curve with endpoints `a` and `d` and
control values `b` and `c`. Both allow extrapolation. Use the same `u` for
each coordinate of a path. `cine_sin radians` and `cine_cos radians` take
angles in radians. All curve values and angles are `f64`.
