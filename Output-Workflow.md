Output Workflow
We need to check the response when we send data from ProjectManagementAPI to AZD. We will work with Rabbit MQ queues, one for every input (AZD, TFS, etc). Also we will have another AZD Function that will read and manage data from these queues.



