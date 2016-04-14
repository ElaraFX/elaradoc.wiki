Node system is designed to be a set of context-free APIs. Users need to keep track of the current node which they are editing on their own. This design makes the APIs very flexible, because users can edit multiple nodes simultaneously. However, this did introduce some burdens for tracking current nodes.

Using node system APIs is an advanced way to integrate Elara, but a simplified set of APIs called [ESS Style APIs](ESS-Style-APIs) is also provided for easier integration.

[ESS Style APIs](ESS-Style-APIs)

Most node system APIs are in the header `<ei_nodesys.h>`.

- [Node Description](Node-Description)
- [Node](Node)
- [Array](Array)
- [Create/Edit a Node](Create-Edit-a-Node)
- [Delete a Node](Delete-a-Node)
- [Lookup a Node](Lookup-a-Node)
- [Declare User Parameter](Declare-User-Parameter)
