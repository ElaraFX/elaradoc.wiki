Node system is also used to form the foundation of shading system in Elara. In a production shading system, shaders are usually organized into shader nodes. An output parameter of a shader node can be connected to the input parameter of another shader node. In this way, we can construct a complex shader graph out of shader nodes.

In ESS format, we can use `param_link` to do this task. For example, if we have shader node `A` with output parameter named `result` and shader node `B` with input parameter named `diffuse_color`, we can use the following line so that the `result` computed in the execution of shader `A` will be used as input value for `diffuse_color` of `B`, when executing shader `B`:

```
node "shaderA" "A"
end

node "shaderB" "B"
    param_link "diffuse_color" "A" "result"
end
```

> **Note** In OSL shader, a shader parameter must be declared with `output` keyword to be connected as input value for other shader nodes.