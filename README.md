<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Virtual Private Cloud

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-networks-vpc)

**Author:** Nilaksh Pathak  
**Email:** nilaksh2004@gmail.com

---

## Build a Virtual Private Cloud (VPC)

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-networks-vpc_2facf927)

---

## Introducing Today's Project!

### What is Amazon VPC?

Amazon VPC is for organising resources

I created public subnet and organised all my resources inside it

### Personal reflection

This project took me approximately 30 mins

One thing I didn't expect in this project was how easy it was to implement it all

---

## Virtual Private Clouds (VPCs)

### What I did in this step

In this step, I will access and create vpc

### How VPCs work

VPCs are used to keep all resources organised for easy control, maintenance and security

### Why there is a default VPC in AWS accounts

AWS creates a default VPC in each region so users can immediately launch AWS resources without manually configuring networking components. It includes default subnets, routing, security groups, and internet connectivity, making it easy to start using AWS services quickly.

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-networks-vpc_2facf927)

### Defining IPv4 CIDR blocks

An IPv4 CIDR block is a way to describe a range of IPv4 addresses using Classless Inter-Domain Routing notation.

---

## Subnets

### What I did in this step

In this step, I will create subnets, for organising resources inside VPC

### Creating and configuring subnets

A subnet is a logical subdivision of a VPC's IP address range. It allows you to organize resources, control network traffic, and isolate workloads for security and availability purposes.

### Public vs private subnets

A subnet is not public just because it exists in a VPC. It is considered public only when its route table has a route to an Internet Gateway

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-networks-vpc_157c4219)

### Auto-assigning public IPv4 addresses

Once I created my subnet, I enabled auto-assign public IPv4 addresses, as by default IPv4 addresses are private, to make it publicly accessible on the internet it is enabled

---

## Internet gateways

### What I did in this step

In this step, I will connect vpc to the internet gateway

### Setting up internet gateways

Internet gateways are key to making applications available on the internet. By attaching an internet gateway, your instances can access the internet and be accessible to external users.

Instances in public subnets can send and receive traffic from the internet if the subnet route table sends 0.0.0.0/0 to the IGW.
Public IPv4 addresses are needed for direct internet access on EC2 instances.
It turns the VPC into something that can support public-facing resources like web servers and load balancers.

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-networks-vpc_4ae90410)

---

## Using the AWS CLI

### What I'm doing in this extension

Using the AWS CLI to launch your VPC's resources 

### Exploring CloudShell and CLI

AWS CLI is a command-line tool used to manage AWS services from a terminal. AWS CloudShell is a browser-based shell environment in the AWS Console that comes with AWS CLI preconfigured, allowing users to run AWS commands without installing or configuring anything locally.

### Debugging my setup

Due to invalid CIDR block's range

![Image](http://learn.nextwork.org/exuberant_vermilion_joyful_penguin/uploads/aws-networks-vpc_9b2465411)

### Comparing CloudShell vs AWS Console

Compared to using the AWS Console, an advantage of using commands is... An advantage of using the Console is... Overall, I preferred...

---

---
