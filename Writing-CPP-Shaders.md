Elara also provides a full-featured C++ interface for writing shaders. Currently we only use this interface for writing light filters and geometry shaders. This chapter consists of tutorials on how to write working C++ shaders for Elara. The source code files for the tutorials are in the folder below:

[C++ Tutorials](https://github.com/ElaraFX/elaradoc/tree/master/CPP_tutorials)

To make a C++ shader compiled using Elara SDK, one must setup a DSO project as:

  - For MSVC, use `MBCS` as the character set.
  - For MSVC, set runtime library to `/MT`
  - Statically link to `liber.lib`
  - Include all-in-one header file `<ei_shaderx.h>`

- [Light Filter](Light-Filter)
- [Geometry Shader](Geometry-Shader)
- [Camera Node](Camera-Node)
