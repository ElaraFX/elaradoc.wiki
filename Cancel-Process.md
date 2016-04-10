To cancel current rendering, one can use:

```
ei_job_abort(EI_TRUE);
```

However, the actual rendering may not stop immediately once this function call returns. To make sure the rendering is safely terminated, one should wait until the thread calling `ei_render_run` exits:

```
ei_wait_thread(MyRenderThread);
```
