In a production workflow, it’s usually required to access primitive variables attached to geometric objects in shader. In this tutorial, we modify the OSL shader to do that using:

```
getattribute(“geom_color”, color_result);
```

Now we can declare constant primitive variable on the geometric object. For primitive variables of constant storage class, Elara will first try to look it up in current geometric object, if not found, it will try to look it up in the instance that instantiates this geometric object. In this tutorial, we add the declaration below in the instance node which instantiates the polygon mesh object:

```
declare color “geom_color” 0.2 0.3 0.8
```

The rendered image looks like this:

![](accessing_primitive_variables.png)
