Elara provides APIs for the client application to directly access its internal frame buffers. These APIs are usually used in combination with the job_finished callback in process.

The job_finished callback will provide the data tag of finished job. User can access this job using dataflow APIs. Most usefully, when the job type is `EI_TYPE_JOB_BUCKET`, it’s an image bucket rendering job, from which we can we frame buffer information.

```
if (ei_db_type(job_tag) == EI_TYPE_JOB_BUCKET)
{
	eiDataAccessor<eiBucketJob> job(job_tag);

	// TODO: Access frame buffers using 
	// job->infoFrameBuffer
	// job->colorFrameBuffer
	// job->opacityFrameBuffer
	// job->frameBuffers
}
```

For example, to access the color frame buffer, which is the main beauty image, we can use:

```
eiFrameBufferCache infoFrameBufferCache;
eiFrameBufferCache colorFrameBufferCache;

ei_framebuffer_cache_init(
	&infoFrameBufferCache, 
	job->infoFrameBuffer, 
	job->pos_i, job->pos_j, 
	job->point_spacing, 
	job->pass_id, 
	NULL);
ei_framebuffer_cache_init(
	&colorFrameBufferCache, 
	job->colorFrameBuffer, 
	job->pos_i, job->pos_j, 
	job->point_spacing, 
	job->pass_id, 
	&infoFrameBufferCache);

eiInt bucket_width = ei_framebuffer_cache_get_width(&colorFrameBufferCache);
eiInt bucket_height = ei_framebuffer_cache_get_height(&colorFrameBufferCache);

for (eiInt j = 0; j < bucket_height; ++j)
{
	For (eiInt i = 0; i < bucket_width; ++i)
	{
		eiColor color;
		ei_framebuffer_cache_get_final(&colorFrameBufferCache, i, j, &color);

		// TODO: Update display at pixel location (job->left + i, job->top + j)
	}
}

ei_framebuffer_cache_exit(&colorFrameBufferCache);
ei_framebuffer_cache_exit(&infoFrameBufferCache);
```

Note that the colors returned by `ei_framebuffer_cache_get_final` are of high dynamic range, which are not guaranteed to be within [0, 1]. If your application does not support high dynamic range data to be displayed, you should clamp/quantize the values on your own.
