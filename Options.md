The options node controls the global rendering options.

The node type name of options is "options", it supports node parameters as below:

```
int "min_samples"
int "max_samples"
bool "progressive"
int "bucket_size"
enum "filter"
scalar "filter_size"
ref "approx"
scalar "max_displace"
bool "motion"
int "diffuse_samples"
int "sss_samples"
int "volume_indirect_samples"
int "diffuse_depth"
int "sum_depth"
bool "shadow"
bool "caustic"
scalar "bias"
scalar "step_size"
bool "lens"
bool "volume"
bool "geometry"
bool "displace"
bool "imager"
bool "texture"
ref "dicing_camera"
bool "use_clamp"
scalar "clamp_value"
scalar "light_cutoff"
enum "engine"
enum "accel_mode"
scalar "GI_cache_density"
int "GI_cache_passes"
scalar "GI_cache_radius"
int "GI_cache_points"
bool "GI_cache_preview"
enum "GI_cache_mode"
bool "GI_cache_no_leak"
scalar "GI_cache_light_cutoff"
scalar "display_gamma"
scalar "texture_gamma"
scalar "shader_gamma"
scalar "light_gamma"
int "random_lights"
bool "exposure"
scalar "exposure_value"
scalar "exposure_highlight"
scalar "exposure_shadow"
scalar "exposure_saturation"
scalar "exposure_whitepoint"
```

The `min_samples` parameter controls the initial sampling density, while the `max_samples` parameter controls the final sampling density. When sample value N is less than 0, Elara uses 1 sample for each (2^(-N))^2 pixels. When N is 0, Elara uses 1 sample per pixel. When N is larger than 0, Elara will computes the maximum M which satisifies M*M <= N, then it uses M*M samples per pixel.

The `progressive` parameter is used to toggle progressive rendering. When progressive rendering is enabled, Elara will compute the image with multiple passes. Each pass will update the entire image and improve the image quality progressively. Elara will use an initial sampling density specified by `min_samples` to for the first pass, and keep on refining the image quality until the sampling density reached the value specified by `max_samples`. Using progressive rendering, users can preview the entire image instantly without waiting the final rendering to complete. When progressive rendering is disabled, Elara renders the final image with a single pass in a quality specified by `max_samples`.

The `bucket_size` parameter specifies the side length of a bucket in pixel unit. During rendering, Elara will split the entire image into multiple buckets, which can be computed on parallel. Since two adjacent buckets can be computed on parallel, and image filtering kernel can cross the bucket boundary, the overlapped pixels may be repeatedly computed. So in general, bigger bucket size can result in less duplicated samples, but the load balance of parallelism can be worse. In contrast, smaller bucket size results in more duplicated samples, but the load balance can be better.

The `filter` parameter specifies the type of image reconstruction filter, which supports:

```
"box"
"triangle"
"catmull-rom"
"gaussian"
"sinc"
```

The `filter_size` parameter specifies the width of filtering kernel in pixel unit.

The `approx` parameter should reference an approximation node, which will be used as the global approximation setting. Instances can override this global approximation setting by specifying their own approximation nodes.

The `max_displace` parameter is the global maximum distance for displacement mapping. Instances can override this distance. When not overridden, the maximum offset of a displacement mapped vertex will be limited within this distance in object space. It’s generally a good idea to keep this value as small as possible to improve the rendering performance.

The `motion` parameter is used to toggle motion blur globally.

The `diffuse_samples` parameter specifies the number of samples to be used for sampling difuse and glossy reflections globally. Increasing this number improves the quality of diffuse and glossy reflections, at the cost of longer render time. Though this parameter also controls the sampling of glossy reflections, it’s still called `diffuse_samples` for historical reason.

The `sss_samples` parameter specifies the number of samples to be used for sampling sub-surface scattering effects globally. Increasing this number improves the quality of sub-surface scattering, at the cost of longer render time.

The `volume_indirect_samples` parameter specifies the number of samples to be used for sampling indirect illumination received by volume globally. Increasing this number improves the quality of indirect illumination on volume, at the cost of longer render time.

Elara uses path tracing for computing the output radiance of a sub-pixel sample. A path is a collection of vertices which starts from a vertex at the camera position, and ends at a vertex on a light source. Each ray segment in a path is marked as diffuse reflection, glossy reflection, or some other scattering types. Elara counts the number of ray segments marked as a specific scattering type, and compares this number with a respective depth limit. Once the number exceeds the depth limit, Elara will terminate the entire path immediately.

The `diffuse_depth` parameter limits the maximum diffuse and glossy reflection depth in a path. Currently indirect illumination depth of volume is also limited by this parameter. Though this parameter also controls the depth of glossy reflections, it’s still called `diffuse_depth` for historical reason. Assume the number of glossy reflection bounces is `G`, and the number of diffuse reflection bounces is `D`, the path will be terminated when:

```
G + D >= diffuse_depth
```

The `refract_depth` parameter limits the maximum refraction depth in a path. This controls perfectly specular refraction, glossy refraction, and diffuse refraction (translucency) all together.

The `sum_depth` parameter limits the total length of the path.

The `shadow` parameter is the global toggle of shadowing.

The `caustic` parameter is the global toggle of caustics.

The `bias` parameter specifies the global ray bias. Instances can override this value.

The `step_size` parameter specifies the spacing of two adjacent volume samples in ray marching algorithm in world space. Instances can override this value.

The `lens` parameter is the global toggle of lens shader. When the value is off, all lens shaders will be ignored.

The `volume` parameter is the global toggle of volume shader. When value is off, all volume shaders will be ignored.

The `geometry` parameter is the global toggle of geometry shader. When value is off, all geometry shaders will be ignored.

The `displace` parameter is the global toggle of displacement shader. When value is off, all displacement shaders will be ignored.

The `imager` parameter is the global toggle of imager shader. When value is off, all imager shaders will be ignored.

The `dicing_camera` parameter allows user to set a separate dicing camera for tessellation. It can be different from the camera used for sampling the image. It must reference an instance node of a camera. When not specified, Elara automatically uses the camera specified by render command as dicing camera.

The `use_clamp` parameter is the toggle for ray intensity clamping. When ray intensity clamping is enabled, Elara will clamp the ray intensity within a value specified by `clamp_value` parameter.

The `light_cutoff` parameter is the threshold used for culling samples of direct lighting. If the intensity of a direct light sample is below this value, Elara will skip the shadow tracing for this sample. So in general, using a bigger value for this parameter will improve the rendering performance significantly, at the cost of reduced direct lighting accuracy.

The `engine` parameter selects the current global illumination engine to use, it can be:

```
"path tracer"
"bidirectional path tracer"
"hybrid path tracer"
"GI cache"
```

When `path tracer` or `bidirectional path tracer` is selected as the current engine, only the number of `max_samples` will affect the final image quality. Other sample values like `diffuse_samples`, `sss_samples`, and `volume_indirect_samples` take no effect. Volume rendering is not supported in these engines.

When `hybrid path tracer` or `GI cache` is selected as the current engine, other sample values including `diffuse_samples`, `sss_samples`, and `volume_indirect_samples` will take effects. Volume rendering is supported in these engines.

When the current engine is `GI cache`, a serial of GI cache generation passes will run first, before the final beauty image rendering. The `GI_cache_density` parameter controls the image sampling density for each GI cache generation pass, this value usually does not need to be changed. The `GI_cache_passes` parameter controls how many passes to run in GI cache generation phase. More passes makes the generation phase longer, but results in a cache of higher quality. Increasing this value can reduce splotches in final image when the scene contains high frequency changes of indirect illumination. The `GI_cache_radius` parameter controls the cache query radius for the algorithm to interpolate nearby cache points. The default value is zero, which makes the renderer to compute a radius automatically according to the scene extent. Increasing this value makes the image smoother, at the cost of reduced details and slower rendering. The `GI_cache_points` parameter controls how many points to interpolate for the final beauty image rendering. Similarly, bigger value makes the image smoother, at the cost of reduced details and slower rendering. It’s important to tune the `GI_cache_radius` and `GI_cache_points` parameters to tradeoff between performance and quality for scenes in which the default parameters don’t work well. The `GI_cache_preview` can be enabled for very fast preview of the rendering at a very coarse image quality.

The `GI_cache_mode` parameter supports the following values:

```
"rebuild"
"build only"
"reuse"
```

The `rebuild` mode will run GI cache generation passes to re-build the GI cache, and use this new GI cache to render the beauty image pass, then it will delete the GI cache after rendering. The `build only` mode will only run GI cache generation passes to build a new GI cache, and it will not delete this cache after rendering. The `reuse` mode will use the GI cache in current memory to render the beauty image pass directly, the GI cache will not be deleted after rendering.

When the `GI_cache_no_leak` parameter is on, Elara will use an algorithm to reduce light leaking. This generally will improve the lighting accuracy at little computation cost, so it's on by default.

Usually users don't need to change the `GI_cache_light_cutoff` parameter. It's only required to decrease this value it when there are visible errors in lighting effects.

The `accel_mode` parameter selects which acceleration structure to use, it can be:

```
"regular"
"large"
```

Comparing to the `large` mode, the `regular` mode uses about 2 times more memory, but it’s about 1.5 times faster to render. When it fits into the physical memory, we recommend using `regular` mode for faster rendering. When the scene is too complex as in many film productions, we recommend using `large` mode to be more memory efficient.

For physically based rendering, it’s very important to **always** use linear workflow. Because without a properly configured linear workflow, the inverse square decay nature of physically based rendering will make the lights fall off too fast, and result in radical changes of brightness in the final image. So, it’s generally a good idea to always set `display_gamma` parameter to some value around 2.2, and enable `use_gamma` for output variables. Also, to setup a complete linear workflow, the input colors must be inversely gamma corrected, to transform pixels into linear space for physically based lighting calculations. Failing to correctly inversely gamma correct the input colors will cause "washout" problems on color saturation in the final image. The `texture_gamma` value will not be applied by the system, shader writers are responsible for getting this value and applying inverse gamma correction to textures they are reading. The `shader_gamma` value will be used to inversely gamma correct all shader input color parameters by the system. And the `light_gamma` value will be used to inversely gamma correct all color parameters of lights by the system.

When `random_lights` parameter is 0, Elara will sample all lights. When `random_lights` is bigger than 0, Elara will sample this number of lights randomly for each shading point. Elara uses an importance sampling technique to assign more samples to lights which contribute more energy to current shading point. When there are too many lights in the scene, setting this parameter can reduce the rendering time dramatically.

The `exposure` parameter can be used to enable the built-in exposure control (tone mapping). When enabled, the `exposure value` parameter sets the [EV](https://en.wikipedia.org/wiki/Exposure_value). Smaller values make the image brighter. The `exposure_highlight` controls the intensity of bright pixels. The `exposure_shadow` controls the intensity of dark pixels. Increasing the `exposure_saturation` parameter will bring up color saturation of the image, the useful range is usually between [1, 2]. The `exposure_whitepoint` sets the white-point in [Kelvin](https://en.wikipedia.org/wiki/Kelvin), values larger than 6500 will make the image more orange, while values smaller than 6500 will make the image more blue.
