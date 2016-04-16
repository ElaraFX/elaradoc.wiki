A disc light is a disc which illuminates on specified sides. The origin is at (0, 0, 0) in light space. The illuminating direction is (0, 0, -1) in light space.

The node type name of disc light is "disclight", it supports node parameters as below:

```
bool "both_sides"
scalar "radius"
```

The `both_sides` parameter controls which sides of the light should be illuminating. When the value is on, both sides of the disc will be illuminating. When the value is off, only the side along the light direction will be illuminating.

The `radius` parameter is the radius of disc in light space.
