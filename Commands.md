To render an ESS file named `abc.ess`, use:

```
er abc.ess
```

The renderer will output image files as specified in the output nodes in `abc.ess`.

To print the names of all node supported by Elara, use:

```
er -nodes
```

To print all supported parameters of node in type `instance`, use:

```
er -info instance
```

To render an ESS file named `abc.ess` and pop an OpenGL window for progressive display of the image, use:

```
er abc.ess -display
```
