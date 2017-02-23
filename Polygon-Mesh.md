The node type name of polygon object is "poly", it supports node parameters as below:

```
vector[] "pos_list"
index[] "triangle_list"
index[] "face_counts"
index[] "face_indices"
```

The `pos_list` is the position array of vertices used in the polygon object.

### Triangle Mesh

The `triangle_list` is the index array of triangles, each 3 indices in the array forms a triangle. Each index references a vertex in the position array, or an entry in one array of any other primitive variables of varying storage class.

### General Polygon Mesh

Elara also supports describing general polygons without holes directly. In that case, `triangle_list` should be replaced by two other arrays: `face_counts` and `face_indices`. Note that when `triangle_list` is defined, `face_counts` and `face_indices` will be ignored.

Face counts contain the number of vertices for each face. While face indices are the indices into the position list for each face. The array length of face indices should be equal to the sum of all face counts.

### Attributes

Elara allows attaching any number of primitive variables to a polygon object. When the storage class of a primitive variable is constant, there should be only one data element for the whole object. When the storage class is uniform, users can supply an array of data elements. The array length must be equal to the number of triangles, and each triangle maps to a unique data element in the array. When the storage class is varying, users can also supply an array of data elements. However, the array length must be equal to the number of vertices, and each vertex maps to a unique data element in the array. When the storage class is face-varying, two arrays should be specified: the first array should contain the data elements to be interpolated; the second array should contain indices points into the first array, its length must be equal to the sum of all face counts (for instance, if it’s a triangle mesh, it should be 3 * triangle count).

### Normal Vectors

For example, when users want to specify normal data for a polygon object, they should declare a primitive variable of varying storage class named "N". Elara can recognize a varying primitive variable named "N" as the shading normals. When such an array does not exist, Elara will automatically computes geometric normals for each triangle, and uses them as shading normals.

### Multiple Normals

In some 3D applications, a vertex can have multiple normals, users can specify which normal to be used for each triangle which shares this vertex. In Elara, face-varying primitive variables can be used to support this feature. Similarly, if one vertex has different UVs for different adjacent triangles, it can also be exported as face-varying primitive variables.

### Motion Blur

Note that currently motion blur is only supported for `pos_list`. Users could add motion keys to other array parameters, but these data will not be used.
