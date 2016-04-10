The job manager is an important component of the dataflow architecture. It’s used to efficiently distribute jobs and tasks to multiple threads. It also provides some management functionalities such as starting or cancelling a process.

The job manager is built on a few concepts:

  - A process is consists of a sequence of job processing runs. These runs together complete a high-level work, such as rendering a single frame. The process is customizable by providing a set of callbacks, to respond to different events during the runs.
  - A pass is a single job processing run. A process may contain a few passes, which run one by one. In each pass, the job manager will try to execute all scheduled jobs, until the global job queue is empty, or it’s cancelled by user. Typically, an image refinement pass in rendering is mapped to a pass in job manager.
  - The work of a pass can be split into multiple jobs. Each job can run in a separate thread, thus jobs must be independent of each other. Elara maintains a global job queue, and all worker threads get their jobs from this queue. Typically, rendering an image bucket is mapped to a job in job manager.
  - A task is also a part of full work, but comparing to job, it’s of finer granularity, and can have dependencies on other tasks. A job can schedule tasks to finish its work. A task can also dynamically schedule new tasks in its execution. Using the task scheduler, one can dynamically create a task dependency graph, and evaluate it. In the example below, task C can dynamically schedule task A and task B during its run, and resume running after task A and task B finished their work.

![](task_dependency.png)

- [Customize Process](Customize-Process)
- [Prepare and Cleanup Render](Prepare-and-Cleanup-Render)
- [Register User Thread](Register-User-Thread)
- [Cancel Process](Cancel-Process)
