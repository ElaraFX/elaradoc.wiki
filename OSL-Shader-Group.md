To use an OSL shader, the shader must have been precompiled into an OSO file. And the file location of the OSO should be added to shader search path of Elara. Upon the first time users create a node with type name identical to a shader name, Elara will create a corresponding node description using this name automatically.

An OSL shader group contains a list of shaders, which will be evaluated successively. An output parameter of a shader node can be connected to an input parameter of another shader node. In this way, users can construct complex shader networks. At the first time an input parameter is used in a shader, and an output parameter of another shader is connected to this input parameter, the other shader will be evaluated automatically. Users only need to add root shader nodes to OSL shader group, all the directly or indirectly connected shader nodes will be evaluated on-demand.

The node type name of OSL shader group is "osl_shadergroup", it supports node parameters as below:

```
ref[] "nodes"
```

The `nodes` parameter is an array of node references, each element should reference an OSL shader node.
