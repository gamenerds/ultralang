# Foley on the film clock

Schedule impacts and moving air at the same nanosecond timestamps as a
performance. Each event has its own seed. Sampling a sound late, jumping
back to its attack and rendering the whole track give the same samples.

```ultra
use UltraEngine/audio/foley
use UltraEngine/animation/time
use UltraEngine/film

// Call with a film containing 60 picture frames. Run in the film directory.
fn door_closes (film:FilmScript) effects(io)
  t = foley_track 60
  latch = cine_frame_ns 23 30
  guard foley_air t (latch-cine_ms 380) (cine_ms 420) 840.0 0.28 (-0.2) 19
  guard foley_impact t latch (cine_ms 210) 125.0 0.65 (-0.4) 20
  pcm = foley_pcm t
  if (file_write "Door.pcm" pcm) < 0; return 0; end
  return film_sound film "Door.pcm" 0 0 60 1000
```

## Schedule a sound

`foley_track frames` accepts 1–5,400 picture frames at 30 fps. It returns
zero for invalid lengths. Append at most 256 cues, in any order, with
`foley_impact t at_ns duration_ns hz gain pan seed` or
`foley_air t at_ns duration_ns hz gain pan seed`. Each call returns one
on success. A rejected call returns zero and leaves the track unchanged.

| Parameter | Meaning |
| --- | --- |
| `at_ns` | Nonnegative nanoseconds from the start of the track. The first sample must fall inside the track. |
| `duration_ns` | Positive duration up to 180 seconds. The rounded interval must cover at least one sample. |
| `hz` | 1.0–12000.0. The initial frequency of an impact or the rate of the air noise's main fluctuations. |
| `gain` | 0.0–1.0 linear amplitude, before panning. |
| `pan` | Equal-power pan from −1.0 on the left through 0.0 in the center to 1.0 on the right. |
| `seed` | Any signed 64-bit integer. Change it to vary the contact transient or air texture. |

An impact has a short noisy attack and a falling, damped resonance. Air
blends two rates of smooth noise under a swell. The noise depends only on
the seed and the position in that cue. Absolute start and end times each
round to the nearest 48 kHz sample, with ties rounded up. The end is
exclusive. A sound extending past the track is cut without speeding up.

## Read or export

`foley_sample t pair channel` returns a signed 16-bit sample as an integer.
Pairs start at zero. Choose channel 0 for left or 1 for right. Out-of-range
reads give silence.

`foley_pcm t` returns a fresh byte buffer, or zero for a null track. Each
picture frame occupies 6,400 bytes, with 1,600 stereo pairs in signed
16-bit little-endian order, left first. Write the buffer directly to a
`.pcm` file for [film_sound](../../film/) or pass it to the
[film mixer](../mix/). The buffer has no file header. Overlapping cues
sum before rounding and saturating, so leave headroom for loud contacts.
