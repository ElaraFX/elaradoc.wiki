The output parameter describes a single image output. The output node must be added to `output_list` array of camera node to take effects. Using the output node, we can combine multiple output variables into different channels of a single image.

The node type name of output is "output", it supports node parameters as below:

```
token "filename"
enum "data_type"
ref[] "var_list"
```

The `filename` parameter is the file name of the output image. Elara will automatically determine the image format by the file extension in the name string. Sometimes, users only want to add an output for displaying it directly, without writing to an image file. In this case, users can set this `filename` parameter to an empty string.

The `data_type` parameter supports the values below:

```
"rgb"
"rgba"
```

When `data_type` value is `rgb`, the output image contains RGB 3 channels. When `data_type` value is `rgba`, the output image contains RGBA 4 channels.

The `var_list` parameter is an array of node references, each element should reference an output variable node. When data_type value is `rgb`, there needs to be only one element in this array. The output of this element will be mapped to **RGB** channels in the image. When data_type value is `rgba`, there should be 2 elements in this array. The output of the first element will be mapped to **RGB** channels in the image, while the output of the second element will be mapped to the **Alpha** channel in the image.
