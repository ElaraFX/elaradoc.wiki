Primitive variable of constant storage class is defined to be one data element per-object.

One can declare constant primitive variable via:

```
declare token "name" "string"
declare byte "name" number
declare int "name" number
declare scalar "name" number
declare color "name" R G B
declare vector "name" X Y Z
declare point "name" X Y Z
declare vector2 "name" X Y
declare vector4 "name" X Y Z W
declare bbox "name" xmin xmax ymin ymax zmin zmax
declare ref "name" "string"
declare index "name" number
declare bool "name" on/off
declare matrix "name" m00 m01 m02 m03 m10 m11 m12 m13 m20 m21 m22 m23 m30 m31 m32 m33
```

The value specified here is the default value of the primitive variable.
