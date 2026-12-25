December 24 was the switchover date for Z.ai's GLM-5.3 on Crusoe Serverless Inference. The Crusoe changelog says requests for the old model will run on GLM-5.4 during a 90-day transition. Teams can switch their API calls to zai-org/GLM-5.4 now. Crusoe still lists the separate GLM-5.3-Flash model in its serverless catalog.

The routing change means a service can keep returning successful responses even though the model behind it has changed. For a service that turns support tickets into structured records, replay a sample of tickets against the explicit GLM-5.4 model ID and compare the results with saved GLM-5.3 outputs. Count missing required fields, invalid category values and cases that now get sent for manual review. Those checks reveal changes that an HTTP success rate would miss.

Once those checks pass, update the model ID wherever requests originate, including batch workers and fallback configurations. Track calls that still request the deprecated ID so an infrequently run job does not discover the end of the transition on its next scheduled run.

https://docs.crusoe.ai/updates/2026/
