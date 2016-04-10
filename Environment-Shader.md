In environment shader, global variables are being supported as described in the table below:

Variable|Defined|Description
---|---|---
point P|No|Currently always zero.
vector I|Yes|In camera space. The unit vector of ray direction into the environment.
normal N|No|Currently always equal to -I.
normal Ng|No|Currently always equal to -I.
float u, v|No|Currently always zero.
vector dPdu, dPdv|No|Currently always zero.
point Ps|No|Currently always zero.
float time|Yes|In [0, 1]. 0 means at the shutter open time. 1 means at the shutter close time.
float dtime|No|Currently always zero.
vector dPdtime|No|Currently always zero.
closure color Ci|Yes|Must be set with background closure, since it’s the final output.

Radiance closures supported by Elara in imager shader are listed below:

Closure Declaration|Description
---|---
closure color background() BUILTIN;|Use this closure to output the final color.
