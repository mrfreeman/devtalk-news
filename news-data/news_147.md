Render's December 23 changelog added a way to wake suspended sandboxes through their public URLs. When a request arrives, Render resumes the sandbox and passes the request to the application once it starts listening on the exposed port. Render Sandboxes is still in public beta and currently runs in Oregon.

Render's documentation says a sandbox can resume within 30 days of suspension. The sandbox keeps its filesystem and exposed ports when it resumes. Requests to a sandbox that is already running do not reset its idle timer, so periodic requests are not a way to keep it warm.

For an on-demand preview environment, measure a request to a health endpoint while the sandbox is warm, then repeat after it has suspended. Set the caller's timeout using the observed resume time and the application's startup time. If the first request can trigger work such as creating a job, give retries a stable request ID so a timeout does not cause the client to create the job twice.

https://render.com/changelog/ssh-access-larger-instances-and-new-sdk-tools-for-render-sandboxes
