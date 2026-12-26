# UltraUmbra

A five-second mechanical eclipse. The camera tracks the cold core, cuts on contact and pulls back while the iris opens. One `impact` value in [the film](main.ultra) drives the cut, light, movement and stereo impact. [The scene](scene.ultra) evaluates the whole mechanism at any time without playing the preceding frames. No asset downloads.

## Render it

Use the [Studio build environment](../../pkg/UltraStudio/README.md#rebuild-on-macos-arm64) on Apple silicon, with a fresh writable scratch folder in `work`. Run these commands from the repository root.

```sh
bin="$work/UltraUmbra"
movie="$work/Umbra.ufilm"
"$ULTRAC" build --native --deny-legacy-ptrs --strip --lib-dir lib examples/ultraumbra/main.ultra -o "$bin"
"$RUN_NATIVE" "$bin" "$movie" --params
"$RUN_NATIVE" "$bin" "$movie" --preview
"$RUN_NATIVE" "$bin" "$movie" --inspect 2.199999999s
"$RUN_NATIVE" "$bin" "$movie" --scout
"$RUN_NATIVE" "$bin" "$movie" --final --at 2.2s --png "$work/Contact.png"
"$RUN_NATIVE" "$bin" "$movie" --check --save --4k --final --fps 60 --shutter 180 --movie "$work/Umbra.mov"
```

The preview is read-only. Press Space to play or pause, drag the ruler to scrub, and press Esc to close. The first close pass deliberately crops the outer blades. Scout reports some centers outside the frame during this pass.

## Change the performance

```sh
"$RUN_NATIVE" "$bin" "$movie" --set finish silver --set blades 12 --set impact 1.65s --set rate 2.1 --final --fps 60 --movie "$work/Silver.mov"
```

Use `--set sound off` for a silent version. Overrides go before output options. Reuse the same binary. Each output needs a fresh path. To save a second edit, give its project a fresh directory for the relative scene and audio files.

Open `Umbra.ufilm` with `UltraStudio --film` to change the edit or `Sun.uestudio` with `UltraStudio --open` to adjust the baked [camera and object keys](../../pkg/UltraEngine/film/cinema/). Keep `Contact.pcm` beside them when sound is enabled. For precise motion between keys, render the Ultra program directly.
