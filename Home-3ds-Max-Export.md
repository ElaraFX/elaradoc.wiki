用户的现有家具模型资产，常常是以3ds Max场景文件的格式存在的。这时可以使用Elara for 3ds Max插件来将整个场景、或部分物体，导出为Elara独立版可以渲染的ESS格式。

关于Elara for 3ds Max插件的简单上手指南，请看[这里](http://rendease.com/blog/?p=200)。

## 模型制作要求

- 模型都需要支持Smooth，以呈现光滑的渲染效果
- 模型的主体边缘需要有导角（渲染出现高光）
- UV不能有明显拉伸
- 贴图应该有足够的分辨率，建议不低于512*512
- 避免使用不必要的贴图（不要给所有物体都添加Bump map/Normal map/Opacity map），以免影响渲染性能
