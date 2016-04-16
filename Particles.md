The particle object is useful for describing large amounts of particles efficiently using a very compact memory representation.

The node type name of particle object is "parti". It supports the parameters below:

```
enum "mode"
vector4[] "vertex_list"
scalar[] "aspect_list"
```

The `mode` decides which kind of particles to generate, it supports the following values:

```
"sphere"
"disc"
"quad"
```

The `vertex_list` is the position array of particles. Each vertex is a 4D vector (XYZW), by which the XYZ component describes the location of the vertex, and the W component describes the radius of the vertex.

The `aspect_list` is only used when the mode is quad. In this case, the width of a quad is (2 * radius), while the height of a quad is (2 * radius * aspect).
