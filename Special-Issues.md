## Special Issue 1

After setting up the EC2 instance, go to Actions -> Image and Templates -> Create Image. Here you can create an AMI for the instance which is then stored in an Amazon S3 bucket. 

<img width="1625" height="565" alt="CreateImage" src="https://github.com/user-attachments/assets/4ada3ffd-969e-4604-a66a-c2482edc33c7" />

From here you can just name the image and then press create at the bottom. This creates an AMI that is an exact "freeze" of the instance as it was when you made it. This means that it will have all the software which we installed on our agent (for example the ECS agent). We can just launch a new instance using this AMI to get the same EC2 instance up and running again when our instance stops running. 

<img width="1049" height="605" alt="AMI" src="https://github.com/user-attachments/assets/3ce9481e-a8e9-4b97-8de0-5d3547316b94" />

The cost of this comes from the fact that it is stored in an Amazon S3 bucket. This means that the cost is in line with the standard rates of an Amazon S3 bucket, which is $0.0023 per GB in your first 50 TB a month for an S3 standard bucket. 