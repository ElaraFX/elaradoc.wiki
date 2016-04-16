Elara supports subdivision surfaces using the same node as for polygon mesh. One can simply define a polygon mesh, and use the parameters below to add subdivision:

```
int "subdiv_iterations"
enum "subdiv_scheme"
```

The `subdiv_iterations` parameter controls the number of subdivision iterations. Higher value generates smoother surface approximation, but the generated polygon mesh will take more memory and more time to render.

The `subdiv_scheme` parameter supports the following values:

```
"auto"
"catmark"
"loop"
"bilinear"
```

The `auto` is the default, it determines which subdivision scheme to use by checking all face counts. If all faces are triangles, it uses [Loop](https://en.wikipedia.org/wiki/Loop_subdivision_surface) scheme; otherwise, it uses [Catmull-Clark](https://en.wikipedia.org/wiki/Catmull%E2%80%93Clark_subdivision_surface) scheme.

The `catmark` mode uses Catmull-Clark subdivision scheme. The `loop` mode uses Loop subdivision scheme. And the `bilinear` mode uses Bilinear subdivision scheme.

Subdivision surfaces are valuable since they save spaces needed for describing smooth surfaces, making the data in a production workflow more manageable and re-usable.
