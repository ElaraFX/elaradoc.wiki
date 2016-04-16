Elara allows recursively instancing nodes, which means an instance can be instanced multiple times again. This is supported by introducing instance group node.

The node type name of instance group is "instgroup", it supports parameters as below:

```
ref[] “instance_list”
```

The `instance_list` parameter is an array of node references, each element must reference to an instance node. Instance group packs an array of instances into a regular scene element like geometric object and lights, which can be recursively instanced again.
