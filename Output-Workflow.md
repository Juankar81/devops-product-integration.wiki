Output Workflow
We need to check the response when we send data from ProjectManagementAPI to AZD. We will work with Rabbit MQ queues, one for every input (AZD, TFS, etc). Also we will have another AZD Function that will read and manage data from these queues.

![](https://github.com/Juankar81/devops-product-integration/blob/main/src/images/Output_Queue.svg)

[Edit](https://app.diagrams.net/#HJuankar81%2Fdevops-product-integration%2Fmain%2Fsrc%2Fimages%2FOutput_Queue.svg)


