To get the best performance from Elara, make sure to check the items below in your scene data:

The scene check should play an important role in checking invalid scene data, and warning potential performance issues, by checking:

Out-of-range indices in polygon meshes.
NaNs, Infs, Big numbers in polygon mesh data.
Instance matrix has NaNs, Infs, Big numbers.
Excessive amount of overlapped geometry.
Accel falls to very poor performance.
Print global accel bbox.
De-generated triangles.

Highly directional HDR as environment.

Skylight used in interior scene rendering.
GI cache consumes too much memory.

Excessive rays per sample.

Intensive use of non-opaque objects/materials.
Intensive use of IES lights.
Intensive use of mesh lights or emissive objects.
Too many textured lights.
Point light uses more than one sample.
Light sample is too low for area lights.

Non-energy-conserving shaders.

Excessive use of specular (glossy) and reflection (mirror) at the same time.

Non-tiled/mipped textures.

Separate specular/diffuse AOVs are required.