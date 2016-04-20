One is free to declare primitive variables (called user data in some systems) for any nodes, user data will be automatically interpolated according to their storage classes, and made available for shaders.

The following storage classes are supported:

Storage Class|Description
---|---
constant|Per-object constant value
uniform|Per-face constant value
varying|Per-vertex constant value
face-varying|Per-face-vertex constant value

After declaring primitive variables, one can use ordinary type operators or array type operators to assign primitive variables.

> **Note** After declaring a primitive variable, **always** set its array data, otherwise errors can occur.
