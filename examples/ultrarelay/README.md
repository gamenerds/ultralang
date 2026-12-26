# UltraRelay

A six-second timing game becomes an editable eight-second film. Watch the suspended crystal. Click or press Space as it swells and turns bright cyan. Catch three pulses to open the relay. The rings light up in order. Miss one and the crystal burns out. Press R to restart or Esc to cancel.

Build on an Apple silicon Mac from the repository root with Ultra on PATH.

```sh
export ULTRA_LIB_PATH="$PWD/lib"
ultra build examples/ultrarelay -o UltraRelay
./UltraRelay
```

## Film a performance

```sh
mkdir live
./UltraRelay live/Relay.ufilm --set play 1 --set record 1 --check --save
./UltraRelay live/Review.ufilm --set replay 1 --4k --final --movie live/Review.mov
```

Open `live/Relay.ufilm` in [UltraStudio](../../pkg/UltraStudio/) to edit the cut. Open `live/Relay.uestudio` to edit the motion. Keep both in the same folder. `Relay.utake` contains the original input events. Replay reads it next to the requested project path. To make a variation, replay with a different timing window or edit [the scene](scene.ultra) and rebuild. Choose fresh output paths.

## Direct a shot without playing

```sh
mkdir cut
./UltraRelay cut/Relay.ufilm --set pulses 3 --set delay 10 --set record 1 --check --save --4k --final --frame 164 --png cut/Online.png --movie cut/Relay.mov
```

| Setting | Default | Meaning |
| --- | --- | --- |
| `window` | 21 | Frames allowed per pulse, 8–28. The deadline itself counts as a miss. |
| `play` | 0 | Set to 1 for live input. Running without arguments plays once and writes nothing. |
| `record` | 0 | Set to 1 to save a fresh Relay.utake alongside the project. |
| `replay` | 0 | Set to 1 to read Relay.utake. Omit play and record. |
| `pulses` | 3 | Automatic presses, 0–3. |
| `delay` | 10 | Automatic reaction time in frames, 0–35. |

[Scene rules](scene.ultra) and [the performance recorder](../../pkg/UltraEngine/runtime/program/) run in portable Ultra. [The director](main.ultra) uses the native Metal host to play and render. Six [camera keys](../../pkg/UltraEngine/runtime/editor/shot/) direct a push into the core, a reverse angle at frame 69 and a pullback from frame 119. The 192-frame shot and 48-frame end card run at 30 fps. The film is silent.
