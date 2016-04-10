To render the scene, you should first compile the OSL shader used in it with:

```
oslc ESS_tutorials/tutorial_1_rendering_a_box/plastic.osl
```

The OSL compiler compiles source file `plastic.osl` into target file `plastic.oso`. By default, the file `plastic.oso` will be saved in the location where the `oslc` executable resides. Thus the `er` executable can find and load the compiled shader when rendering scenes.

To render the scene, use:

```
er ESS_tutorials/tutorial_1_rendering_a_box/box_scene.ess
```

As specified in the ESS file, the rendered image will be saved at `D:/box_scene.0001.png`, and it looks like this:

![](rendering_a_box.png)

It’s usually a good idea not to keep compiled OSO files in the folder that `er` executable resides in. To do that, we can explicitly specify an output filename when compiling:

```
oslc –o ESS_tutorials/shaders/plastic.oso ESS_tutorials/tutorial_1_rendering_a_box/plastic.osl
```

Before running this command, the folder `ESS_tutorials/shaders` must have been created.

Also, we must add this folder as the shader search path to Elara. To do that, add the line below into the `manager.ini` file in the folder of `er` executable:

```
shader_searchpath ESS_tutorials/shaders
```

You can add multiple lines of search paths. They will be used to locate a compiled shader one by one until the shader is found.
