Procedural object allows dynamic creation of sub-scenes at render time. This feature is usually desired in film production to render extremely complex scenes by assembling sub-scenes dynamically. Those sub-scenes invisible to any rays will not even be loaded into memory. A procedural object is defined by a bounding box and a geometry shader assigned on it. When the bounding box is hit by a ray, Elara will call the geometry shader to generate sub-scenes inside the bounding box. It’s allowed to recursively generate procedural objects in a geometry shader. The author of geometry shader should make sure the created sub-scene is inside the bounding box of the procedural object, otherwise the sub-scene will appear to be culled by the bounding box.

The node type name of procedural object is "proc", it supports node parameters as below:

```
bbox "box"
bbox "motion_box"
ref "geometry_shader"
bool "generate_volume"
```

The `box` is the bounding box of procedural object in object space. The `motion_box` is the bounding box on shutter close time for motion blur.

The `geometry_shader` is a C++ shader to be called when the procedural object is hit by a ray for the first time.

The `generate_volume` parameter is used to declare if a procedural object will generate volume objects. Since we cannot know what a procedural object will generate before actually running it, this parameter serves as a hint for the renderer to optimize ray-tracing of procedural objects which are presumed not to generate volumes. Its value is off by default, which significantly improves the performance of rendering procedural objects.
