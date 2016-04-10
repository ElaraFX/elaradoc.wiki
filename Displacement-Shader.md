In displacement shader, global variables are being supported as described in the table below:


Variable|Defined|Description
---|---|---
point P|Yes|In object space.
vector I|Yes|In object space. Currently always equal to -Ng.
normal N|Yes|In object space. For polygon mesh, only defined when a primitive variable named “N” is defined for current geometric object. For other geometric types including subdivision surfaces, naturally defined.
normal Ng|Yes|In object space.
float u, v|Yes|For polygon mesh and subdivision surfaces, only defined when a primitive variable named “uv” or “uv0” is defined for current geometric object. For other geometric types, naturally defined.
vector dPdu, dPdv|Yes|In object space. Currently defined as orthonormal basis vectors for N, not related to UV.
point Ps|No|Currently always zero.
float time|No|Currently always zero.
float dtime|No|Currently always zero.
vector dPdtime|No|Currently always zero.
closure color Ci|Yes|Must be set with displacement closure, since it’s the final output.

Radiance closures supported by Elara in displacement shader are listed below:

Closure Declaration|Description
---|---
closure color displacement(point P, normal N) BUILTIN;|Return a new position and normal for displacement mapped vertices. Currently the returned normal is always ignored.

