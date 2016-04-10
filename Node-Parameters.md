Within node editing scope, one can assign node parameters for current node using various type operators:

```
node "options" "opt"
	int "min_samples" 0
	int "max_samples" 4
	enum "filter" "gaussian"
	scalar "filter_size" 3.0
end
```

A full list of type operators is given below:

Operator|Description
---|---
token "name" "string"|Assign string parameter
byte "name" number|Assign byte parameter
int "name" number|Assign signed integer parameter (32-bit)
enum "name" "string"|Assign enumeration parameter
scalar "name" number|Assign scalar parameter (32-bit floating number)
color "name" R G B|Assign color value in RGB space
vector "name" X Y Z|Assign 3D vector value
point "name" X Y Z|Assign 3D point value, the same as `vector`, only differs in syntax
vector2 "name" X Y|Assign 2D vector value
vector4 "name" X Y Z W|Assign 4D vector value
bbox "name" xmin xmax ymin ymax zmin zmax|Assign 3D axis-aligned bounding box value
ref "name" "string"|Assign node reference by name
index "name" number|Assign unsigned integer value (32-bit)
bool "name" on/off|Assign Boolean value
matrix "name" m00 m01 m02 m03 m10 m11 m12 m13 m20 m21 m22 m23 m30 m31 m32 m33|Assign matrix value

The only special thing worth mentioning is that "ref" operator references another node by name and sets it as the value of current parameter.
