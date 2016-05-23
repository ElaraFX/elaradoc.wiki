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

Parameter name|Parameter type|Description
---|---|---
