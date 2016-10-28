Elara uses OSL as its native shading language. It’s essential to understand OSL in order to customize various features of Elara by shaders. We strongly recommend shader writers to read the [OSL Language Specification](https://github.com/ElaraFX/OpenShadingLanguage/blob/master/src/doc/osl-languagespec.pdf) and get an in-depth understanding of the language syntax, shader groups, radiance closures, as well as some other important concepts. In this chapter, we will only review some definitions specific to Elara, and provide concrete tutorials on how to write working shaders.

### Warnings
- Don't write something like `color(1)` in current version of OSL, this will cause runtime error. Use `color(1, 1, 1)` instead.
- Don't use `return` in OSL, which may not execute correctly. Use `if...else...` instead.
- Use branches to avoid unnecessary computations especially when the computation involves shader input parameters. Because OSL can optimize out unnecessary shader evaluations connected to shader input parameters.

### Shader Types
- [Surface Shader](Surface-Shader)
- [Displacement Shader](Displacement-Shader)
- [Imager Shader](Imager-Shader)
- [Environment Shader](Environment-Shader)
- [Volume Shader](Volume-Shader)
- [Atmosphere Shader](Atmosphere-Shader)
