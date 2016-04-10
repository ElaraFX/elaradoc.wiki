Sometimes, it’s required to run the actual rendering in a thread other than the main thread, in order to avoid blocking the main UIs of user application. This can be done by moving `ei_render_run` call into a separate thread. However, for `ei_render_run` as well as other functions based on dataflow architecture to run successfully, we need to register this user created thread such that Elara can setup thread local storage and various caches properly. Typically, in a separate thread, one should use:

```
ei_job_register_thread();

ei_render_run(MyInstgroupName, MyCamInstName, MyOptionsName);

ei_job_unregister_thread();
```

All calls to Elara functions must be within the scope of `ei_job_register_thread`/`ei_job_unregister_thread` pair.
