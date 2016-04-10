In surface shader, global variables are being supported as described in the table below:


Variable|Defined|Description
---|---|---
point P|Yes|In world space.
vector I|Yes|In world space.
normal N|Yes|In world space. For polygon mesh, only defined when a primitive variable named “N” is defined for current geometric object. For other geometric types including subdivision surfaces, naturally defined.
normal Ng|Yes|In world space.
float u, v|Yes|For polygon mesh and subdivision surfaces, only defined when a primitive variable named “uv” or “uv0” is defined for current geometric object. For other geometric types, naturally defined.
vector dPdu, dPdv|Yes|In world space. For polygon mesh and subdivision surfaces, only defined when a primitive variable named “uv” or “uv0” is defined for current geometric object. For other geometric types, naturally defined.
point Ps|No|Currently always zero.
float time|Yes|In [0, 1]. 0 means at the shutter open time. 1 means at the shutter close time.
float dtime|No|Currently always zero.
vector dPdtime|No|Currently always zero.
closure color Ci|Yes|Must be set since it’s the final output.

Radiance closures supported by Elara in surface shader are listed below:


Closure Declaration|Description
---|---
closure color emission() BUILTIN;|Add self-illumination/emissive effects.
closure color holdout() BUILTIN;|Output a constant color.
closure color holdout_background() BUILTIN;|Output the environment background, and ignore all objects behind it.
closure color diffuse(normal N) BUILTIN;|Lambertian diffuse BRDF.
closure color oren_nayar(normal N, float sigma) BUILTIN;|Oren-Nayar diffuse BRDF. If sigma is zero, it’s perfectly lambertian. Values greater than zero make the surface look flatter. See “Generalization of Lambert’s reflectance model”, M. Oren and S. K. Nayar, SIGGRAPH 1994.
closure color translucent (normal N) BUILTIN;|Lambertian diffuse BTDF. This forms a lambertian lobe which points to the negative hemisphere regarding surface normal.
closure color phong(normal N, float exponent) BUILTIN;|Phong BRDF. Greater exponent value makes the reflection sharper. See “Illumination for computer generated pictures”, B. T. Phong, Communications of ACM 18 (1975).
closure color blinn(normal N, float exponent) BUILTIN;|Blinn microfacet BRDF. Greater exponent value makes the reflection sharper.
closure color blinnphong(normal N, float exponent) BUILTIN;|Blinn-Phong BRDF. Greater exponent value makes the reflection sharper. See “Models of light reflection for computer synthesized pictures”, J. F. Blinn, Proc. 4th annual conference on computer graphics and interactive techniques 1977.
closure color ward(normal N, vector T, float ax, float ay) BUILTIN;|Ward anisotropic BRDF. T is the tangent vector. Smaller ax makes the reflection sharper along tangent direction, while smaller ay makes the reflection shaper along bi-normal direction. See “Measuring and Modeling Anisotropic Reflection”, G. J. Ward, SIGGRAPH 1992. With improvements from “Notes on the Ward BRDF”, B. Walter, Cornell University Technical report PCG-05-06.
closure color microfacet_ggx(normal N, float alpha, float eta) BUILTIN;|Microfacet GGX reflectance model. Greater alpha value makes the reflection sharper. See “Microfacet models for refraction through rough surfaces”, B. Walter, S. R. Marschner, H. Li, K. E. Torrance, Proc. Eurographics Symposium on Rendering 2007.
closure color microfacet_ggx_refraction(normal N, float alpha, float eta) BUILTIN;|Microfacet GGX refraction model. Greater alpha value makes the refraction sharper. See “Microfacet models for refraction through rough surfaces”, B. Walter, S. R. Marschner, H. Li, K. E. Torrance, Proc. Eurographics Symposium on Rendering 2007.
closure color microfacet_beckmann(normal N, float alpha, float eta) BUILTIN;|Microfacet Beckmann reflectance model.
Greater alpha value makes the reflection sharper. See “Geometrical shadowing of a random rough surface”, B. Smith, IEEE Trans. On Antennas and Propagation 15 (1967).
closure color microfacet_beckmann_refraction(normal N, float alpha, float eta) BUILTIN;|Microfacet Beckmann refraction model. Greater alpha value makes the refraction sharper. See “Geometrical shadowing of a random rough surface”, B. Smith, IEEE Trans. On Antennas and Propagation 15 (1967).
closure color reflection(normal N) BUILTIN; closure color reflection(normal N, float eta) BUILTIN;|Perfectly specular reflection model. The variant with eta parameter can be used to add Fresnel effect to reflection. eta is the index of refraction.
closure color refraction(normal N, float eta) BUILTIN;|Perfectly specular refraction model. eta is the index of refraction.
closure color transparent() BUILTIN;|Transparent component.
closure color bssrdf_cubic(normal N, color scale) BUILTIN;|BSSRDF with cubic profile.
closure color bssrdf_gaussian(normal N, color scale) BUILTIN;|BSSRDF with Gaussian profile.
closure color dummy() BUILTIN;|User can set Ci to this dummy closure to avoid shaders being optimized out.
closure color marschner_refl(vector T, float roughness, float eta) BUILTIN;|Marschner reflection model for hairs. See “An Artist Friendly Hair Shading System”, R. Tamstorf, I. Sadeghi, H. W. Jensen, ACM SIGGRAPH 2010.
closure color marschner_tt(vector T, float roughness, float azimuthalwidth, float eta) BUILTIN;|Marschner transmission model for hairs. See “An Artist Friendly Hair Shading System”, R. Tamstorf, I. Sadeghi, H. W. Jensen, ACM SIGGRAPH 2010.
closure color marschner_trt(vector T, float roughness, float eta) BUILTIN;|Marschner TRT model for hairs. See “An Artist Friendly Hair Shading System”, R. Tamstorf, I. Sadeghi, H. W. Jensen, ACM SIGGRAPH 2010.
Closure color marschner_glint(vector T, float roughness, float azimuthalwidth, float eta, float phiG) BUILTIN;|Marschner glint model for hairs. See “An Artist Friendly Hair Shading System”, R. Tamstorf, I. Sadeghi, H. W. Jensen, ACM SIGGRAPH 2010.

Elara keeps track of path differentials for built-in radiance closures automatically, and the path differentials are used to perform high-quality texture filtering for shading rays.
