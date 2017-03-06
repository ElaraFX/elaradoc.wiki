### ESS格式

通常我们建议您的设计软件/平台输出ESS文件格式，提供给独立渲染器进行本地渲染，或者将ESS文件上传到云端进行远程渲染。这样做的好处是：

- ESS格式是纯文本格式，您可以用文本编辑器直接打开，非常便于分析、修改。
- 本地渲染与云渲染可以共享同一套导出机制。

关于ESS格式的语法以及常用功能说明，请看[这里](ESS-Format)。如果您觉得内容过多难以入手，可以从[这个](ESS-Tutorials)简单的ESS教程开始。

ESS格式中的元素，主要是各类的节点。关于这些节点的功能与所支持的参数，请看[这里](Nodes)。

### ESS编码

- ESS中的字符，应该使用UTF-8编码方式储存，否则对于非英文文件名（比如中文贴图路径），Elara将无法找到这些文件。
- ESS支持使用二进制编码方式储存数组（Array）数据，以节省存储空间，并大大加快文件的加载速度。对于非数组数据，ESS依然以纯文本方式储存，以保证场景结构的可读性。ESS使用的二进制编码方式为Base85编码，其编码的C/C++实现可以参考[这里](https://github.com/ElaraFX/OpenElara/blob/master/home_api/reference_code/elara_encode_array.cpp)

### 模型引用

在您的设计软件/平台中，可能经常出现对某些静态家具模型的引用。为了支持快速的云渲染，您通常希望避免传输这些静态模型到云端的开销。Elara支持`parse2`命令在一个ESS文件中引用另一个ESS文件，类似于C语言中的`#include`预处理器。并且，Elara允许您使用相对路径引用另一个ESS文件，通过在Elara命令行中使用`-scene_searchpath`选项，您可以修改ESS的搜索路径，方便的将本地路径映射到云端的远程路径。

关于`parse2`命令的用法，请看[这里](ESS-Commands#parser)。`namespace`通常与`parse2`一同使用，请看[这里](ESS-Commands#namespace)。关于`-scene_searchpath`的用法，请看[这里](Overrides)。