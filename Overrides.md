Elara supports overriding parameters in the ESS file using command line arguments.

An override statement starts with a command name prefixed with `-`, followed by a list of arguments separated by space.

A command line can contain multiple override statements.

---
Sometimes, users may want to ignore the outputs specified in the ESS file, and specify some outputs temporarily. To output default color frame buffer to `test.png`, one can use:

```
er file.ess -output color color on on on test.png
```

The first 'color' argument refers to the default color frame buffer, you can also specify any other AOV name here. The second 'color' argument specifies the data type of the corresponding frame buffer, it can either be 'color' (frame buffer with RGB color channels) or 'scalar' (single channel frame buffer) currently.

The first 'on' argument specifies if we want to use filtering for this output. The second 'on' parameter specifies if we want to apply global display gamma for this output. The third 'on' parameter specifies if we want to apply global tone mapping for this output.

---
One can also output multiples image in one render. For example, to output default color frame buffer and opacity frame buffer, one can use:

```
er file.ess -output color color on on on test.png -output opacity color color on on on test_alpha.png
```

Note that once an `-output` statement is used, all outputs in the ESS file will be ignored.

---
To render a specific window (render region) on the image, one can override the window parameters of global options node using:

```
er file.ess –output color color on on on test.png -window 200 240 300 350
```

The arguments are `xmin`, `xmax`, `ymin`, and `ymax` respectively.

---
To override current verbosity level, one can use:

```
-verbose level
```

---
To override the resolution of rendered image, one can use:

```
-resolution width height
```

---
To override the bucket size, one can use:

```
-bucket_size size
```

However, it's usually not recommended to change bucket size since it's better automatically determined by the renderer for optimal performance.

---
To override the minimum and maximum number of AA samples, use:

```
-samples min_samples max_samples
```

---
To override the number of indirect illumination samples, use:

```
-diffuse_samples value
```

---
To override the number of SSS samples, use:

```
-sss_samples value
```

---
To override the number of volume indirect samples, use:

```
-volume_indirect_samples value
```

---
To override the bounce depth of indirect illumination, use:

```
-diffuse_depth value
```

---
To override total bounce depth, use:

```
-sum_depth value
```

---
To override image filter, use:

```
-filter filter_name filter_width
```

---
To override the progressive rendering toggle, use:

```
-progressive value
```

---
To override the engine with path tracer, use:

```
-engine path
```

---
To override the engine with bidirectional path tracer, use:

```
-engine bidirectional
```

---
To override the engine with hybrid path tracer, use:

```
-engine hybrid
```

---
To override the engine with GI cache, use:

```
-engine cache
```

---
To override the GI cache parameters, use one of the following lines:

```
-GI_cache_density value
-GI_cache_passes value
-GI_cache_radius value
-GI_cache_points value
-GI_cache_preview value
-GI_cache_no_leak value
```

---
To override the built-in exposure control (tone mapping) settings, one can use:

```
-exposure value highlight shadow saturation whitepoint
```

To disable the exposure control, use:

```
-exposure off
```

---
To override the global display gamma, one can use:

```
-display_gamma value
```

---
To add a shader search path to the renderer, one can use:

```
-shader_searchpath path
````

Users can add multiple such statements, all paths will be added.

---
To add a texture search path to the renderer, one can use:

```
-texture_searchpath path
````

Users can add multiple such statements, all paths will be added.

---
To add a scene search path for looking up ESS files to the renderer, one can use:

```
-scene_searchpath path
````

Users can add multiple such statements, all paths will be added.

---
To change the texture memory limit in megabytes, use:

```
-texture_memlimit size
```

---
To change the maximum files that can be opened concurrently by texture system, use:

```
-texture_openfiles count
```

---
By default, the texture cache uses current directory of the executable to store temporary page files. To change the directory, use:

```
-page_file_dir dir
```

---
To parse the ESS file only, and ignore all render commands in the ESS file, add:

```
-ignore_render
```

---
To view rendering with an OpenGL based window, add:

```
-display
```

Note that to make this feature work, an OpenGL display driver must be available on your system.

---
To force render an ESS file which does not contain render command, add:

```
-render root_instgroup camera_inst options
```

---
To display a certain AOV by name, add:

```
-aov aov_name
```

This can be used together with `-output` override to create and display new AOV.

---
To run the rendering in interactive mode, add:

```
-interactive
```

You can interactively navigate the scene using:

Operation|Control
---|---
Orbit|Drag with left mouse button pressed
Pan|Drag with middle mouse button pressed; or drag with left mouse button pressed, and **Ctrl** key hold
Zoom|Scroll middle mouse wheel; or drag with left mouse button pressed, and **Shift** key hold

---
To render with spherical camera, use:

```
-lens spherical_camera stereo_on_off eye_distance
```

To render with cubemap camera, use:

```
-lens cubemap_camera stereo_on_off eye_distance
```
