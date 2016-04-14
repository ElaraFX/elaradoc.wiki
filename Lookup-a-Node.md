To lookup a node by its name, one can use:

```
eiTag node_tag = ei_find_node("MyNode");
```

This function returns `EI_NULL_TAG` if the node is not found. Otherwise it returns the tag of the found node. Then users can use dataflow APIs to access the node data, along with node system APIs to get/set its parameters.

