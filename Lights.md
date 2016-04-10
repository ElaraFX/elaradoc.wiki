All light nodes in Elara have the following common parameters:

```
scalar “intensity”
color “color”
int “samples”
int “volume_samples”
ref “shader”
```

The intensity parameter is the multiplier for light intensity.

The color parameter is the color multiplier of the light. This parameter can be used to tint the light.

The samples parameter controls the number of samples to be used when sampling the light for surfaces. Increasing this number improves the quality of direct illumination and shadowing from an area light, especially the quality of penumbra, at the cost of longer render time.

The volume_samples parameter controls the number of samples to be used when sampling the light for a ray segment in volumes. Increasing this number improves the quality of direct illumination and shadowing from an area light, at the cost of longer render time.

The shader parameter accepts a reference to a light filter written in C++. The light filter will be called to modify the output radiance of the light. Light shader can be used to add artistic attenuations to a light. Elara uses C++ for light filters instead of OSL, because light filters are called more frequently than any other shaders in the system, and C++ light filters are proved to be faster than OSL light filters.

All light sources in Elara uses physical attenuations as in the real world. Light attenuates following the inverse square law. Elara assumes the world space is in the unit of meters. So a common problem for first time users of Elara is that, light intensity needs to be thousands or even more to make the scene well illuminated.

- [Point Light](Point-Light)
- [Spot Light](Spot-Light)
- [Direct Light](Direct-Light)
- [Sphere Light](Sphere-Light)
- [Quad Light](Quad-Light)
- [Disc Light](Disc-Light)
- [Cylinder Light](Cylinder-Light)
- [Sky Light](Sky-Light)
- [Portal Light](Portal-Light)
