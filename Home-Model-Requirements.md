### 几何类型

Elara渲染器支持多种几何类型，对于室内效果图的渲染，我们通常推荐使用三角形（triangles）或者通用多边形（general polygons）。

- 三角形的数据格式可以看[这里](Polygon-Mesh#triangle-mesh)

- 通用多边形的数据格式可以看[这里](Polygon-Mesh#general-polygon-mesh)

两种方式在性能、内存用量上差别不明显，所以选择哪种方式通常取决于您的设计软件输出哪种结构更方便、直接。

### 模型要求

- 对于要渲染高质量的室内效果图，Elara要求模型必须有法线信息（即着色法线，Shading Normal），并且法线分布应该光滑、连续。表面的几何法线（Geometric Normal）与着色法线（Shading Normal）的朝向不能有过大差异。
