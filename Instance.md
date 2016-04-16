In order to render any scene elements, including geometry, lights, and instance groups, these scene elements must be instanced first. A scene element can be instanced multiple times. However, an instance node can only contain one scene element. Each instance can have its own attributes.

The node type name of instance is "instance", it supports node parameters as below:

```
ref "element"
matrix "transform"
matrix "motion_transform"
bool "visible"
bool "visible_secondary"
bool "cast_shadow"
bool "recv_shadow"
bool "cast_reflection"
bool "recv_reflection"
bool "cast_refraction"
bool "recv_refraction"
bool "cast_transparency"
bool "recv_transparency"
bool "motion"
bool "displace"
bool "emissive"
bool "visible_primary"
bool "use_light_group"
bool "use_shadow_group"
bool "shadow"
bool "shadow_terminator_fix"
bool "volume_cast_GI"
ref "approx"
scalar "max_displace"
ref[] "mtl_list"
scalar "bias"
scalar "step_size"
ref[] "light_group"
ref[] "shadow_group"
```

The `element` parameter is the scene element to be instanced.

The `transform` parameter is the transform matrix from object space to its parent space. Respectively, `motion_transform` is the transform matrix on shutter close time. Even when motion blur is not used, `motion_transform` should still be specified with identical data as transform.

The `visible` parameter determines if the instance is visible.

The `visible_secondary` parameter determines if the instance is visible to secondary rays including reflection rays, refraction rays, and transparent rays.

The `cast_shadow` parameter determines if the instance casts shadows. When set to off, this instance will not block lights shining onto other objects.

The `recv_shadow` parameter determines if the instance receives shadows from other objects.

The `cast_reflection` parameter determines if the instance can be reflected by other objects.

The `recv_reflection` parameter determines if the instance reflects other objects.

The `cast_refraction` parameter determines if the instance can be refracted by other objects.

The `recv_refraction` parameter determines if the instance refracts other objects.

The `cast_transparency` parameter determines if the instance can be seen by other transparent objects.

The ``recv_transparency` parameter determines if the instance can be transparent. It’s often important to set this parameter to off when the material on this object does not need transparency. Because Elara can take a shortcut to avoid calling shadow shader for this instance, and significantly improves the rendering performance.

The `motion` parameter determines if motion blur is enabled for this instance.

The `displace` parameter determines if displacement mapping is enabled for this instance.

The `emissive` parameter is currently only useful for polygon object. When setting to on, polygon object will become an emissive mesh light, which can illuminate other objects.

The `visible_primary` parameter determines if the instance is visible to primary rays (eye rays). When the instance is not visible to primary rays, it can still be visible to secondary rays.

The `use_light_group` parameter determines whether to use light_group parameter specified for this instance.

The `use_shadow_group` parameter determines whether to use shadow_group parameter specified for this instance.

The `shadow` parameter is only used when the instance references a light node. Setting this parameter to off will cause the light not to cast shadows. Note that for light, the cast_shadow parameter still works for a different purpose, it causes the light primitive itself not to block illumination from other lights.

The `shadow_terminator_fix` parameter is used to enable or disable the special fix for shadow terminator artifacts when the polygon count is too low to approximate a smooth surface. However, the shadow terminator fix can cause some other problems in certain cases. In these cases, users can use this toggle to turn off the fix.

The `volume_cast_GI` parameter controls if volume object can be seen by global illumination. When it’s off, the volume object will not cast indirect illumination onto other objects.

The `approx` parameter is used to reference an approximation node, the parameters in that approximation node will determine the tessellation quality of this instance.

The `max_displace` parameter determines the maximum displacement distance in object space. Any vertices with displacement exceeds this distance will be limited to this distance. Elara will pad the bounding box of the object according to this distance. The actual tessellation and displacement is deferred to the first time that this bounding box is hit by a ray. So in general, it’s a good idea to set this parameter as small as possible to improve the rendering performance.

The `mtl_list` parameter is an array of node references, each element in the array should reference a material node. When users declare a uniform index array of name "mtl_index", each primitive will map to a unique material index in this array. Elara will use this material index to get the referenced material from `mtl_list` for each primitive.

The `bias` parameter determines the absolute ray bias in world space when tracing a ray. The ray origin will offset along the ray direction by the length of this value. Increasing this value can avoid some potential self-intersection artifacts, but also decreases the accuracy of ray tracing. The default value is 0, in which case Elara will try to automatically compute a reasonable value. Usually, users only need to set this value when Elara cannot handle some special objects.

The `step_size` parameter is only used when this instance is rendered as a volume. It’s an absolute value in world space which determines the spacing of two volume samples used for ray marching algorithm. Smaller value requires much larger number of volume samples, which can significantly slowdown the rendering. Larger values will make the rendering much faster, but at the cost of reduced accuracy. It’s often a good idea to make the value as big as possible, while being enough to capture sufficient details of the original volume data.

The `light_group` parameter is an array of node references. Each element should reference an instance of light. This parameter is used to support light linking feature. When `use_light_group` is on, only light instances in this array can illuminate the current instance.

The `shadow_group` parameter is an array of node references. Each element should reference an instance of light. When light group is used, while shadow group is not set, the shadow linking will follow light group. However, when a separate shadow group is specified, and `use_shadow_group` is on, the instance will only cast shadows for light instances in the shadow group.
