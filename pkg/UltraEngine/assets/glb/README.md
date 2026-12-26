# Export a static mesh to GLB

Import `UltraEngine/assets/glb` and call `mesh_glb mesh name` to get a self-contained [binary glTF 2.0](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html#glb-file-format-specification) file in memory. Pass these bytes to a file writer or download them from a browser. The encoder runs in Ultra and performs no I/O.

```ultra
use UltraEngine/assets/glb
use UltraEngine/render/mesh/revolve

fn main () effects(io)
  if arg_count != 1; return 1; end
  m = mesh_create 1152 2304
  if !(mesh_torus m 0 0 0 850 24 96 12 0xc88e4a 0); return 2; end
  data = mesh_glb m "Brass ring"
  if data == 0; return 3; end
  status = file_write (arg 0) data
  bytes_free data
  return status
```

The returned bytes are independent of the mesh. Free them after use. The name must be 1 to 63 printable ASCII bytes. The encoder escapes quotes and backslashes. It returns zero for an invalid name, an empty mesh, invalid counts, out-of-range coordinates or colors, or a triangle with bad indices or zero area.

## Geometry and appearance

One scene contains a named node and mesh. Positions preserve the original XYZ coordinates, with Y up and one unit interpreted as one meter. Triangle order and winding are preserved. Winding defines the flat normal by the right-hand rule. The material is double-sided and nonmetallic. There are no textures, animation tracks or editor tags. Use the [native mesh codec](../mesh/) to preserve shared indices and face tags.

Each triangle expands to three independent corners. This preserves hard edges and adjacent faces with different colors. Unused vertices are omitted from the exported positions and bounds. Each face adds 96 bytes to the binary chunk.

| Byte offset | Attribute | Format |
| --- | --- | --- |
| 0 | `POSITION` | Three float32 coordinates |
| 12 | `NORMAL` | Three float32 components of the unit face normal |
| 24 | `COLOR_0` | Four normalized unsigned 16-bit components, with sRGB converted to linear RGB and opaque alpha |
