For either node description or node, users can declare array parameters. Each array parameter accepts a reference (actually a tag) to an array.

Array parameter is especially useful for defining geometric primitives. Generally geometric primitives can be seen as a set of arrays. For instance, it’s very common to describe polygon object as a vertex array and an index array (similar to vertex buffer and index buffer in [real-time rendering](https://en.wikipedia.org/wiki/Real-time_rendering)). Array parameter has a storage class. The storage class is used for interpolating array elements when the array is used as primitive variables.

To create, delete, or access an array, users can use the APIs in `<ei_data_table.h>`. `<ei.h>` also provides a simplified set of APIs for easier construction of arrays. Array is referred as `tab` for historical reasons in this set of APIs.
