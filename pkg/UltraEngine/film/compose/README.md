# Reuse a cut

Build a complete shot or sequence on its own local clock. Append it to another script with `film_sequence parent child repeats`. Every occurrence gets editable picture, title, caption and sound cues in the parent. Source trims, fades and gain stay the same.

```ultra
use UltraEngine/film

fn signal () -> FilmScript effects(alloc)
  shot = film_script "Signal"
  film_clip shot "#grid" 0 12
  film_clip shot "#orbit" 0 18
  film_title shot "RECEIVING" 8 14 0 480 48 FILM_MONO 0xffb452
  film_fade shot 3 4
  return shot

test two_signals
  cut = film_script "Arrival"
  assert film_clip cut "#black" 0 15
  assert film_sequence cut (signal) 2
  assert_eq cut.cursor 75
  assert film_caption cut "A second pulse." 40 20
  edit = film_resolve cut
  assert_ne edit 0
  assert_eq edit.frames 75
end
```

The two titles start at frames 23 and 53. Each crosses the cut inside its own signal. The parent's caption crosses the boundary between signals at frame 45. Place any sound or text that extends past the child’s last picture in the parent.

Repeats use the same project-relative assets. Embedded scenes are copied into the parent once per path. Two scripts can share the exact same path and scene bytes. Give different takes distinct filenames. Paths that differ only in ASCII case, or that would replace external footage with an embedded scene, conflict.

One call can append 1 to 256 occurrences. The [film limits](../README.md#compose-a-timeline) apply to the flattened edit. An invalid append returns zero and records the first error in `parent.error` without advancing its playhead or changing its cues and scenes. An independent child remains available for other edits.
