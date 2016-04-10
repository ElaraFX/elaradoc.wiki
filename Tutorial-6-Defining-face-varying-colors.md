In some 3D DCC (digital content creation) applications, one vertex can have different user data for different faces sharing this vertex, and the user data can be interpolated bi-linearly within each face. This can be directly translated into primitive variables of face-varying storage class in Elara.

Different from other storage classes, face-varying requires two arrays to describe one primitive variable. The first array contains the actual data elements to be interpolated. And the second array contains indices points into the first array. The number of elements of the second array must be equal to the sum of all face counts. For the box in this tutorial, this number should be 24. Elara recognizes the array of indices for a face-varying primitive variable by its name. If the first array of data elements is named “geom_color”, then the second array of indices must be named “geom_color_idx”.

The rendering result of this tutorial looks like:

![](defining_face_varying_colors.png)
