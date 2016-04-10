This chapter introduces how to setup rendering context for Elara to run.

A rendering context keeps the current states of a renderer. Currently there can only be one global rendering context for a session. If you have multiple views for Elara to render, you can only render each view sequentially.

The code below creates the global renderer using ei_context API, and it destroys the global renderer using ei_end_context API.

```
ei_context();

// Call other Elara APIs here

ei_end_context();
```

All other Elara API calls must be inside the scope of ei_context/ei_end_context pair. The ei_context/ei_end_context pair should not be nested.
