To use the built-in lightmap baker, first make sure you linked to `liber_shader` module:

```
link "liber_shader"
```

Then, just create a lightmap baker node, and connect it to camera node:

```
node "lightmap_baker" "my_baker"
    ref[] "poly_instances"
        ...
end

node "camera" "my_camera"
    ref "lens_shader" "my_baker"
    ...
end
```

The lightmap baker supports the following parameters:

Type|Name|Description
---|---|---
ref[]|poly_instances|An array of geometry instances for which you want to bake lightmaps. Elara allows baking a single lightmap containing multiple geometry instances.
token|uv_name|The UV set name which is used for baking lightmap
scalar|ray_bias|Add a bias to ray origin so that it does not intersect with the geometry being baked. The value is in world space.
scalar|pixel_padding|Pad the pixels around edges of the geometry being baked in order to remove gaps. The value is in pixel unit.
int|max_size|Maximum leaf size of the BVH used for baking lightmap. Usually the default works well for most cases.
int|max_depth|Maximum tree depth of the BVH used for baking lightmap. Usually the default works well for most cases.
