# Timed events

A track can cue a burst on one frame and drive a light on every frame of an exposure. Share the track between players. Each player owns its clock and the hits from its most recent operation. Ultra code decides what each channel and payload mean.

```ultra
use UltraEngine/animation/events

test flash_across_cut
  t = events_create 60 2
  event_trigger t 30 1 12
  event_repeat t 30 3 2 240
  p = events_player t 4

  events_seek p 28
  assert events_step p 5
  assert_eq p.count 4
  particles = 0
  exposure = 0
  for i in 0..p.count
    hit = event_get p i
    if hit.channel == 1; particles += hit.payload; end
    if hit.channel == 2; exposure += hit.payload; end
  end
  assert_eq particles 12
  assert_eq exposure 720

  assert events_sample p 31
  assert_eq p.count 1
  assert events_seek p 30
  assert_eq p.count 0
end
```

## Write a track

- `events_create duration capacity` reserves space for that many cues. Duration is a positive frame count. Frames start at zero and end just before duration.
- `event_trigger track frame channel payload` adds one occurrence. `event_repeat track first length channel payload` adds one cue covering `length` consecutive frames from `first`. Length must be positive. Split a range that crosses the loop boundary into two cues.
- Channel is any nonnegative integer. Payload is a signed 64-bit value. Add cues in any order. Simultaneous hits keep declaration order in both directions. Two separately declared cues can carry the same values.
- `events_player track capacity` reserves a queue for that many hits. Both capacities range from 1 through 65,536. A constructor returns zero on invalid input. The player starts silently at frame zero. Later additions to the track are visible on the next sample or step. Finish edits before sharing a track across threads.

## Drive playback

| Operation | Result |
| --- | --- |
| `events_seek p frame` | Move silently and clear the queue. |
| `events_sample p frame` | Move and collect just this frame, including frame zero. Useful when baking a shot. |
| `events_step p delta` | Move by a signed distance and collect every crossed frame in travel order. Exclude the departure frame and include the arrival frame. Zero clears the queue. |
| `event_get p index` | Read a hit with `frame`, `channel` and `payload`. Returns zero outside `0..p.count`. |

The position wraps in both directions. `p.wraps` counts signed loop crossings for the last step. Seek and sample reset it to zero. A step can visit the same frame on successive laps. To dispatch the opening frame once, sample zero before stepping. To keep scrubbing free of side effects, pair a silent seek with [sequence_seek](../sequence/).

Writing a cue, sampling, stepping and seeking return one on success and zero on failure. If the queue would overflow, the previous cursor, loop count and hits stay intact. Retry with more space or consume smaller steps. Copy any hit values needed after the next successful operation because the player reuses its storage. Playback allocates no memory. It intersects cue ranges with each crossed span and skips gaps without visiting every empty frame.
