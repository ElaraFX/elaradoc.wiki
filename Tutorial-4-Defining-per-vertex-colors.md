This tutorial illustrates how to attach a color data to each vertex, and access bi-linearly interpolated values of these color data across the surface in OSL shader.

We can still use the shader with `getattribute` call from last tutorial, since `getattribute` will automatically interpolate primitive variables across the surface according to the storage class.

The only different thing we need to do is to declare a varying primitive variable named “geom_color” and define its color array data. The number of data elements in this color array must be eight since the box has eight vertices. The rendering result looks like:

![](defining_per_vertex_colors.png)
