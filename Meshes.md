Meshes are static geometry that can be rendered in 3D.  They are converted from glTF files.  Note that currently only glTF separate files are supported.

When specifying meshes in the asset manifest the following properties are supported:
Property | Required | Description
-------|----------|------------
src | yes | path to glTF file to convert.

An example of converting a mesh:
```json
{
    "src": "blue_cube/blue_cube.gltf"
},
```