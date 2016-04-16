Elara is capable of tessellating source geometry into fine enough micro-polygons to approximate the smooth limit surface, or capture subtle details for displacement mapping. The approximation node is used to control the tessellation quality.

The node type name of approximation is "approx", it supports node parameters as below:

```
enum "method"
bool "view_dep"
scalar "sharp"
int "min_subdiv"
int "max_subdiv"
int "max_grid_size"
scalar "motion_factor"
int "u_subdiv"
int "v_subdiv"
scalar "edge_length"
```

The `method` parameter specifies the tessellation method to use, including the following modes:

```
"regular"
"length"
```

In `regular` mode, surface is tessellated regularly in its parametric space. In `length` mode, surface is recursively tessellated until edge length of each triangle is below a given threshold.

The `view_dep` parameter only works in `length` mode. When `view_dep` is on, the value of `edge_length` is in pixel unit. Surface will be tessellated until the projected edge length of each triangle on the screen is less than `edge_length` pixels. When `view_dep` is off, the value of `edge_length` is in world unit.

The valid range of `sharp` parameter is from 0 to 1. When `sharp` value is 0, the normals of displacement mapped surface are fully smoothed. When `sharp` value is 1, flat geometric normals are used for displacement mapped surface. When `sharp` value is between 0 and 1, the normals are linearly interpolated according to `sharp` value between smooth normal and geometric normal.

The `min_subdiv` parameter specifies the minimum tessellation level. The `max_subdiv` parameter specifies the maximum tessellation level. Typically, a tessellation step will tessellate one surface patch into 4 surface patches.

The `max_grid_size` parameter specifies the maximum number of triangles a tessellation can contain. For tessellating surfaces, Elara uses a split-and-dice algorithm which is very similar to [REYES](https://en.wikipedia.org/wiki/Reyes_rendering) algorithm. Elara recursively split geometric object into multiple tessellations, until the number of triangles in each tessellation is below `max_grid_size`. Usually, lower `max_grid_size` value results in more efficient parallelism for tessellation, but the ray tracing performance degrades. In contrast, higher `max_grid_size` value results in better ray tracing performance, but the parallelism of tessellation degrades.

The `motion_factor` parameter controls the tessellation quality when geometry is moving fast with motion blur. With motion blur, it’s usually unnecessary to tessellate geometric objects too fine. Either `motion_factor` is bigger, or object is moving faster, the tessellation quality will be coarser.

The `u_subdiv` and `v_subdiv` parameters only work in `regular` mode. They control how many segments each edge should be tessellated into along U and V parametric directions respectively.

The `edge_length` parameter only works in `length` mode. It controls the maximum edge length of each tessellated triangle.
