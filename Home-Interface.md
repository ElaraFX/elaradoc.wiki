通常我们建议您的软件支持输出ESS文件格式，然后通过本地调用、或者云端远程调用的方式进行渲染。

对于3ds Max中的家具资产，您可以使用Elara for 3ds Max插件导出为ESS后，在您软件输出的ESS中引用。

如果您希望以C++ API的方式更底层的集成Elara，即不使用Elara自带的命令行程序，可以参考我们的开源项目[OpenElara](https://github.com/ElaraFX/OpenElara)。该项目中的代码是Elara自带的`er`命令行程序，以及`liber_shader`库的源代码。

