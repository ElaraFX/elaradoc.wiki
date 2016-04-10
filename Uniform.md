Primitive variable of uniform storage class is defined to be one data element per-face, and each shading point gets the data element of the face it's on.

It can be defined with:

```
declare byte[] "name" uniform
declare int[] "name" uniform
declare scalar[] "name" uniform
declare color[] "name" uniform
declare vector[] "name" uniform
declare point[] "name" uniform
declare vector2[] "name" uniform
declare vector4[] "name" uniform
declare cvector[] "name" uniform
declare hvector[] "name" uniform
declare hvector2[] "name" uniform
declare bbox[] "name" uniform
declare ref[] "name" uniform
declare index[] "name" uniform
declare bool[] "name" uniform
declare matrix[] "name" uniform
```

