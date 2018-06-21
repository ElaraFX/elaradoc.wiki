
master.ess
```
namespace "asset01"
    parse2 "asset01.ess" on
end namespace
node "instance" "asset01_inst"
	ref "element" "asset01::mtoer_instgroup_00"
	matrix "transform" 0.909645 0.481081 0.0 0.0 -0.481081 0.909645 0.0 0.0 0.0 0.0 1.029025 0.0 0.50564 4.814493 0.0 1.0
	matrix "motion_transform" 0.909645 0.481081 0.0 0.0 -0.481081 0.909645 0.0 0.0 0.0 0.0 1.029025 0.0 0.50564 4.814493 0.0 1.0
end

node "instgroup" "mtoer_instgroup_00"
	ref[] "instance_list" 1
		"asset01_inst"
......
end
```

![](referencing_ess_asset.png)