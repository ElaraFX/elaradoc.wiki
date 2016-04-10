To declare a user parameter for a node, one can use:

```
eiIndex param_index = ei_node_declare_param(
	&pNode, 
	storage_class, 
	type, 
	array_type, 
	name, 
default);
```

This function returns the index of the declared parameter.

For the definitions of storage class, see the [ESS Format](ESS-Format) section.

The type parameter is the data type of the parameter to be declared. When the type is not `EI_TYPE_TAG_ARRAY`, the parameter is a single value. In this case, the array_type must be `EI_TYPE_NONE`. When type is `EI_TYPE_TAG_ARRAY`, the parameter becomes an array parameter. In this case, the array_type becomes useful. It’s the data type of each element in the array.

Be careful that `ei_node_declare_param` will change the pointer of the node, so we need to pass the pointer to the node pointer for the first argument of `ei_node_declare_param`.
