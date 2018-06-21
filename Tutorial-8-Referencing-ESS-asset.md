In this tutorial, the file `asset01.ess` is the asset ESS exported using Elara for 3ds Max (Note that it's **IMPORTANT** to avoid exporting the default lights of 3ds Max, you should always select objects and enable `Export Selected`, see [here](http://rendease.com/blog/?p=409) for details)

The file `master.ess` is the master ESS which references the `asset01.ess`.

First, we include the asset ESS and put it in a namespace to avoid name conflicts with other assets:

```
namespace "asset01"
    parse2 "asset01.ess" on
end namespace
```

It's **IMPORTANT** to set an `on` at the end of `parse2` command to ignore rendering the asset ESS (otherwise Elara will render it immediately during parsing)

Then, we instantiate the asset using a new instance:

```
node "instance" "asset01_inst"
	ref "element" "asset01::mtoer_instgroup_00"
	matrix "transform" 0.909645 0.481081 0.0 0.0 -0.481081 0.909645 0.0 0.0 0.0 0.0 1.029025 0.0 0.50564 4.814493 0.0 1.0
	matrix "motion_transform" 0.909645 0.481081 0.0 0.0 -0.481081 0.909645 0.0 0.0 0.0 0.0 1.029025 0.0 0.50564 4.814493 0.0 1.0
end
```

Here we can append a new transformation to the model. Also note that we use `::` to reference nodes within namespace.

Finally, we collect the asset's instance into our scene root:

```
node "instgroup" "mtoer_instgroup_00"
	ref[] "instance_list" 1
		"asset01_inst"
		...
end
```

The rendered image is as follow:

![](referencing_ess_asset.png)

The asset (desk) is placed into the master scene.
