A node description represents a class of nodes. Nodes can be seen as instances of this class. When a node is created, user must specify the type of the node. The node type name is actually the name of a node description.

A node description describes what parameters a node should have upon creation, as well as the default values of these parameters.

A node description itself has type too. The type of node description can be of the following values:

Type Name|Description
---|---
approx|Geometry approximation settings
instance|Instance node for geometry object, light, and camera
instgroup|Instance group node
options|Render options node
outvar|Output variable node
output|Output node
camera|Camera node
material|Material node
light|Light node
object|Geometry object node
osl_node|For internal use
osl_shadergroup|OSL shader group
cpp_shader|For internal use

These are actually the categories of node types. For instance, node descriptions of polygon object, hair object, and particle object all have the same category `object`.
