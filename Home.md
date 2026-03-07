# Docker Creation and Deployment

## Dockerfile:


## AWS EC2 Deployment:

In the AWS console, go to the ECS Console and then Task Definitions on the left. Then Create a new task.

<img width="1919" height="1079" alt="taskdefinitions" src="https://github.com/user-attachments/assets/5fae144c-fdd3-45cf-99fb-59b0b1ecf229" />

Give the task a name, set the launch type to Amazon EC2 Instances, OS to Linux/X86_64, network mode to bridge. 
For task size, since we are using a t3.micro EC2 instance, we need to make sure this is small enough that it can run on the machine. The task should not need much power, so we set CPU to 1 vCPU and memory to .5 GB.
Next, set the task execution role to LabRole. Do not set the task role because it requires permissions that our learner accounts do not have access to, so trying to start the task will run into an error.

<img width="1919" height="1079" alt="taskinfrastructure" src="https://github.com/user-attachments/assets/6c80930e-93a4-4bae-b510-bcc09da7f6a9" />

Next, we have to add the container with our docker image. Give the container a name. Then, we add the image url of the image we uploaded earlier. If this is a private image, we can turn on private registry authentication and give our secret manager's ARN (We show how to create that at the very end since it is not as important to the main process). For the port mappings, set the host port to 80 and container port to whatever the application is listening on. In our case it is 3000 so we set it to that.

<img width="1919" height="1079" alt="taskcontainer" src="https://github.com/user-attachments/assets/a26cf62c-e04d-4202-b0d2-c61ee27c3441" />

For resource allocation limits, since this is the only container for this task, we can just allocate all the resources for this. So we set the CPU to 1 and memory hard limit to .5 to reflect what we set earlier. We can make the memory soft limit slightly lower at .3 instead. Finally, we turn off log collection since we do not need it and we were having deploying when it was on.
 
<img width="1919" height="1079" alt="taskcontainer2" src="https://github.com/user-attachments/assets/d30ad69f-031f-42ab-85c0-e72568f14c26" />

Then, you can scroll all the way down and press create at the bottom.


