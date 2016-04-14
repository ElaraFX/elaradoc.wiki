Elara supports overriding parameters in the ESS file using command line arguments.

An override statement starts with a command name prefixed with `-`, followed by a list of arguments separated by space.

A command line can contain multiple override statements.

Sometimes, users may want to ignore the outputs specified in the ESS file, and specify some outputs temporarily. To output default color frame buffer to `test.png`, one can use:

```
er file.ess -output color color on on on test.png
```

The first 'color' argument refers to the default color frame buffer, you can also specify any other AOV name here. The second 'color' argument specifies the data type of the corresponding frame buffer, it can either be 'color' (frame buffer with RGB color channels) or 'scalar' (single channel frame buffer) currently.

The first 'on' argument specifies if we want to use filtering for this output. The second 'on' parameter specifies if we want to apply global display gamma for this output. The third 'on' parameter specifies if we want to apply global tone mapping for this output.

One can also output multiples image in one render. For example, to output default color frame buffer and opacity frame buffer, one can use:

```
er file.ess -output color color on on on test.png -output opacity color color on on on test_alpha.png
```

Note that once an `-output` statement is used, all outputs in the ESS file will be ignored.

To render a specific window (render region) on the image, one can override the window parameters of global options node using:

```
er file.ess –output color color on on on test.png -window 200 240 300 350
```

The arguments are `xmin`, `xmax`, `ymin`, and `ymax` respectively.

To override current verbosity level, one can use:

```
-verbose level
```

To override the resolution of rendered image, one can use:

```
-resolution width height
```

To override the bucket size, one can use:

```
-bucket_size size
```

However, it's usually not recommended to change bucket size since it's better automatically determined by the renderer for optimal performance.
