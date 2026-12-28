---
title: "AWS questions for beginners, answered simply"
description: "26 short answers for AWS beginners: free plan, IaaS vs PaaS vs SaaS, public vs private subnet, security group vs NACL, ALB vs NLB, S3 vs EBS and more."
permalink: /questions.html
lang: en
alternate: "/ar/questions.html"
---

# AWS questions for beginners, answered simply

Short answers from the [one-hour lesson](index.md), each with the moment in the video where it is explained. Facts that change were checked on 28 December 2026. [العربية](ar/questions.md)

## Cloud basics

### What is cloud computing?

Cloud computing is computing power, storage and databases delivered on demand over the internet, where you pay for what you use. The lesson puts it in one line: don't buy the server, rent the capacity.

In the lesson: [02:08](https://youtu.be/j6G-9dzPNBk?t=128) · Source: [What is cloud computing](https://aws.amazon.com/what-is-cloud-computing/)

### Is the cloud always cheaper than buying a server?

No. A server that runs at full capacity day and night for years can be cheaper to buy. Renting wins when the load goes up and down, because you stop paying for capacity you are not using.

In the lesson: [02:53](https://youtu.be/j6G-9dzPNBk?t=173)

### What is the difference between IaaS, PaaS and SaaS?

The difference is how much you manage yourself. With IaaS (Amazon EC2) you manage the operating system and everything above it. With PaaS (AWS Elastic Beanstalk) you bring your application and data. With SaaS (Gmail) you just use the finished product.

In the lesson: [05:50](https://youtu.be/j6G-9dzPNBk?t=350) · Source: [Types of cloud computing](https://aws.amazon.com/types-of-cloud-computing/)

## Cost and the free plan

### Is the first year of AWS free?

Not for new accounts any more. A new customer gets $100 in credits at sign-up and can earn up to $100 more. The free plan ends after six months or when the credits run out, whichever comes first. The account then closes, and you have 90 days to upgrade before AWS deletes your data.

In the lesson: [09:21](https://youtu.be/j6G-9dzPNBk?t=561) · Source: [Choosing a plan (AWS Billing)](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html)

### Does enabling IAM Identity Center end the AWS free plan?

Yes, if you enable the default organization instance. It creates an AWS organization, which moves a free account to a paid plan, and the free credits expire immediately. **This corrects Lab 0 in the video**, which recommends that step without the warning. If you want to stay on the free plan, turn on MFA for the root user and use an IAM admin user with MFA for daily work.

In the lesson: [18:16](https://youtu.be/j6G-9dzPNBk?t=1096) · Source: [Enable IAM Identity Center](https://docs.aws.amazon.com/singlesignon/latest/userguide/enable-identity-center.html)

### Does AWS Budgets stop my spending?

No. A budget sends you an alert and your services keep running, unless you set up a budget action yourself. The lesson calls it an alarm bell, not brakes.

In the lesson: [10:05](https://youtu.be/j6G-9dzPNBk?t=605) · Source: [Managing your costs with AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html)

### Do I pay for a stopped EC2 instance?

You stop paying for running it, but its EBS disk is still reserved and still charged. When you finish an experiment, delete the resources instead of only stopping them.

In the lesson: [10:39](https://youtu.be/j6G-9dzPNBk?t=639) · Source: [How EC2 instance stop and start works](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/how-ec2-instance-stop-start-works.html)

### What is the difference between On-Demand and Spot Instances?

On-Demand capacity is yours until you stop it. Spot is unused AWS capacity at up to 90% off, but AWS can take it back after a two-minute warning. Use Spot for work that can be interrupted, such as resizing images, and never for a checkout page.

In the lesson: [11:06](https://youtu.be/j6G-9dzPNBk?t=666) · Source: [Amazon EC2 Spot Instances](https://aws.amazon.com/ec2/spot/)

## Regions and Availability Zones

### What is the difference between an AWS Region, an Availability Zone and an edge location?

A Region is a geographic area where your system runs. Inside each Region are several isolated Availability Zones, each with one or more data centers, and spreading across them keeps you available. An edge location keeps copies of your content close to the customer. In December 2026 AWS lists 40 Regions and 127 Availability Zones.

In the lesson: [13:49](https://youtu.be/j6G-9dzPNBk?t=829) · Source: [AWS Global Infrastructure](https://aws.amazon.com/about-aws/global-infrastructure/)

### How do I choose an AWS Region?

Check four things in this order: whether the law lets your data leave the country, how close the Region is to your customers, whether it offers the services you need, and the price.

In the lesson: [14:37](https://youtu.be/j6G-9dzPNBk?t=877)

## Security and IAM

### What is the AWS shared responsibility model?

AWS is responsible for the security of the cloud: buildings, hardware and network. You are responsible for what you put in it: your data, your access permissions and, on EC2, operating system updates.

In the lesson: [19:52](https://youtu.be/j6G-9dzPNBk?t=1192) · Source: [Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/)

### What is the difference between an IAM user, a role and a policy?

A user is a fixed identity for one person. A role is like a visitor's badge: a service or person takes it on when needed and gets temporary credentials. A policy is the document that says what either of them may do.

In the lesson: [21:36](https://youtu.be/j6G-9dzPNBk?t=1296) · Source: [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html)

### What happens when one IAM policy allows and another denies?

The explicit deny wins, always. Everything is denied by default until a policy allows it.

In the lesson: [22:16](https://youtu.be/j6G-9dzPNBk?t=1336) · Source: [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

### What is the difference between CloudWatch and CloudTrail?

CloudTrail records who did what in your account, and when. CloudWatch measures how your systems are running, such as CPU load, and can raise an alarm.

In the lesson: [23:09](https://youtu.be/j6G-9dzPNBk?t=1389)

## Networking and VPC

### What is the difference between a public and a private subnet?

The route table, not the name. A subnet is public when its route table has a route to an internet gateway. Without that route it is private. Put web servers or the load balancer in public subnets and the database in a private one.

In the lesson: [27:27](https://youtu.be/j6G-9dzPNBk?t=1647) · Source: [Internet gateways](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html)

### What does a NAT gateway do?

It lets servers in a private subnet start connections to the internet, for example to download updates, and stops the internet from starting connections to them. It is charged by the hour, so delete it after a lab.

In the lesson: [27:46](https://youtu.be/j6G-9dzPNBk?t=1666) · Source: [NAT gateways](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)

### What is the difference between a security group and a network ACL?

A security group protects an instance and is stateful: if a request is allowed in, the reply goes out automatically. A network ACL protects a whole subnet and is stateless, so you write one rule for traffic in and one for traffic out.

In the lesson: [28:13](https://youtu.be/j6G-9dzPNBk?t=1693) · Source: [Infrastructure security in Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html)

## Compute

### When should I use AWS Lambda instead of EC2?

Use Lambda for short tasks that run when something happens, such as resizing an uploaded image. You pay for execution time only. A standard Lambda function can run for at most 15 minutes, so longer jobs need another service.

In the lesson: [33:36](https://youtu.be/j6G-9dzPNBk?t=2016) · Source: [Configure Lambda function timeout](https://docs.aws.amazon.com/lambda/latest/dg/configuration-timeout.html)

### What is the difference between a container and a virtual machine?

A virtual machine carries a complete operating system, so it is large and takes minutes to start. A container shares the operating system of the server beneath it, so it is much smaller and starts in seconds.

In the lesson: [34:54](https://youtu.be/j6G-9dzPNBk?t=2094)

## Storage

### What is the difference between Amazon S3, EBS and EFS?

S3 stores whole files as objects: images, video, backups. EBS is a block disk attached to a server, for an operating system or a database. EFS is a file system that many servers share at the same time.

In the lesson: [40:44](https://youtu.be/j6G-9dzPNBk?t=2444)

### Do I need a backup if S3 has eleven nines of durability?

Yes. Durability protects you from hardware failure, not from someone deleting a folder by mistake. Turn on S3 Versioning so earlier versions are kept.

In the lesson: [39:26](https://youtu.be/j6G-9dzPNBk?t=2366) · Source: [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)

## Databases

### What is the difference between RDS Multi-AZ and a read replica?

Multi-AZ is for availability: a standby copy in another Availability Zone takes over if the first fails. A read replica is for performance: it serves reads and reports. This describes the one-standby Multi-AZ instance deployment; a Multi-AZ DB cluster has standbys that can also serve reads.

In the lesson: [42:07](https://youtu.be/j6G-9dzPNBk?t=2527) · Source: [Multi-AZ deployments for Amazon RDS](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZ.html)

### Should I use Amazon RDS or DynamoDB?

Use RDS (SQL) for connected data that must be exact, such as orders, payments and inventory. Use DynamoDB (NoSQL) for data you look up by key and whose shape changes, such as shopping carts and sessions.

In the lesson: [42:57](https://youtu.be/j6G-9dzPNBk?t=2577)

## Load balancing and scaling

### What is the difference between an Application Load Balancer and a Network Load Balancer?

An Application Load Balancer works at layer 7: it reads the request and can route by path, which suits websites. A Network Load Balancer works at layer 4: it routes by IP address and port, handles very high connection volumes and supports static IP addresses.

In the lesson: [46:26](https://youtu.be/j6G-9dzPNBk?t=2786) · Source: [Elastic Load Balancing features](https://aws.amazon.com/elasticloadbalancing/features/)

### How much downtime does 99.9% availability allow?

About nine hours a year (8.8). With 99.99% it is under an hour.

In the lesson: [48:04](https://youtu.be/j6G-9dzPNBk?t=2884)

## Certification

### What is in the AWS Certified Cloud Practitioner exam, and is it available in Arabic?

The exam (CLF-C02) has 65 questions in 90 minutes and costs $100. AWS lists Arabic among its languages. This lesson covers the foundation, not the whole exam, so practise and answer questions before you book.

In the lesson: [52:14](https://youtu.be/j6G-9dzPNBk?t=3134) · Source: [AWS Certified Cloud Practitioner](https://aws.amazon.com/certification/certified-cloud-practitioner/)


This is an independent lesson. It is not made, sponsored or endorsed by Amazon Web Services or AWS Academy. AWS and its service names are trademarks of Amazon.com, Inc. or its affiliates. The store is a teaching case and its numbers are illustrative. Prices and offers change, so check the AWS website before you decide anything.
