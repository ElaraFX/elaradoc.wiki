A sky light can be used to simulate direct illumination from a spherical environment. It’s often used in rendering outdoor scenes. Elara uses an importance sampling technique for efficient rendering of direct illumination from sky light. When sky light is not used, and an HDR image is used in global environment shader to illuminate the scene, the diffuse and glossy reflections can be very noisy. So in general it’s a better idea to connect the environment shader to a sky light, and use the sky light to illuminate the diffuse and glossy surfaces. In this way, noises will be reduced significantly.

The node type name of sky light is "skylight", it supports node parameters as below:

```
ref "sky_color_map"
int "resolution"
scalar "max_dist"
bool "hemi"
```

The `sky_color_map` parameter accepts a reference to an OSL shader group. The OSL shader group should contains environment shaders. Elara will pre-sample the environment at a resolution specified by users. Elara shoots rays for many spherical directions, and calls the environment shader with these rays.

The `resolution` parameter specifies the resolution used in pre-sampling the environment. If your environment is a texture with very high resolution, you may need to increase this value to capture enough details in the original texture.

The `max_dist` parameter specifies the maximum distance to trace for shadow rays of sky light. Since usually only objects near the shading point can cause significant occlusions, this distance does not need to be big. Using smaller value for max_dist can improve the rendering performance, while decreasing the shadowing accuracy.

When the `hemi` parameter is on, the sky will only have the upper hemisphere.
