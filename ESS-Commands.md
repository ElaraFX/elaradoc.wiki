There are a few commands essential to rendering introduced in this chapter.

### Render

One can use the command below to issue a rendering of current scene immediately:

```
render "instgroup_name" "cam_instance_name" "option_name"
```

This command renders the sub-scene roots from "instgroup_name", from the camera instance specified by "cam_instance_name", with global option specified by "option_name".

The camera instance must have been attached as either direct or indirect child of "instgroup_name".

### Delete

One can delete a node from the scene using:

```
delete "node_name"
```

Users must guarantee the deleting node is not referenced by any other nodes in the scene, otherwise undefined failures may occur during rendering.

### Parser

An ESS file can parse another ESS file using:

```
parse2 "filename"
```

This makes assembling a large scene with many small ESS files possible. For a more advanced way of assembling a complex scene using procedurals, refer to the chapter on writing C++ procedurals.

> **Note** The parse2 means using the parser for ESS 2.0 format. Support for the legacy ESS 1.0 format is removed from current version of the SDK.

### Namespace

To avoid name conflicts when assembling different ESS files using `parse2` command, Elara supports defining namespace scope as below:

```
namespace "MyNamespace1"
# You can call parse2 here
end namespace
```

You can reference any nodes by name directly within the namespace scope in which it's defined. When out of the namespace scope, to reference a node defined in the namespace scope, you should add `Namespace_name::` prefix to your node. For example, if a node named `MyNode1` is defined in `MyNamespace1`, to reference it outside the scope of `MyNamespace1`, you should use `MyNamespace1::MyNode1` instead.
