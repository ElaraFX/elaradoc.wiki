A portal light is very similar to quad light. It also has a rectangle shape, but it outputs radiance sampled by calling an environment shader. It’s usually used in rendering interior scenes to simulate illumination from outdoors passing through a window. In such scenes, using portal light can concentrate rays to the window area, resulting in much less noise than placing a sky light outside the window. The origin is at (0, 0, 0) in light space. The illuminating direction is (0, 0, -1) in light space.

The node type name of portal light is "portallight", it supports node parameters as below:

```
ref "map"
scalar "width"
scalar "height"
int "resolution"
bool "flip"
```

The `map` parameter accepts a reference to an OSL shader group. The OSL shader group should contains environment shaders. Elara will pre-sample the environment at a resolution specified by users. Elara shoots rays for many spherical directions, and calls the environment shader with these rays.

The `width` parameter is the width of rectangle in light space.

The `height` parameter is the height of rectangle in light space.

The `resolution` parameter specifies the resolution used in pre-sampling the environment. If your environment is a texture with very high resolution, you may need to increase this value to capture enough details in the original texture.

The `flip` parameter controls which side of the light should be illuminating. When the value is off, only the side along the light direction will be illuminating. When the value is on, only the side opposite to the light direction will be illuminating.
