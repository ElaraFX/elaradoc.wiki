Elara provides a standard light filter in `liber_shader` DSO, which can:

- Add artistic attenuation to lights
- Apply IES web distribution to lights

To apply this filter to a light, users can create a node of this filter type, and assign the node reference to the `light_shader` parameter of light node.

This filter has the following parameters:

```
bool use_near_atten
scalar near_start
scalar near_stop
bool use_far_atten
scalar far_start
scalar fat_stop
bool use_web_dist
token web_filename
scalar web_scale
bool web_normalize
```

The `use_near_atten` parameter can be used to enable near attenuation. The scale to light intensity will be 0 at `near_start` distance and be 1 at `near_stop` distance.

The `use_far_atten` parameter can be used to enable far attenuation. The scale to light intensity will be 1 at `far_start` distance and be 0 at `far_stop` distance.

The `use_web_dist` arameter can be used to enable IES web distribution. When it's on, the `web_filename` parameter should be the name of an IES web distribution file (with .ies extension). Then the distribution described by the file will be multiplied to light intensity. The `web_scale` parameter is a simple scale factor to light intensity. When the `web_normalize` parameter is on, the distribution will be divided by **lumens per lamp** parameter found in the IES file. This can be used to remove the intensity multiplier stored with the file, and the web distribution is normalized. By default this parameter is off.
