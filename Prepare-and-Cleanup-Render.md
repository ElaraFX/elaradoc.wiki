Before calling the `ei_render_run` to start the actual rendering, one must call `ei_render_prepare` in the main thread to prepare necessary resources.

After `ei_render_run` finished the actual rendering and returns, one must call `ei_render_cleanup` in the main thread, which will clean the internal frame buffers of Elara.

