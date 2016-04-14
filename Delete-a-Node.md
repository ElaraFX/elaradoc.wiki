To delete a node by its name, one can use:

```
ei_delete_node("MyNode");
```

Be aware that this deletion does **not** handle the references in the scene graph. If this node is referenced by another node, and the other node is still in use, users will be out of luck. Users need to make sure other nodes do not reference the deleted node on their own.
