### 几何类型

Elara渲染器支持多种几何类型，对于室内效果图的渲染，我们通常推荐使用三角形（triangles）或者通用多边形（general polygons）。

- 三角形的数据格式可以看[这里](Polygon-Mesh#triangle-mesh)

- 通用多边形的数据格式可以看[这里](Polygon-Mesh#general-polygon-mesh)

两种方式在性能、内存用量上差别不明显，所以选择哪种方式通常取决于您的设计软件输出哪种结构更方便、直接。

- 有的设计软件一个顶点位置只对应于一个法线数据（在实时渲染领域很常见），这时候可以使用varying类型的法线，参考[这里](Polygon-Mesh#normal-vectors)

- 有些复杂的设计软件允许一个顶点位置有多个法线数据，共享该顶点的不同面可以对应于不同的法线，这时候可以使用facevarying类型的法线，参考[这里](Polygon-Mesh#multiple-normals)

### 模型要求

- 对于要渲染高质量的室内效果图，Elara要求模型必须有法线信息（即着色法线，Shading Normal），并且法线分布应该光滑、连续。表面的几何法线（Geometric Normal）与着色法线（Shading Normal）的朝向不能有过大差异。另外，要注意是否有法线突然翻转的情况，例如模型的一部分法线朝外，与之相邻的部分缺乏过渡的突然法线翻转为朝内。这些情况都会导致渲染出现异常的效果。


