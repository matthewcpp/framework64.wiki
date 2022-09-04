Levels are loaded as GLTF files with a specific structure.  This instructs the pipeline how to process the level file.

A level is a collection of individual scenes or "chunks" of static data that may be loaded and unloaded individually.  These chunks are defined by the scene's object hierarchy.  Naturally a level must contain at least one chunk.

### Simple level example

This text will reference a simple level built in blender to illustrate basic features of the level pipeline.  
![image](https://user-images.githubusercontent.com/2367648/188315555-5d618110-174b-4a62-bf32-bbee04e3b9a4.png)

### Setup in Blender

The level itself is represented by the root GLTF node and does not serve any particular purpose.  Every child of the root node is treated as an individual scene and will result in a separate asset.

Consider the following hierarchy:  
![image](https://user-images.githubusercontent.com/2367648/188314351-ebd070b9-c7fc-4b95-99c0-7712c3e532ca.png)

The processing of this level would result in 4 individual scenes:
- Atrium
- Firewall
- Hallway
- LavaPit

### Individual Scene Definition

Each individual scene is defined by a collection of "category" nodes describing its contents which must be named in a particular way.
Note for the category name, the node only needs to *begin with* the specified text.  For example: `Scene` and `Scene.001` will both be treated the same.  This is get around the limitation of nodes not being able to share the same name. 

| Category name| Description| Required|
| --- | ----------- | --|
| Scene| Contains all nodes which represent objects in the world.| Yes |
| Colliders| Contains custom collision meshes| No|

Consider an expanded view of the hierarchy above:  
![image](https://user-images.githubusercontent.com/2367648/188315063-45e04593-ca18-44f1-bc3e-7e6686c8c82f.png)

In examining the image we can see that each chunk contains a *Scene* node and some contain optional collider nodes.

### Scene Nodes

All children of a Scene Node will be represented as `fw64Nodes` with their transform setup when the level is loaded into the game engine.  Nodes with mesh data will automatically have their mesh property set.

Consider the scene nodes of the Lava Pit:  
![image](https://user-images.githubusercontent.com/2367648/188316187-f2c1ba5c-b27f-4b0e-9030-f3f056118e08.png)
![image](https://user-images.githubusercontent.com/2367648/188316547-536c14c4-ab03-4277-b3b3-51bc7bea751e.png)



