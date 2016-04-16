Volume object is specifically designed for fast rendering of OpenVDB volumes.

The node type name of volume object is "volume". It supports the parameters below:

```
token "vdb_name"
token[] "density_name"
```

A VDB file can contain multiple volume grids. Each grid has its own name. The `vdb_name` parameter specifies the filename of the VDB file to load. The `density_name` parameter specifies which grid to use as the density field for volume rendering. Other volume properties such as scattering and absorption coefficients can be specified using volume shader.
