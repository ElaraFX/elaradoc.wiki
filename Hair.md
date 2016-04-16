Elara supports direct rendering of curve primitives without tessellation. This allows rendering massive amount of hair curves with very efficient usage of physical memory.

The node type name of hair object is "hair", it supports node parameters as below:

```
enum "basis"
enum "mode"
vector[] "vertex_list"
index[] "hair_list"
```

The `basis` parameter supports the following values:

```
"linear"
"quadratic"
"cubic"
"catmull-rom"
```

When `basis` is `linear`, each curve segment is a straight line containing 2 vertices. When `basis` is `quadratic`, each curve segment is a quadratic Bezier curve containing 3 vertices. When `basis` is `cubic`, each curve segment is a cubic Bezier curve containing 4 vertices. When basis is `catmull-rom`, the whole curve is a [Catmull-Rom spline](https://en.wikipedia.org/wiki/Centripetal_Catmull%E2%80%93Rom_spline).

> **Note** By definition, for Catmull-Rom splines, it's required to replicate the first vertex and the last vertex.

The `mode` parameter supports the following values:

```
"ribbon"
"thick"
```

Elara always automatically computes normals for hair, so it’s useless to attach a shading normal array for hair object. The `ribbon` mode renders hair into a flat primitive which always faces the incident ray. The `thick` mode renders hair into a generalized cylinder primitive with varying normals. It’s often harder to anti-alias hairs in `thick` mode than in `ribbon` mode because of the varying normals.

The `vertex_list` is the position array of curve vertices. Each vertex is a 4D vector (XYZW), by which the XYZ component describes the location of the vertex, and the W component describes the radius of the vertex. Note that currently `vertex_list` is the only parameter of hair object which supports motion blur. Users can supply motion keys to other array parameters, but these motion data will be ignored.

The `hair_list` describes all hair curves. Its data layout looks like:

```
hair1_offset
hair1_num_segs
hair2_offset
hair2_num_segs
hair3_offset
hair3_num_segs
...
```

Each 2 indices represent a curve, `offset` is the index of the first vertex in `vertex_list`, `num_segs` is the number of curve segments in this curve.

When the `basis` is `catmull-rom`, and we want to create a curve of 4 points `A`, `B`, `C`, `D` respectively. We should actually use the following data layout for `vertex_list`:

```
A
A # replicate the first vertex
B
C
D
D # replicate the last vertex
```

If the index of the first `A` is `i`, then the data layout in 'hair_list' for this curve needs to be:

```
i
5 # computed by the number of points plus one: 4 + 1
```

Elara allows attaching any number of primitive variables to hair object. When the storage class is constant, the entire hair object only has one data element. When the storage class is uniform, each hair curve has a unique data element. In this case, the array length of this primitive variable must be equal to the number of hair curves in this hair object. When the storage class is varying, each curve vertex has a unique data element. In this case, the array length of this primitive variable must be equal to the number of vertices in this hair object. Note that for hair, face-varying is the same as varying.
