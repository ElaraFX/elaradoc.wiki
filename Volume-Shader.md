In volume shader, global variables are being supported as described in the table below:

Variable|Defined|Description
---|---|---
point P|Yes|In world space. Position of current volume sample on the ray being marched.
vector I|Yes|In world space. The unit direction vector of the current ray being marched.
normal N|No|Undefined.
normal Ng|No|Undefined.
float u, v|No|Undefined.
vector dPdu, dPdv|No|Undefined.
point Ps|No|Currently always zero.
float time|Yes|In [0, 1]. 0 means at the shutter open time. 1 means at the shutter close time.
float dtime|No|Currently always zero.
vector dPdtime|No|Currently always zero.
closure color Ci|Yes|Must be set to volume closure, since it’s the final output.

Radiance closures supported by Elara in volume shader are listed below:

Closure Declaration|Description
---|---
closure color volume_hg(color emission, color scattering, color absorption, float density, float g) BUILTIN;|Use this closure to specify volume properties for current ray marching sample.
