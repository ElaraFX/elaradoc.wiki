Elara provides a standard light filter in `liber_shader` DSO, which can:

- Add artistic attenuation to lights
- Apply IES web distribution to lights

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
