To get the best performance from Elara, it's very important to check the items below in your scene data:

- Out-of-range indices in polygon meshes.
- NaNs, Infs, Big numbers in polygon mesh data.
- Instance matrix has NaNs, Infs, Big numbers.
- Excessive amount of overlapped geometry.
- Acceleration structure falls to very poor performance.
- Excessively big scene bounding box.
- De-generated triangles.

- Highly directional HDR as environment.

- Skylight used in interior scene rendering.
- GI cache consumes too much memory.

- Excessive rays per sample.

- Intensive use of non-opaque objects/materials.
- Intensive use of IES lights.
- Intensive use of mesh lights or emissive objects.
- Too many textured lights.
- Point light uses more than one sample.
- Light sample is too low for area lights.

- Non-energy-conserving shaders. For example, 3ds Max's Standard.

- Excessive use of specular (glossy) and reflection (mirror) at the same time.

- Non-tiled/mipped textures.

- Separate specular/diffuse AOVs are required.