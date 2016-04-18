### Diffuse Layer (漫反射层)

Type|Name|UI Name|中文UI名|Default|Range|Description
---|---|---|---|---|---|---
color|diffuse_color|Color|色彩|1 1 1|[0, inf)|Tint of diffuse
float|diffuse_weight|Weight|强度|0.7|[0, 1]|Weight of diffuse
float|roughness|Roughness|粗糙度|0|[0, 1]|[Oren-Nayar](https://en.wikipedia.org/wiki/Oren%E2%80%93Nayar_reflectance_model) based roughness
float|backlighting_weight|Backlight|背面照明|0|[0, 1]|Lights can illuminate surface from the back, providing a translucent look.

### Specular Layer

Type|Name|Default
---|---|---
color|specular_color|1 1 1
float|specular_weight|0.2
int|specular_mode|0
float|glossiness|90
float|anisotropy|1
float|rotation|0
float|fresnel_ior_glossy|1.5

### Reflection Layer

Name|Type|Default
---|---|---
color|reflection_color|1 1 1
float|reflection_weight|0
float|fresnel_ior|1.5

### Refraction Layer

Name|Type|Default
---|---|---
color|refraction_color|1 1 1
float|refraction_weight|0
float|refraction_glossiness|100
float|ior|1.5
int|refraction_invert_weight|0

### Sub-Surface Scattering Layer

Type|Name|Default
---|---|---
color|sss_color|1 1 1
float|sss_weight|0
float|sss_scale|1
color|sss_scale_color|1 1 1

### Emission Layer

Type|Name|Default
---|---|---
color|emission_color|1 1 1
float|emission_weight|0

### Transparency Layer

Type|Name|Default
---|---|---
color|transparency_color|1 1 1
float|transparency_weight|0
int|transparency_invert_weight|0
