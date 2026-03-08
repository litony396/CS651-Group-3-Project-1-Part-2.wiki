## Dockerfile

To create the dockerfile, we go to the working directory of the project and run 'docker init'. This asks us a bunch of questions and we answer as follows:

? What application platform does your project use? Node

? What version of Node do you want to use? 24.13.1

? Which package manager do you want to use? npm

? What command do you want to use to start the app? npx serve .

? What port does your server listen on? 3000
<img width="984" height="833" alt="dockerinit" src="https://github.com/user-attachments/assets/caceb8ca-2468-4a05-8bba-268ccbf2ff3d" />

We modify the compose file a bit to fit what we want. Inside of the compose.yaml we generated, we change the context of the build to '..' and the dockerfile locatino to DockerContainer/dockerfile since we want to store this container in a separate folder per the project spec. Also, we want our application to be able to just input the IP of the EC2 instance later instead of having to put a :3000 after it, so we make port 80 bind to 3000 in the ports section of the compose.yaml.
<img width="551" height="282" alt="composeedits" src="https://github.com/user-attachments/assets/2d682471-97a3-4f2d-867e-d0a216c85a1f" />

Next, we cd into the DockerContainer folder we made and run 'docker compose up --build' (Docker desktop needs to be open).

Then, we just do 'docker login' to authenticate. Then we do 'docker tag <local image name> <username/image name>'. For us this would be 'docker tag dockercontainer-server litony396/cs651proj1:latest'. Then we just do 'docker push litony396/cs651proj1:latest'. The image is now uploaded on DockerHub.
<img width="908" height="454" alt="dockerpush" src="https://github.com/user-attachments/assets/d48887cf-9133-490e-8738-de6c1ac2ec77" />

## AWS EC2 Deployment

### Creating the Task

In the AWS console, go to the ECS Console and then Task Definitions on the left. Then Create a new task.

<img width="100%" alt="taskdefinitions" src="https://github.com/user-attachments/assets/5fae144c-fdd3-45cf-99fb-59b0b1ecf229" />

Give the task a name, set the launch type to Amazon EC2 Instances, OS to Linux/X86_64, network mode to bridge. 
For task size, since we are using a t3.micro EC2 instance, we need to make sure this is small enough that it can run on the machine. The task should not need much power, so we set CPU to 1 vCPU and memory to .5 GB.
Next, set the task execution role to LabRole. Do not set the task role because it requires permissions that our learner accounts do not have access to, so trying to start the task will run into an error.

<img width="100%" alt="taskinfrastructure" src="https://github.com/user-attachments/assets/6c80930e-93a4-4bae-b510-bcc09da7f6a9" />

Next, we have to add the container with our docker image. Give the container a name. Then, we add the image url of the image we uploaded earlier. If this is a private image, we can turn on private registry authentication and give our secret manager's ARN (We show how to create that at the very end since it is not as important to the main process). For the port mappings, set the host port to 80 and container port to whatever the application is listening on. In our case it is 3000 so we set it to that.

<img width="100%" alt="taskcontainer" src="https://github.com/user-attachments/assets/a26cf62c-e04d-4202-b0d2-c61ee27c3441" />

For resource allocation limits, since this is the only container for this task, we can just allocate all the resources for this. So we set the CPU to 1 and memory hard limit to .5 to reflect what we set earlier. We can make the memory soft limit slightly lower at .3 instead. Finally, we turn off log collection since we do not need it and we were having deploying when it was on.
 
<img width="100%" alt="taskcontainer2" src="https://github.com/user-attachments/assets/d30ad69f-031f-42ab-85c0-e72568f14c26" />

Then, you can scroll all the way down and press create at the bottom.

### Creating the Cluster

Next, in the ECS console, go to the clusters section. Then, click create cluster in the top right.

<img width="100%" alt="clusters" src="https://github.com/user-attachments/assets/44dd6b71-d38d-4208-a2de-f932b5afb42b" />

Give it a name and choose a Fargate infrastructure. Then press create at the bottom.

<img width="100%" alt="clustercreate" src="https://github.com/user-attachments/assets/9902f52f-56b2-4cd6-a13d-709213186f05" />

### Creating the EC2 Instance

Go to the EC2 console, then the instances section on the left, and then press launch instance.

<img width="100%" alt="ec2" src="https://github.com/user-attachments/assets/9a2a11a6-69b8-4ce6-b833-a01fd5fc5e01" />

Then, give the instance a name, select an Ubuntu image that is free-tier eligible and uses a 64-bit (x86) architecture. Select a t3.micro instance type since it is free tier eligible.

<img width="100%" alt="ec2ami" src="https://github.com/user-attachments/assets/bfe0e77f-9cbc-4a11-a910-cf6d742f1509" />

Then, use a key pair for the login. For the network settings, create a new security group that allows HTTP traffic from the internet so that we can connect to it later on when the container is deployed. 

<img width="100%" alt="ec2network" src="https://github.com/user-attachments/assets/199ba778-6965-40b3-a71e-83fa8b251cff" />

Then, we have to go into advanced details and set IAM instance profile to LabInstanceProfile so it has the proper permissions.

<img width="100%" alt="ec2IAM" src="https://github.com/user-attachments/assets/f6d2c8b1-443f-43ea-acc6-9bdd332e7f8e" />

Since Ubuntu is not pre-configured with ECS, we will have to download it and start it up in order for it to connect to our cluster. To do this, got to advanced details, scroll all the way to the bottom, then paste this script in user data (generated by Gemini):

```
#!/bin/bash
sudo apt-get update -y
sudo apt-get install -y docker.io

sudo systemctl start docker
sudo systemctl enable docker

sudo docker run --name ecs-agent \
--detach=true \
--restart=on-failure:10 \
--volume=/var/run:/var/run \
--volume=/var/log/ecs/:/var/log/ecs/ \
--volume=/var/lib/ecs/data:/var/lib/ecs/data \
--volume=/etc/ecs:/etc/ecs \
--net=host \
-e ECS_CLUSTER=proj1-cluster \
amazon/amazon-ecs-agent:latest
```

This will install docker, make the appropriate directories which ECS needs, adds our cluster to the ecs.config, then runs the ecs agent.

<img width="100%" alt="ec2userdata" src="https://github.com/user-attachments/assets/eb64ff65-c40d-40a8-b3d7-f879a9083207" />

Now, we can launch the instance.

### Deploying Task
We go to to the cluster we created earlier and go to the task section. Then, we click the button to run a new task.

<img width="100%" alt="create" src="https://github.com/user-attachments/assets/0b759500-6b88-4beb-8191-5d2d3594e992" />

We select the task we created earlier.

<img width="100%" src="https://github.com/user-attachments/assets/e0bbb05b-9df4-416f-be23-df1f1808c2a3" />

Then, we set the compute option to launch type and select EC2. Then we can create the task at the bottom. 
<img width="100%" alt="tasklaunch" src="https://github.com/user-attachments/assets/f0f9739f-783b-49fe-b3cb-5f066a163875" />

Now, we can go to the public IP address of the EC2 instance we made earlier to access our site.

### (Optional) Authenticating with DockerHub with AWS Secret Manager
When creating the task definition, we mentioned that since our Docker image was private we had to upload our DockerHub credentials in the form of an AWS secret in order to authenticate this. To do this, first just go to the AWS secret manager console. Store a new secret by pressing the button at the top right.
<img width="100%" alt="secretconsole" src="https://github.com/user-attachments/assets/c106c733-32ea-42f6-b839-755a1818e37a" />

Then, choose "Other type of secret" and put in key value pairs of (username, actual username) and (password, actual password). Then click next.
<img width="100%" alt="secretcreate" src="https://github.com/user-attachments/assets/700df5fa-f047-4dd1-89ba-b448cc961188" />

Then, give the secret a name.
<img width="100%" alt="secretname" src="https://github.com/user-attachments/assets/447fadc5-39d2-49d8-88b4-17d1a715e7b9" />

Now, you can just click next through the last two screens and the secret is made. The secret ARN listed on its page is used when the task container asks for a secret ARN.
<img width="100%" alt="secretarn" src="https://github.com/user-attachments/assets/d7e93d46-2430-4cc4-aeb4-6a1111afb60f" />
