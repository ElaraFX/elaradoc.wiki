A quad light is a rectangle which illuminates on specified sides. The origin is at (0, 0, 0) in light space. The illuminating direction is (0, 0, -1) in light space.

The node type name of quad light is “quadlight”, it supports node parameters as below:

```
bool “both_sides”
scalar “width”
scalar “height”
```

The both_sides parameter controls which sides of the light should be illuminating. When the value is on, both sides of the quad will be illuminating. When the value is off, only the side along the light direction will be illuminating.

The width parameter is the width of rectangle in light space.

The height parameter is the height of rectangle in light space.
