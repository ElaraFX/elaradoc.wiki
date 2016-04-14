Elara has a layered architecture. Each higher layer depends on a lower layer, while the lower layer has no dependency on the higher one. Therefore, a layer can be used without any layers above it.

The lowest layer of Elara is the **platform abstraction layer**. This layer encapsulates all platform dependent functionalities into a set of unified APIs. Any platform which can fully implement this layer should be able to run Elara. This design makes Elara very portable, as currently it can run on Windows and Linux operating systems.

> **Note** Elara only supports 64-bit systems currently, 32-bit systems are considered inefficient and out-of-date.

![](layer_architecture.png)

Based on the platform abstraction layer, there is a fundamental layer called **plug-in system**. Plug-in system enables Elara to dynamically load DSO (**dll** on Windows; **so** on Linux) modules written in C++. A single DSO can contain multiple plug-ins. This layer is currently used to load/evaluate custom geometry procedurals, camera nodes, and light filters.

On top of the platform abstraction layer, there is another fundamental layer called **dataflow architecture**. The dataflow architecture manages all data items and jobs for all layers above it.

Elara does not follow a predefined execution order. In contrast, it’s driven by the dataflow architecture which dynamically executes jobs and tasks, and generates data. For instance, Elara does not tessellate all scene geometry before actual rendering starts. Instead it only creates tessellation jobs during scene pre-processing, and at the first time a ray intersects with the pre-defined bounding box of a tessellation, Elara executes the tessellation job to do the actual tessellation. Thus, Elara does not waste time tessellating geometry which cannot affect the final images.

Based on both plug-in system and dataflow architecture, there is an important layer called **node system**. Node system is the central place where all scene elements get created or edited as nodes. Node system unifies the representation of all scene elements into nodes. A node in this system can be options, camera, output, geometry, material, light, instance, shader, etc.

Using node system directly, users can access all functionalities of Elara. This means users only need to learn one unified set of APIs, instead of one different set of APIs for each feature. This also means when upgrading Elara, we never have to add a new set of APIs for a new feature. We can always expose new features through the node system. This also simplifies our implementation of ESS parser, which only needs to map to the functionalities of node system, instead of mapping to each concrete feature.

On top of node system, there is a higher-level encapsulation called **ESS style APIs**. This layer is only provided for ease of use. Elara itself uses this set of APIs to implement ESS parser.

Besides, based on the node system, there is a **C++ shading system**. This layer is currently used for users to write custom geometry procedurals, camera nodes, and light filters in C++.

Based on the node system, Elara uses **Open Shading Language** as its native shading system. Open Shading Language depends on OpenImageIO for loading texture files, thus Elara also depends on OpenImageIO.

Based on all the layers and modules described above, a renderer is built. A renderer is essentially a combination of an image sampler, a light integrator, and a geometry approximation module. The image sampler controls the sampling and reconstruction of images. The light integrator computes light transfers in the scene to get result for each image sample. The geometry approximation module handles all tessellations of geometric primitives in the renderer. It tessellates polygons into micro-polygons according to user specified quality settings, when the polygons require displacement mapping.

Elara is not a hybrid renderer. It uses pure ray tracing algorithm for image synthesis. It does not use [scanline](https://en.wikipedia.org/wiki/Scanline_rendering) algorithm for primary rays as some other systems do. This is because being hybrid requires extra memory consumption for scanline algorithm, which makes some scenes impractical to render. Also, hybrid rendering introduces extra parameters to tweak, and extra assets/passes to manage, which complicates the production workflow. Finally, having two separate algorithms in a system can cause inconsistency in rendered images.

Elara computes both direct illumination and indirect illumination based on physically-based [BSDF](https://en.wikipedia.org/wiki/Bidirectional_reflectance_distribution_function)s, [BSSRDF](https://en.wikipedia.org/wiki/Bssrdf)s, and phase functions (phase function describes the angular distribution of light scattered from a specific incident ray, and is often used in rendering volumetric effects).

Elara uses a unified Randomized Quasi-Monte Carlo sampling method for all samplings throughout the entire system, including both direct illumination sampling and indirect illumination sampling of BSDFs, BSSRDFs, and volumes.