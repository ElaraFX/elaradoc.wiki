In surface shader, global variables are being supported as described in the table below:


Variable|Defined|Description
---|---|---
point P|Yes|In world space.
vector I|Yes|In world space.
normal N|Yes|In world space.
For polygon mesh, only defined when a primitive variable named “N” is defined for current geometric object. For other geometric types including subdivision surfaces, naturally defined.
normal Ng|Yes|In world space.
float u, v|Yes|For polygon mesh and subdivision surfaces, only defined when a primitive variable named “uv” or “uv0” is defined for current geometric object. For other geometric types, naturally defined.
vector dPdu, dPdv|Yes|In world space. For polygon mesh and subdivision surfaces, only defined when a primitive variable named “uv” or “uv0” is defined for current geometric object. For other geometric types, naturally defined.
point Ps|No|Currently always zero.
float time|Yes|In [0, 1]. 0 means at the shutter open time. 1 means at the shutter close time.
float dtime|No|Currently always zero.
vector dPdtime|No|Currently always zero.
closure color Ci|Yes|Must be set since it’s the final output.

Radiance closures supported by Elara in surface shader are listed below:

Elara keeps track of path differentials for built-in radiance closures automatically, and the path differentials are used to perform high-quality texture filtering for shading rays.
