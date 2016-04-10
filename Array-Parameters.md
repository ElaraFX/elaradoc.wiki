Some node parameters can be arrays. One can use those arrays to specify geometric quantities like positions, normals, vertex colors, face colors and so on.

For example, to define a vector array, use the following array type operator:

```
vector[] "name" <nkeys>
	x1 y1 z1
	x2 y2 z2
	...
```

<nkeys> should be an integer number which specify the number of animation keys, for static parameter without motion, this number should be 1. When this number is bigger than 1, the followed lines should also include equal number of data lines for each array element, see the example below:

```
vector[] "name" 2
	x1 y1 z1
	motion_x1 motion_x1 motion_z1
	x2 y2 z2
	motion_x2 motion_x2 motion_z2
	...
```

A full list of data types that support array parameters is given below:

Data Type|Description
---|---
token[]|Array of strings
byte[]|Array of bytes (8-bit for each element)
int[]|Array of signed integers (32-bit for each element)
scalar[]|Array of scalars (32-bit floating point number for each element)
color[]|Array of colors in RGB space
vector[]|Array of 3D vectors
point[]||Array of 3D points, the same as `vector[]`, only differs in syntax
vector2[]|Array of 2D vectors
vector4[]|Array of 4D vectors
cvector[]|Array of compressed 3D unit vectors
hvector[]|Array of half-precision 3D vectors (16-bit for each component of one element)
hvector2[]|Array of half-precision 2D vectors (16-bit for each component of one element)
bbox[]|Array of axis-aligned bounding boxes
ref[]|Array of node references
index[]|Array of unsigned integers (32-bit for each element)
bool[]|Array of Boolean values (32-bit for each element)
matrix[]|Array of 4x4 matrices

An example for ref[] is given below:

```
ref[] "name" 1
	"node_name1"
	"node_name2"
	...
```

The cvector is of type EI_TYPE_CVECTOR. It’s a compressed vector type which only represents unit vector. It can be used to greatly reduce the memory consumption of normal vector data at the expense of slightly lower precision (average error: 0.0158 degrees) and performance.

The hvector is of type EI_TYPE_HVECTOR, it’s compressed 3D vector specifically designed for storing 3D texture coordinates. Likewise, the hvector2 is of type EI_TYPE_HVECTOR2, it’s compressed 2D vector specifically designed for storing 2D texture coordinates. If these compressed vector types are used to store texture coordinates, it’s important to keep the range of texture coordinate values as close to [0, 1] as possible, otherwise, the precision will be too low.
