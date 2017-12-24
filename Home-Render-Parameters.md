Elara支持多种渲染参数，用于控制渲染时间与渲染质量之间的平衡。具体的参数介绍，请看[这里](Options)。

但通常，对于室内设计软件/平台，我们建议使用三套选项预设，让用户可以快速的在不同的渲染性价比之间切换，如下：

- 低。用于快速预览。参数如下：

```
min_samples -3
max_samples 4
diffuse_samples 4
sss_samples 16
volume_indirect_samples 8
light_cutoff 0.01
random_lights 16
GI_cache_density 0.5
GI_cache_passes 50
GI_cache_radius 0
GI_cache_screen_scale 1.0
GI_cache_points 5
GI_cache_preview "accurate"
caustic off
filter "gaussian"
filter_size 3.0
diffuse_depth 3
sum_depth 10
```

- 中。用于出普通质量的室内效果图，对于一般业主已经可以满足需求。参数如下：

```
min_samples -3
max_samples 16
diffuse_samples 4
sss_samples 16
volume_indirect_samples 8
light_cutoff 0.01
random_lights 16
GI_cache_density 1.0
GI_cache_passes 100
GI_cache_radius 0
GI_cache_screen_scale 1.0
GI_cache_points 5
GI_cache_preview "accurate"
caustic off
filter "gaussian"
filter_size 3.0
diffuse_depth 5
sum_depth 10
```

- 高。用于出顶级质量的效果图，针对高端业主或更苛刻的质量要求。参数如下：

```
min_samples -3
max_samples 36
diffuse_samples 8
sss_samples 16
volume_indirect_samples 8
light_cutoff 0.01
random_lights 16
GI_cache_density 1.0
GI_cache_passes 150
GI_cache_radius 0
GI_cache_screen_scale 1.0
GI_cache_points 5
GI_cache_preview "accurate"
caustic off
filter "gaussian"
filter_size 3.0
diffuse_depth 5
sum_depth 10
```
