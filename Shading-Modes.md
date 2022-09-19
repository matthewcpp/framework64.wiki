A material's shading mode determines how a mesh will be drawn by the renderer.

### Asset Preparation

During export, the system will determine a default shading mode to use based on a primitive's attributes and material.
This value can be overridden by assigning the `shadingMode` custom attribute to the material.  The value specified in the custom property field should contain a value from the `Name` field below.

![image](https://user-images.githubusercontent.com/2367648/190394633-15febb61-b3b2-4766-8f78-d59ea864191a.png)  

Note: When exporting from blender, ensure that "Custom Properties" is selected from the Include menu.  
![image](https://user-images.githubusercontent.com/2367648/190395584-3eb63411-39a3-4715-8701-103610e24fe7.png)  

### Runtime

A material's shading mode can be changed at runtime by using the `fw64_material_set_shading_mode` function.

### Built in Shading Modes

| Name| Code Define |Description |
| ----------- | ----------- | ----------- |
| VertexColor| FW64_SHADING_MODE_VERTEX_COLOR | No lighting calculations performed. Color = VertexColor * Material Color|
| VertexColorTextured| FW64_SHADING_MODE_VERTEX_COLOR_TEXTURED| No lighting calculations performed. Color = Vertex Color * Texture Color|
|Gouraud| FW64_SHADING_MODE_GOURAUD| Color = Lighting calculations performed. Color = Shade value * Material Color|
|GouraudTextured| FW64_SHADING_MODE_GOURAUD_TEXTURED | Lighting calculations performed. Color = Sade Value * Texture Color|
| UnlitTextured| FW64_SHADING_MODE_UNLIT_TEXTURED| No lighting calculations performed. Color = Texture Color * Material Color|
