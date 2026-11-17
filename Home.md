# mesh2gltf documentation

mesh2gltf converts large OBJ and VRML meshes to glTF. Installation and the complete command reference are in the [README](https://github.com/Holusion/mesh2gltf#readme).

## Conversion

[Conversion](Conversion) describes what is preserved, converted or omitted:

- [Supported formats and geometry](Geometry-and-format-support)
- [Georeferenced coordinates](Georeferenced-coordinates)
- [Image formats and texture handling](Images)
- [Material approximations](Materials)
- [Canonical glTF profile](Canonical-glTF-profile): the exact shape of every output

## How it works

[How it works](How-it-works) explains the implementation and its resource use:

- [Disk-backed conversion](Disk-backed-conversion): the streaming pipeline, heap, memory mapping and workspace requirements.
- [Resource usage comparison](Resource-usage-comparison): practical conversion tradeoffs against obj2gltf and Blender.
- [Development](Development): checks, glTF validation, memory measurements and wiki editing.

The wiki has its own [Git repository](https://github.com/Holusion/mesh2gltf.wiki.git); its sources are maintained separately from the main repository.
