A material node describes properties on how a surface or a volume should react for lighting. It also describes how a surface should offset vertices for displacement mapping. A material can be assigned to an instance of geometric object to determine the material properties of the instance.

The node type name of material is "material", it supports node parameters as below:

```
ref "surface_shader"
ref "displace_shader"
ref "volume_shader"
ref "env_shader"
```

The `surface_shader` parameter should be assigned with a reference to an OSL shader group. When a ray hits the surface of an instance assigned with this material, Elara will call this surface shader to determine the surface scattering properties.

The `displace_shader` parameter should be assigned with a reference to an OSL shader group. When an instance of geometric object is assigned with a material which contains a displacement shader, the instance will be tessellated according to its current approximation settings, and the displacement shader will be called for each resulting vertices of the tessellation. Elara allows displacement shader to offset vertices along arbitrary direction with arbitrary length. However, be aware that the `max_displace` parameter must be set big enough to include the displacement, otherwise the offset will be clamped within the `max_displace` limit. Users are allowed to implement **monolithic shader**, and assign `surface_shader` and `displace_shader` with the same shader. In the implementation of the shader, users can use ray type to determine the current context.

The `volume_shader` parameter should be assigned with a reference to an OSL shader group. When a ray passes the interior defined by the surface of an instance assigned with this material, Elara will call this volume shader for each volume samples on the ray to determine the volume scattering properties. The surface must be closed to render correctly with volume shader. Since the volume shader will be called for all volume samples along the ray, the rendering performance becomes very sensitive to the expense of volume shader execution. It’s generally a good idea to keep the implementation of a volume shader as efficient as possible.

The `env_shader` parameter accepts a reference to an OSL shader group. The definition of this shader is the same as the environment shader on camera node, but when specified, this shader will override the environment shader on camera node.
