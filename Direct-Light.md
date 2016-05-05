A direct light simulates an infinitely far away light source. In this case, all incoming directions of radiance is the same. However, the direct light in Elara did have an origin. All light rays start from a plane which contains the origin, and the normal of the plane is the light direction. The origin is at (0, 0, 0) in light space. The illuminating direction is (0, 0, -1) in light space.

The node type name of direct light is "directlight", it supports node parameters as below:

```
scalar "deltacone"
scalar "spread"
enum "face"
scalar "hardness"
```

The `deltacone` parameter is the delta of maximum illuminating radius and hotspot radius in light space.

The `spread` parameter is the maximum illuminating radius in light space.

The `face` parameter supports the following values:

```
"front"
"back"
"both"
```

When the value is `front`, the light only illuminates the side along the light direction. When the value is `back`, the light only illuminates the other side opposite to the light direction. When the value is `both`, both sides will be illuminated.

The `hardness` parameter is used to simulate natural sun. It’s the cosine of the half angle of the cone sustained by the sun disk. Smaller value generates softer shadows. The default value is 1, which generates hard shadows.

Given the distance from sun to earth is 149,597,870 km, and the radius of sun is 695,500 km, one can use the code below to compute hardness for natural sun:

```
double sun_size_scale = 1.0;
double sun_size = 695500.0 * sun_size_scale;
double sun_dist = 149597870.0;
double hardness = cos(asin(sun_size / (sun_dist + sun_size)));
```

When the `sun_size_scale` is set to 1, the `hardness` is 0.999989.