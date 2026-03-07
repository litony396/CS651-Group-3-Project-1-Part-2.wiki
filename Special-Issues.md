## Special Issue 1

After setting up the EC2 instance, go to Actions -> Image and Templates -> Create Image. Here you can create an AMI for the instance which is then stored in an Amazon S3 bucket. 

<img width="1625" height="565" alt="CreateImage" src="https://github.com/user-attachments/assets/4ada3ffd-969e-4604-a66a-c2482edc33c7" />

From here you can just name the image and then press create at the bottom. This creates an AMI that is an exact "freeze" of the instance as it was when you made it. This means that it will have all the software which we installed on our agent (for example the ECS agent). We can just launch a new instance using this AMI to get the same EC2 instance up and running again when our instance stops running. 

<img width="1049" height="605" alt="AMI" src="https://github.com/user-attachments/assets/3ce9481e-a8e9-4b97-8de0-5d3547316b94" />

The cost of this comes from the fact that it is stored in an Amazon S3 bucket. This means that the cost is in line with the standard rates of an Amazon S3 bucket, which is $0.0023 per GB in your first 50 TB a month for an S3 standard bucket. (https://aws.amazon.com/s3/pricing/)

## Special Issue 2

To prevent the IP address from changing, you can use an Elastic IP address Elastic Load Balancer. 

With the Elastic IP address, you just allocate an IP address and can then associate it to your EC2 instance. Whenever that EC2 instance is booted up, it will use that IP address. 
<img width="1644" height="206" alt="ip addreses" src="https://github.com/user-attachments/assets/4bd2091d-6843-4b79-9a4c-cc0429704f43" />

However, as long as you have an IP address allocated, it will always charge you $.005 per hour whether you are using it or not. (https://aws.amazon.com/vpc/pricing/ in IPv4 pricing) While we are able to do this in Learner Lab, it can be risky since we have to restart our learner lab every 4 hours. If we forget to restart it then the IP address will be using our money even though we are not using it, although the cost is not that high so it would still last a while anyway. 

Another way to do this would be to use a Elastic Load Balancer. This distributes incoming traffic over multiple instances but we are allowed to use it for one instance as well. The load balancer will have one elastic IP which you assign to it and your instance will be set to not assign a public IP. Instead the load balancer will address your instance through its private IP. This is possible in learner lab but it is not very good because load balancers are not meant for use for a single instance but instead many instances. This means the price is much higher at $0.0225 per Application Load Balancer-hour (https://aws.amazon.com/elasticloadbalancing/pricing/) and you still have to pay for the elastic IP. So, if we wanted to have a permanent IP address, it would be beetter to just use a single elastic IP we associate with our instance. 


