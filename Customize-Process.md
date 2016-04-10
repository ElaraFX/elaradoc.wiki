Elara provides a few callbacks for users to customize rendering process. Users can handle various events in these callbacks:

Callback Name|Description
---|---
pass_started|Will be called when a new pass is started, but jobs have not started being processed.
pass_finished|Will be called when job processing is finished or cancelled for current pass.
job_started|Will be called when a single job is about to start running.
job_finished|Will be called when a single job is finished or partially finished (when being cancelled).
info|Will be called to display status messages of job processing.

Users need to create an instance of `eiProcess`, and fill these callbacks. After that, the process can be set as current process for the job manager using:

```
ei_job_set_process(&MyProcess);
```

All callbacks in `eiProcess` must be filled, otherwise this function will fail. It’s also very important to notice that these callbacks may be called simultaneously from different worker threads. Users must handle potential resource sharing issues among multiple threads on their own, when these callbacks are used to update UIs in their applications.
