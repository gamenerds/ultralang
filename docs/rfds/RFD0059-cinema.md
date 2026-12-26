# RFD 0059 · Program the shot at the shutter time

## Decision

An Ultra scene has a fixed layout and a function of absolute time. [The program](../../pkg/UltraEngine/film/cinema/) owns the actor names, shapes, cut times, function reference and rig. The renderer owns the output pose. A separate pose per observer lets playback, a still, and analysis seek independently. A callback must treat its rig as immutable and write only the supplied pose. The current indirect call checks neither the callback signature nor purity. Only a trusted compiled script can register callbacks.

## Time

Use integer nanoseconds from the start of the source. Convert each frame boundary from its index, avoiding accumulated rounding. The edit operates at 30 Hz, the native movie writer at 30 or 60 Hz and [sound](../../pkg/UltraEngine/audio/foley/) at 48 kHz. The second picture in a 60 Hz pair has its own shutter center. A trimmed scene and each explicit cut bound the shutter to a half-open interval. Picture effects on the edit timeline still advance once per edit frame.

## Rendering and interchange

Direct preview and offline export share the same evaluator. Studio passes a bounded packet of poses to the native Metal viewport. The projection, point light, exposure and saturation fields extend the existing lens and depth of field. The portable scout projects actor centers on the CPU. It describes framing and motion, without accounting for geometry or occlusion.

Only saving materializes the script's tracks. Each range becomes a regular scene of up to 240 keys per actor, with [version 3 optics](../../pkg/UltraEngine/runtime/editor/document/). Camera holds prevent blending over a cut. An editor can inspect and change this data without executing the source. Samples between keys, fractional cut times and unquantized values require the original program. Earlier scenes keep their v1 or v2 encoding until extended optics are authored. Earlier Studio builds cannot read v3.

## Verification

[UltraUmbra](../../examples/ultraumbra/) uses a single event for shutter isolation, material, motion, lighting and foley. Tests cover shuffled seeks, nonfinite samples, motion at edit boundaries, nested program identity, failed bake recovery, v3 save and undo, and live viewport manipulation. Comparing the emitted buffers across targets checks the evaluator independently of the platform GPU.
