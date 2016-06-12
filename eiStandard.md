eiStandard is a monolithic shader designed to be physically based and energy conserving.

> **Important** To make sure physically based shaders render correctly, users must make sure the directions of geometric normal vectors are consistent with the directions of shading normal vectors, they should not point to opposite sides.

### Diffuse Layer (漫反射层)

Type|Name|UI Name|中文UI名|Default|Range|Description
---|---|---|---|---|---|---
color|diffuse_color|Color|颜色|1 1 1|[0, inf)|Tint of diffuse
float|diffuse_weight|Weight|强度|0.7|[0, 1]|Weight of diffuse
float|roughness|Roughness|粗糙度|0|[0, 1]|[Oren-Nayar](https://en.wikipedia.org/wiki/Oren%E2%80%93Nayar_reflectance_model) based roughness
float|backlighting_weight|Backlight|背面照明|0|[0, 1]|Lights can illuminate surface from the back, providing a translucent look.

### Specular Layer (高光反射层)

Type|Name|UI Name|中文UI名|Default|Range|Description
---|---|---|---|---|---|---
color|specular_color|Color|颜色|1 1 1|[0, inf)|Tine of specular
float|specular_weight|Weight|强度|0.2|[0, 1]|Weight of specular
int|specular_mode|Mode|模式|0|Ward, GGX|BRDF of specular, can be [Ward](http://www.graphics.cornell.edu/~bjw/wardnotes.pdf) (0), which supports anisotropic reflection; or [GGX](http://www.graphics.cornell.edu/~bjw/microfacetbsdf.pdf) (1), which gives a wider spread of glow.
float|glossiness|Glossiness|光泽度|90|[0, 100]|Higher value gives a sharper reflection/smaller highlight, while lower value gives a more blurred reflection/wider highlight.
float|anisotropy|Anisotropy|各向异性强度|1|[0, 1]|Lower value gives a more anisotropic look. No anisotropic effect when the value is 1.
float|rotation|Rotation|各向异性角度|0|[0, 2*pi]|Rotate the anisotropic BRDF around shading normal with given angle in radians.
float|fresnel_ior_glossy|Fresnel IOR|菲涅尔曲线|1.5|[0, inf)|IOR for adjusting Fresnel effect using [Schlick's approximation](https://en.wikipedia.org/wiki/Schlick%27s_approximation). Values larger than 1 gives less Fresnel effect.

### Mirror Reflection Layer (镜面反射层)

> **Note** This layer is only designed for rendering perfectly specular mirrors and glasses. You **don't** need to enable this for _reflection_ to work. Usually you only need to use specular layer to generate glossy reflection. Enabling this layer at the same time with specular layer is only useful for simulating materials composed of two reflective layers, like car paint. But this can decrease the rendering performance, so try not to use them at the same time for most materials.

Type|Name|UI Name|中文UI名|Default|Range|Description
---|---|---|---|---|---|---
color|reflection_color|Color|颜色|1 1 1|[0, inf)|Tint of mirror reflection
float|reflection_weight|Weight|强度|0|[0, 1]|Weight of mirror reflection
float|fresnel_ior|Fresnel IOR|菲涅尔曲线|1.5|[0, inf)|IOR for adjusting Fresnel effect using [Schlick's approximation](https://en.wikipedia.org/wiki/Schlick%27s_approximation). Values larger than 1 gives less Fresnel effect.

### Refraction Layer (折射层)

Type|Name|UI Name|中文UI名|Default|Range|Description
---|---|---|---|---|---|---
color|refraction_color|Color|颜色|1 1 1|[0, inf)|Tint of refraction
float|refraction_weight|Weight|强度|0|[0, 1]|Weight of refraction
float|refraction_glossiness|Glossiness|光泽度|100|[0, 100]|Higher value gives a sharper refraction, while lower value gives a more blurred refraction.
float|ior|IOR|折射率|1.5|[0, inf)|Index of refraction, which affects both the direction of refracted rays and the Fresnel effect.
int|refraction_invert_weight|Invert Weight|反转强度|0|0, 1|A **Boolean**, when the value is 1, invert refraction weight, making it 1 - refraction_weight

> **Note** When refraction layer is used, the Fresnel IOR of specular layer and reflection layer are replaced by refraction IOR, in order to maintain energy conservation.

### Sub-Surface Scattering Layer (次表面散射层)

This layer uses a BSSRDF with [Gaussian profile](https://naml.us/~irving/papers/deon2011_subsurface.pdf) for rendering SSS effects.

Type|Name|UI Name|中文UI名|Default|Range|Description
---|---|---|---|---|---|---
color|sss_color|Color|颜色|1 1 1|[0, inf)|Tint of SSS
float|sss_weight|Weight|强度|0|[0, 1]|Weight of SSS
float|sss_scale|Scale|范围|1|[0, inf)|Scattering radius in world space
color|sss_scale_color|Scale Color|散射颜色|1 1 1|[0, inf)|Scale to scattering radius per color channel

### Emission Layer (自发光层)

Type|Name|UI Name|中文UI名|Default|Range|Description
---|---|---|---|---|---|---
color|emission_color|Color|颜色|1 1 1|[0, inf)|Tint of emission
float|emission_weight|Weight|强度|0|[0, inf)|Intensity of emission

### Transparency Layer (透明层)

> **Note** This layer is only designed to model leaves out of opacity maps. It will cut all other layers for shading points with weight set to 1. If you want to simulate transparent objects while preserving highlights or reflections, please use refraction layer instead. You can set IOR to 1 in refraction layer to make a material transparent while keeping highlights or reflections shiny.

Type|Name|UI Name|中文UI名|Default|Range|Description
---|---|---|---|---|---|---
color|transparency_color|Color|颜色|1 1 1|[0, inf)|Tint of transparency
float|transparency_weight|Weight|强度|0|[0, 1]|Weight of transparency
int|transparency_invert_weight|Invert Weight|反转强度|0|0, 1|A **Boolean**, when the value is 1, invert transparency weight, making it 1 - transparency_weight

### Bump Mapping (凹凸映射）

> **Note** The separate normal mapping is **deprecated** and should **not** be used. Users can implement normal mapping by connecting in with vectors computed by normal to bump node.

Type|Name|UI Name|中文UI名|Default|Range|Description
---|---|---|---|---|---|---
vector|bump_map_bump|Texture|纹理|/|/|Should be connected in with delta vector of bumped_normal - original_normal
float|bump_weight|Weight|强度|0|(-inf, inf)|The final normal will be normalize(original_normal + bump_weight * bump_map_bump)

### Material Examples

#### Glass
![](mtl_glass.png)

#### Metal
![](mtl_metal.png)

#### Brushed Metal (Vertical)
![](mtl_metal_vertical.png)

Note the effects of vertical anisotropic reflections.

#### Brushed Metal (Horizontal)
![](mtl_metal_horizontal.png)

Note the effects of horizontal anisotropic reflections.

#### Ceramic
![](mtl_ceramic.png)

#### Plastic
![](mtl_plastic.png)

#### Rough Glass
![](mtl_rough_glass.png)

#### Jade
![](mtl_jade.png)

#### Gold
![](mtl_gold.png)

#### Car Paint
![](mtl_carpaint.png)

Car paint is usually made of multiple layers. Here we use specular reflection to simulate flakes, and use mirror reflection to simulate clear-coat.

#### Leather
![](mtl_leather.png)

#### Glass cup with wine inside
![](mtl_wine.png)

When the models of cup and wine overlap a little, the rendering looks like the image above.

![](mtl_wine_non_overlap.png)

When the models of cup and wine don't overlap, the rendering looks less realistic.

#### Wood
![](mtl_wood.png)

#### Polished Stone
![](mtl_stone.png)

#### Displacement
![](mtl_displace.png)

#### Emission
![](mtl_emission.png)
![](mtl_emission_meshlight.png)

#### Matte
![](mtl_matte.png)
![](mtl_matte_roughness.png)

The roughness parameter above is useful for simulating materials like fabric or cloth.

![](mtl_matte_backlight.png)

#### Transparent
![](mtl_transp.png)
