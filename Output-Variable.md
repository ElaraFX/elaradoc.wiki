The output variable node is used to direct results of a shader output parameter to some specific channels in an output image. The shader parameters to be outputted must be declared as `output` type in the shader. Currently, only shader output parameters of surfaces directly visible to eye support AOV. An output variable must be added to an output node to take effects.

The node type name of output variable is "outvar", it supports node parameters as below:

```
token "name"
enum "type"
bool "filter"
bool "use_gamma"
bool "use_exposure"
```

The `name` parameter is the name of shader output parameter to be outputted.

The `type` parameter specifies the data type of the frame buffer associated with this output variable. Currently, only `scalar` and `color` data types are supported.

The `filter` parameter specifies whether to filter this output variable. When this option is off, the output will have no anti-aliasing. This feature is useful for some special outputs like object ID, material ID, etc.

The `use_gamma` parameter determines if the global display gamma value should be applied to this output variable.

The `use_exposure` parameter determines if the global exposure settings should be applied to this output variable.

