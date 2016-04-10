Elara has a layered architecture. Each higher layer depends on a lower layer, while the lower layer has no dependency on the higher one. Therefore, a layer can be used without any layers above it.

The lowest layer of Elara is the platform abstraction layer. This layer encapsulates all platform dependent functionalities into a set of unified APIs. Any platform which can fully implement this layer should be able to run Elara. This design makes Elara very portable, as currently it can run on Windows and Linux operating systems.

Layer|Modules
---|---
Layer 5|ESS Parser
Layer 4|ESS Style APIs, C++ Shading System, OSL Shading System
Layer 3|Node System
Layer 2|Plug-in System, Dataflow Architecture
Layer 1|Platform Abstraction Layer
