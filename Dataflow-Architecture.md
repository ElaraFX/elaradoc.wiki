The APIs of dataflow architecture allow users to create any raw data items which will be managed by it, or access any data items. However, when rendering with Elara, users are only suggested to create or delete data items using node system APIs, rather than using dataflow APIs directly. Dataflow APIs are included in the SDK for very advanced users to create their own applications based on the powerful features like lazy evaluation, garbage collection, and job manager of dataflow architecture. Most of the times, users only need to know how to access data items directly using dataflow APIs.

In dataflow architecture, data items are referenced as tags (`eiTag`). Tags are very similar to C++ pointers. However, a tag does not point to the actual memory address of a data item, it points to another data structure which contains additional information of a generic data item. Users should not assume a tag is a pointer, we may change this in future releases of Elara. It’s only safe to use dataflow APIs to access the real content of a data item by tag. For example, when we know the tag of a node, and we want to access the node data, it looks like this:

```
eiNode *pNode = (eiNode *)ei_db_access(tag);

// Access data content that pNode points to here

ei_db_end(tag);
```

The real content is only promised to be valid in the scope of `ei_db_access`/`ei_db_end` pair. Outside the scope, a data can be invalid. Elara will execute the corresponding job to generate the data either for the first time the data is accessed, or for the time the data was flushed out of the cache for memory re-use. `ei_db_access` and `ei_db_end` must be used in pair, forgetting to call `ei_db_end` will cause Elara unable to re-use memory of data items when available memory amount is low.

The `ei_db_access` API only returns void pointer type. Users should cast the return value to the desired type. If you don’t know the data type of a tag, you can use `ei_db_type` API to get the data type by tag. All built-in data types are defined in `<ei_core.h>` and `<ei_common.h>`.

To get the current size of a data item in bytes, you can use `ei_db_size` API.

The SDK also provides an easier way to access data using C++. For example, the C based code above can be translated into:

```
eiDataAccessor<eiNode> pNode(tag);

// * Access members of the data pointer via pNode->...
// * Access raw data using pNode.get()

```

`ei_db_end` will be automatically called when the `eiDataAccessor` object is destructed.
