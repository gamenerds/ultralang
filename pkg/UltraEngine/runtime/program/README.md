# Program a scene

Author one scene, perform it repeatedly and keep the takes independent. See [UltraRelay](../../../../examples/ultrarelay/) for a complete game and film.

```ultra
use UltraEngine/runtime/program

test light_on_impact
  d = document_create
  lamp = document_add d STUDIO_CRYSTAL
  p = scene_program d 90 1
  b = behavior_create 2 0 2
  assert behavior_on b 0 7 1
  assert behavior_after b 1 12 0
  role = program_role p b
  assert program_key p role 1 lamp CHANNEL_GLOW 0 255 TRACK_EASE
  assert program_key p role 1 lamp CHANNEL_GLOW 11 0 TRACK_HOLD
  assert program_trigger p 30 7 1
  t = program_play p 32
  assert take_seek t 30
  assert_eq (document_object t.doc lamp).glow 255
  assert take_seek t 41
  assert_eq (document_object t.doc lamp).glow 0
end
```

## Author

`scene_program document frames cue_capacity` snapshots up to 32 objects for 1–240 frames. Register up to 32 [roles](../behavior/) with `program_role`. It returns a zero-based index or −1. The first `program_play` seals the shared rules and curves.

`program_trigger` sends one pulse. `program_repeat` sends one every frame for a given length. [Channels](../../animation/events/) carry a signed 64-bit payload. Each frame runs timers first, then scripted cues, then recorded inputs. Within each group declaration order breaks ties. Every role receives the event.

`program_key` takes a role, state, object slot, property, local frame, value and interpolation. One role owns each property across all its states. A state without a curve samples the original pose at the current scene frame. Use hold, linear or ease interpolation. Translation accepts ±4096, rotation −32768 through 32767 in 4096 units per turn, size and minor radius 1–1024, and red, green, blue, metal and glow 0–255.

## Perform and edit

- `program_play p input_capacity` evaluates frame zero. Each capacity is 1–4096. Read `t.doc` to render. Keep edits on a separate document.
- `take_input t channel payload` appends at the current frame and immediately refreshes the pose. Ignored inputs are preserved. Existing future events survive an earlier insertion.
- `take_seek t frame` reconstructs state on rewind. `take_reset t` discards inputs. Both leave authored cues intact.
- `take_write t` returns owned bytes. `take_read t data` checks the whole recording before replacing history. Use the same program and settings for an exact performance. Version 1 records the duration, cursor and inputs only. See [the format](record.ultra).
- `take_bake t` creates an editable document. Bound objects receive one key per frame. Untouched objects keep their sparse keys. `film_take script name t trim length` inserts that scene into a [film](../../film/). Use a unique relative .uestudio filename per performance.

A failed action returns zero. After changing the source make a new program and reload a compatible take. A destructive change to the working document invalidates playback.
