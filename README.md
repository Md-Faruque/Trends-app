

Google Docs : https://docs.google.com/document/d/14noaCP8_8HQ3YBXz9yxjalMkyi7mYo1SLOLEcEJFvW4/edit?usp=sharing


Application Deployment
		(Deploy the given React application to a production ready state)

Application:
Clone the below mentioned repository and deploy the application (Run application in port 3000).
Repo URL : https://github.com/Vennilavan12/Trend.git

Docker:
Dockerize the application by creating Dockerfile
Build an application and check output using docker image.
Cloned into the directory and wrote a docker file to build and test if the application is working fine. 
Cloned:

Dockerbuild:





Docker run to port 3000

Output:(testing locally with my ec2 Ip address not running in EKS)



Terraform:
Define infrastructure in main.tf to create VPC, IAM, EC2 with Jenkins, etc.
Use terraform command to provision infrastructure.
Terraform plan :

Terraform apply:

Resources Created:
EC2: via main.tf

VPC: via main.tf




IAM: via main.tf


DockerHub:
Create a DockerHub repository.
Tagged image and pushed it to dockerhub which can be used later in the jenkins pipeline




Dockerhub:




Kubernetes:
Setup Kubernetes in AWS EKS and Confirm EKS cluster is running.

Write deployment and service YAML files – Present in Github repo
Deploy using kubectl via Jenkins.

Application deployed and running in the nodes with which service.yaml created a external load balancer IP


Pods:

Application deployed to EKS and accessible thru ELB IP port 3000

Version Control:
Push the codebase to a Git provider (GitHub).
Pushed all the files to github repo



Jenkins: 
Install Jenkins and necessary plugins (Docker, Git, Kubernetes, Pipeline) for build, push &deploy applications.
Setup Github and jenkins integration using github webhook build trigger for auto build for every commit.
Webhook trigger:

Auto build when commits are pushed to repo 

WebHooks getting delivered

Webhook configuration

Create a declarative pipeline script and pipeline project to build, push & deploy using CI-CD.
Pipeline Script:




Jenkins installed:

Monitoring:
Setup a monitoring system to check the health of the cluster or application (opensource) is highly appreciable. 
Created and installed prometheus and grafana onto a different EC2 machine and using yaml files targeted the EKS load balancer health

Prometheus:




a7d54586383894ad484cd9bfd57c69f0-910747243.ap-south-1.elb.amazonaws.com:3000




