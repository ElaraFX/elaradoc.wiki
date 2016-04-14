For example, to create a node of polygon object type, one can use:

```
eiBool need_init = EI_FALSE;
eiNode *pNode = ei_edit_node(“MyNode”, &need_init);

if (need_init)
{
	ei_node_set_desc(&pNode, “poly”);
}

ei_end_edit_node(pNode);
```

This creates a polygon object named “MyNode”. Elara will create the node if a node named “MyNode” is created before. Otherwise, Elara will find the existing node named “MyNode” and return it for editing. If the node is not created before, the value of `need_init` will be `EI_TRUE`. In this case, one should call `ei_node_set_desc` to initialize the node by a node description. After initialization, the node will have the same parameters as the node description has.

Be careful that `ei_node_set_desc` will change the pointer of the node, so we need to pass the pointer to the node pointer for the first argument of `ei_node_set_desc`.

> **Note** `ei_node_set_desc` API is moved from public SDK to internal SDK, and may be removed in future release. It's recommended to use [ESS Style APIs](ESS-Style-APIs) for creating/editing nodes now.

Any editing to the node must be within the pair of `ei_edit_node` and `ei_end_edit_node`.
