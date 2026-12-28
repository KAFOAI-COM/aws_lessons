---
title: "Transcript: AWS cloud foundations in one hour"
description: "Full English transcript of the one-hour AWS lesson for beginners, by chapter, with links to each moment in the video."
permalink: /transcript.html
lang: en
alternate: "/ar/transcript.html"
---

# Transcript: AWS cloud foundations in one hour

The words of the [English lesson](https://youtu.be/j6G-9dzPNBk), by chapter. The six lab briefings are left out; watch them at the linked times. [العربية](ar/transcript.md)

## The night the site fell

[00:00](https://youtu.be/j6G-9dzPNBk)

**Basel:** Eid night, eight o'clock in the evening. An online store in Dubai, selling electronics and gifts, delivering to Riyadh and Amman. On a normal day, two hundred customers are on the site at the same moment. Tonight, with everyone buying last-minute gifts... they became four thousand. And the checkout page stopped.

**Hala:** And the orders in the carts?

**Basel:** Lost. Not a single order was recorded after eight-ten. And the reason is simple: the website, the database, and the images were all on one server, in a room at the office.

**Basel:** If you were the technical lead at this company, what would your decision be? Buy ten servers? And after Eid... what would you do with them?

**Basel:** The answer is this whole lesson, and I'll say it right now: don't buy the server. Rent it, by the second, and give it back when you're done. That is the cloud. And the biggest company renting it out is called AWS.

**Basel:** I'm Dr. Basel. I teach computer science at the Technological University in Dublin. With me is Hala, a character made with artificial intelligence. Her role today is operations manager at this store, and she'll be asking the questions management actually asks.

**Hala:** I want a system that doesn't go down on Eid night, and a bill I can explain to management.

**Basel:** These are real requirements, and we'll work on them. In less than an hour, we'll move this store onto AWS, one decision at a time. And every decision will fix a problem that caused that night.

**Basel:** And by the end, you'll be able to read this architecture diagram from start to finish, and defend every piece of it in any meeting.

## What the cloud is

[01:36](https://youtu.be/j6G-9dzPNBk?t=96)

**Basel:** Let's start with the simplest question. When you upload a photo to the cloud... where does it go?

**Hala:** To someone else, on the internet. But where exactly? I don't know.

**Basel:** And that's most people's answer, and it's important to correct it, because it's the first question an auditor will ask you: where is the data? The cloud is real data centers, with real addresses: servers, electricity, cooling, and security. You rent part of their capacity, and you choose which country it's in.

**Basel:** And the official definition has become easy: cloud computing means technology resources — compute, storage, and databases — delivered to you on demand, over the internet, and you pay for what you use.

**Basel:** And what does 'what you use' look like? Look at the meter. We start a server... the meter starts. We add storage... it runs faster. A database... faster still.

**Basel:** Now the rush is over. We turn off the database. We turn off the storage. And we turn off the server. The meter stopped. And remember this sentence: don't buy the server... rent the capacity, and pay only for what you use.

**Hala:** Wait a moment. If I rent every month... isn't that more expensive than buying once?

**Basel:** A fair question. And the answer isn't always what you'd expect. If your server ran at full capacity, day and night, for years... buying could actually be cheaper.

**Basel:** But look at the store's load: ten servers in the Eid season, and two the rest of the year. If it bought the ten, eight of them would sit idle most of the year, while it pays their price, their electricity, and their maintenance.

**Basel:** And this isn't a price problem. It's a guessing problem. Before the cloud, you had to guess: how many customers will come? Guess too much, and your money is wasted. Guess too little... and the site goes down.

**Basel:** The cloud removes the guessing. You grow when you need to, and you shrink when you don't. And the big fixed expense becomes a variable expense, based on your usage.

**Basel:** And there are other advantages: instead of waiting weeks for a server to arrive, it's ready in minutes. You can open in another country without travelling. And you don't hire anyone to guard the equipment room.

**Basel:** And there's an advantage many people overlook. AWS buys hardware for millions of customers, so it buys it far cheaper than you could, and part of that saving comes back to you. This is what's called economies of scale.

**Hala:** So our team works on the store... not on maintaining the hardware.

**Basel:** Exactly. And that's a formulation that works in a presentation to management. The first piece of the map: done.

**Basel:** Before we continue: an exam-style question. An application whose load goes up and down. Why is AWS cheaper for it than a data center? Because the bill is monthly? Or because the server runs only when we need it?

**Basel:** The second one. And the keyword: goes up and down. Whenever you see it in a question, think: on demand.

**Hala:** Quick activity! Our store has servers in the office, and uses AWS only in the seasons. Is that Public Cloud, Private Cloud, or Hybrid Cloud? Pause the video and answer.

**Basel:** The answer: Hybrid Cloud. Part with you and part in the cloud, and the two work together.

## Who manages what: IaaS, PaaS, SaaS

[04:57](https://youtu.be/j6G-9dzPNBk?t=297)

**Basel:** Management approved the move. The team opened AWS for the first time... and found more than two hundred services. Where do we start?

**Basel:** Before you choose any service, ask one question: how much do I want to manage myself? And its answer has three levels.

**Basel:** Think of it like the store itself. You rent an empty server, and build everything yourself. Or you take a ready platform, and put your code on it. Or you subscribe to a ready-made store, and start selling. In all three cases you have a store. The difference: who manages what's underneath.

**Basel:** Look at the diagram: every program is built on top of layers. At the bottom, hardware and networks. Above them virtualization, then the operating system, the runtime environment, the application, and the data.

**Basel:** The first level, IaaS, Infrastructure as a Service. AWS handles the hardware and the virtualization — the orange. And the rest is on you — the blue. Like the EC2 service: an empty server, and you're responsible.

**Basel:** The second, PaaS, Platform as a Service. Here AWS also takes the operating system and the runtime environment. Yours is your application and your data, only.

**Basel:** And the third, SaaS, Software as a Service. You open it and use it, like Gmail. But look at the top: the data stayed blue. The higher you climb in the stack... the less you manage yourself.

**Hala:** Done, SaaS is the best thing! The least work. Right?

**Basel:** Partly right. The less your responsibility, the less your control. If you want a checkout page built to your specifications, the ready-made store might not allow it. The rule: start with the easiest, and go down a level only when you have a reason.

**Basel:** There's still a second question: where will this system run?

**Basel:** The first model: everything in the cloud. Your data center moves completely, and no device stays with you. A new company starting from zero? That's usually its choice.

**Basel:** The second model: private, inside the company. The hardware is yours, and the door is locked. Full control... and full responsibility.

**Basel:** And the third: the hybrid model. Sensitive data stays with you, and the cloud helps you at rush times, with a secure link between them. So there isn't one cloud for everyone. Choose the model that suits your data.

**Hala:** The bank wants the hybrid. And a new store... everything in the cloud.

**Basel:** Correct. And how do you work with AWS? In three ways: a web interface, the Management Console, a command line, the Command Line Interface, and from inside your code. And all three reach the same services.

**Basel:** And a note for anyone working in a large organization: moving to the cloud is not the IT department's decision alone. There's training, finance, security, and operations. And AWS built a complete framework for this called the Cloud Adoption Framework.

**Hala:** And who's the most important one among them?

**Basel:** The business owner, because he's the one who connects the project to a goal. And most cloud projects don't stumble on technology alone. They stumble when people don't know why their work changed.

**Hala:** My turn to ask. Three services: Gmail, Amazon EC2, and AWS Elastic Beanstalk. Which one is IaaS, which one is PaaS, and which one is SaaS?

**Basel:** Amazon EC2 is IaaS: you manage the operating system and everything above it. AWS Elastic Beanstalk is PaaS: you upload the code and the rest is on them. And Gmail is SaaS: you just use the service.

## The bill: how you pay on AWS

[08:38](https://youtu.be/j6G-9dzPNBk?t=518)

**Basel:** Now we move to what worries organizations most in the cloud. Not the technology... the bill.

**Basel:** The bill has three sources. Compute: how long the server ran. Storage: how much space you reserved. And data transfer: how much went out from you to the internet.

**Basel:** All of them pass through one meter, and the meter writes the bill line by line. Twelve euros of compute, three of storage, five of data transfer. The total is twenty. And these numbers are an example, not AWS prices.

**Basel:** Then comes the stamp of the free tier, the Free Tier... and the lines it covers become zero. Stop guessing capacity, and replace the fixed expense with a variable expense.

**Basel:** And pay attention to this point, because it changed: many lessons on the internet, including my old lessons, say the first year is free. That is no longer true.

**Basel:** Today, the new customer gets credit of up to two hundred dollars: one hundred as soon as he signs up, and one hundred when he tries certain services. And the free plan runs for up to six months, or until the credit runs out. Whichever comes first.

**Basel:** And when the free plan ends, the account is closed. And you have ninety days to upgrade to a paid account before your data is deleted. So write down that date.

**Hala:** I set a budget in AWS: five hundred dollars a month. So we won't exceed it.

**Basel:** Unfortunately, no. The AWS Budgets service sends you an alert: 'You've reached the five hundred.' And after that... the services keep running. The alert is an alarm bell, not brakes. Unless you yourself set up an action that stops them.

**Hala:** So the bell rings... and the bill keeps growing?

**Basel:** That's why the first step in your new account is: a small budget, and an alert to your email. And the second step: when you finish an experiment, delete the resources you created.

**Basel:** Do I turn the server off... or delete it? Is there a difference?

**Basel:** There is. A server that's turned off, you don't pay for running it. But its disk is still reserved... and you pay for it. And in companies, this is one of the biggest sources of waste: an experiment server was turned off, and nobody deleted its disk.

**Basel:** And how do you pay less? If you know you'll use the server for a year or three, commit to it, and you get a big discount. These are called Savings Plans and Reserved Instances.

**Basel:** And if your work can tolerate stopping suddenly, take Spot: unused capacity at AWS, at a discount of up to ninety percent. But they can take it back from you... after a two-minute warning.

**Hala:** So the checkout page... no. But resizing images? Yes, that's fine, it can stop and come back.

**Basel:** Exactly. And before you build any system, calculate its cost on the AWS Pricing Calculator. And after you build it, monitor it on Cost Explorer. The first is for estimating, the second for accounting.

**Basel:** And when you compare the cloud with your own machine, compare correctly. Not the machine's price against the AWS bill. Add the electricity, the cooling, the space, the maintenance, and the staff time. This is called the total cost of ownership, TCO.

**Hala:** So the server in the office... isn't free.

**Basel:** Exactly. Add to it as well the Eid night sales that were lost. The cost of downtime is part of the cost.

**Basel:** And if you end up with more than one account — an account for the real store and an account for experiments — there's AWS Organizations: it gathers them under one roof, and one bill.

**Basel:** And the last line on the bill: support. The basic level is free. Above it are paid plans, the first of which is Business Support Plus. And if you're studying from an old book, there's a plan called Developer. It ends at the start of twenty twenty-seven.

**Hala:** And now the bill activity. Open calculator.aws, and put in: two Linux servers on Amazon EC2, one hundred gigabytes on Amazon S3, one Load Balancer, and a MySQL database on Amazon RDS. How much comes out per month?

**Basel:** I won't give you a number, because prices change. What matters is to try one thing: change the payment from On-Demand to a one-year commitment with no upfront payment, and see the difference in the total. That difference is the price of commitment.

## Regions and Availability Zones

[13:02](https://youtu.be/j6G-9dzPNBk?t=782)

**Basel:** The store expanded, and started shipping to Europe. And the support team started getting the same complaint from Dublin: the page is slow.

**Hala:** Let's make the server bigger. The fastest solution.

**Basel:** A bigger server won't help if the problem is distance. The request has to travel... and come back. And that time is called latency.

**Basel:** So the question isn't only how strong the server is. The question is: where is it located?

**Basel:** AWS is spread around the world. Every point here is called a Region. Virginia, Ireland, the Emirates, Tokyo. These are eight of them, and the full count today is close to forty.

**Basel:** And each Region is isolated from the others. Meaning your data doesn't move from one Region to another, unless you decide it does.

**Basel:** Let's zoom in on one: Ireland. From the inside, the Region is not one building. It's at least three Availability Zones. Each one has one or more data centers, with independent power and an independent network.

**Basel:** And now... the power went out at an entire Availability Zone. The customers moved over to the other two. If a whole building fails... your application keeps running.

**Hala:** So just being on AWS... my site can never go down!

**Basel:** That's the most dangerous sentence in this whole lesson. If you put one server, in one Availability Zone, and it goes down... you go down with it.

**Basel:** AWS gave you three independent locations. But you are the one who has to spread your system across them. The protection is available. It's not automatic.

**Basel:** And how do you choose the Region? First, the law: is your data allowed to leave the country? Then distance: where are your customers? Then: is the service you want available there? And finally the price, because it differs.

**Basel:** Let's apply that to the store. Customer data? We check the country's law. Most customers? In the Emirates, Saudi Arabia, and Jordan. So we choose a Region close to them, and then we check the services and the price.

**Hala:** And if the customers are everywhere? Do I open in forty Regions?

**Basel:** No, the cost and the management become difficult. There's a smarter solution: Edge Locations. Hundreds of points around the world that keep a copy of your images and videos close to the customer. And the service is called Amazon CloudFront.

**Basel:** The product image travels from the source once. After that, customers in Dublin take the copy saved in Dublin, until its period expires. So the page becomes faster, and the load on your servers becomes less.

**Basel:** Exam question: Amazon CloudFront delivers content quickly from where? From the Regions? From the Availability Zones? Or from the Edge Locations?

**Basel:** From the Edge Locations. And summarize it like this: the Region is where your system runs. The Availability Zone is how it stays available. And the edge is how it arrives fast.

**Hala:** Question: our customers are in the Emirates and Saudi Arabia. Before we choose a Region, what's the first thing we check? And how many Availability Zones do we need at a minimum?

**Basel:** First, the law: is the data allowed to leave the country? After that, closeness to the customer, then the availability of the services you need, then the price. And the Availability Zones: at least two, so if one goes down, the other stays running.

## Lab 0: open and secure your account

[16:29](https://youtu.be/j6G-9dzPNBk?t=989)

**Basel:** Explanation alone isn't enough. And before any lab, you'll need an account. This is Lab Zero. And it's built on the official AWS lesson: Setting Up Your AWS Environment. Three stages, and about half an hour. Open your machine, and work with me step by step.

**Hala:** So we've finished the talking... and the work has begun?

**Basel:** Stage one: creating the account. And pay attention from the first screen: AWS now shows two ways to sign up. Choose 'Sign up for AWS (advanced)', not the quick sign-up with an AWS Builder ID, because the quick account doesn't let you create Users who sign in to the Console, and that's required in the first lab. After that, you enter your email and the account name, and create a password for the root user. Then the account type, personal or business, a payment method, and verifying your identity. And choose the free plan we explained.

**Basel:** After signing in, you arrive at the AWS Management Console, and the home page is called Console Home. Three things you must know where they are. The search bar at the top: you type the service name and you reach it. The Region menu, in the corner: you choose where your resources will work. And the Favorites: you pin the services you use a lot.

**Basel:** And always pay attention to the Region menu. A common beginner's mistake: he creates a server in one Region, then opens a second Region, and can't find it. The resources didn't disappear. He's searching in the wrong Region.

**Hala:** Like someone looking for his car in the mall parking... but on the wrong floor!

**Basel:** Stage two, and it's the most important: securing the account. First, enable multi-factor authentication, MFA, on the root user. Then stop using it for daily work.

**Basel:** Second, create an administrative user for your daily work, through the IAM Identity Center service. And enabling it enables AWS Organizations along with it, and that's expected. You create the user, give it administrator permissions, and a special sign-in link reaches you. From today, you sign in from this link, not with the root account.

> **Correction:** if you are on the AWS free plan, do not enable IAM Identity Center the way the video shows. It creates an AWS organization, which moves you to a paid plan and ends your free credits ([AWS documentation](https://docs.aws.amazon.com/singlesignon/latest/userguide/enable-identity-center.html)). Use MFA on the root user and an IAM admin user with MFA instead.

**Basel:** Stage three is optional: the command line, the AWS CLI, version two. You install it on your machine, and connect it to the same administrative user: you give it the sign-in link, the Identity Center Region, and you name the profile. And after that you manage AWS with commands, without permanent keys stored on your machine.

**Basel:** And I'll add a fourth step of my own, before you create any resource: a budget with an alert in AWS Budgets. A small amount, and an alert to your email. Remember: the alert is an alarm bell, not brakes.

**Hala:** And if I finish the experiment... do I leave everything running?

**Basel:** No. The lab rule: every resource you created, delete it when you finish. And check the Billing page before you close the browser. A successful lab ends with a clean account, and a zero bill.

## Security: IAM and shared responsibility

[19:28](https://youtu.be/j6G-9dzPNBk?t=1168)

**Basel:** Three o'clock in the morning. An email to the store team: your customers' names, their numbers, and their addresses... published on the internet.

**Hala:** AWS was hacked?

**Basel:** AWS was not hacked. One of the team members was preparing a report, put the customers' file in Amazon S3... and opened it to the public so he could share it quickly. So who is responsible?

**Basel:** Here is the most important idea in all of security: the Shared Responsibility Model. AWS is responsible for the security of the cloud itself: the buildings, the hardware, and the network. And you are responsible for the security of what you put inside it: your data, your passwords, and who gets in.

**Basel:** The matter is like an office lease in a commercial tower. The tower's owner is responsible for the building and its security. And the tenant is responsible for locking his office... and for who holds its key.

**Basel:** Quick test. Updating the operating system on an EC2 server: on you, or on AWS?

**Hala:** On AWS! The machine is their machine.

**Basel:** The machine is their machine. But the operating system inside the server is your responsibility. Remember the diagram: in IaaS, the operating system is blue. Meaning the update is on you. And if it's neglected, the vulnerability stays open.

**Basel:** Who gets in? As soon as you open an account, you get a key that opens everything: the root user. It can delete everything, and close the account.

**Basel:** So you do three steps, on the same day. You enable two-step verification on it, Multi-Factor Authentication, MFA. You create a second, administrative user, an Admin User, for your daily work. And you keep the root credentials in a safe place, and you only go back to them when necessary.

**Basel:** And the service that manages access is called IAM. And it has four words: the User, one person. The Group, people whose work is the same. The Policy, a document that defines what's allowed. And the Role...

**Hala:** And the Role? What's its difference from the User?

**Basel:** The user has a fixed identity. The role is like a visitor's badge: a service or a person takes it at work time, and its validity ends automatically. There's no fixed password to steal.

**Basel:** And this is the most important practical rule: never write AWS keys inside the code. Ever. The server needs to read a file? Give it a role.

**Hala:** And a customer service employee? Give him all the permissions, so he doesn't bother me.

**Basel:** An employee whose work is viewing orders — why should he be able to delete the database? And if his account is stolen? The rule is called least privilege: everyone takes only what his work needs. Only.

**Basel:** And IAM's logic is like this: everything is denied, until you allow it. And if one policy said explicitly denied, and another policy said allowed... the explicit deny wins. Always.

**Basel:** And there's still encryption. The data stored on the disk, and the data moving across the network. The first one's keys are in the AWS KMS service, and the second is the lock symbol you see next to the website's name.

**Basel:** And if the store's customers sign in, don't build the password system yourself. The Amazon Cognito service handles registration and sign-in, even sign-in with a Google account.

**Basel:** And there's an attack that doesn't need a password at all: millions of fake requests to your site, until it stops serving. It's called DDoS. And the AWS Shield service, in its basic version, is running on your account... at no extra cost.

**Basel:** And who did what, and when? The CloudTrail service records the operations on your account. Meaning when someone opens the customers' file to the public... his name is written down.

**Basel:** And AWS Config answers a second question: what did the settings look like yesterday, and what changed today? And if the auditor asks you for AWS's security certificates, you download them from AWS Artifact.

**Hala:** So we know who opened the file, and when, and we close it in minutes.

**Basel:** And that is exactly the incident response plan: we discover, we stop, and we treat the cause. The fifth piece: done.

**Hala:** Activity: who is responsible? One: guarding the data center building. Two: updating the operating system on Amazon EC2. Three: who can open our files in Amazon S3.

**Basel:** The first is on AWS. The second and third are on you. AWS protects the cloud itself, and you protect everything you put in it.

*[Lab instructions, in the video at [24:08](https://youtu.be/j6G-9dzPNBk?t=1448)]*

## Your private network: VPC

[24:56](https://youtu.be/j6G-9dzPNBk?t=1496)

**Basel:** Now we reach the core of the lesson: the network. The architecture diagram you saw at the beginning — now we'll build it step by step.

**Basel:** First, a question: a database with the customers' names, their addresses, and their orders. Where do you put it?

**Hala:** On the same server, but with a very strong password.

**Basel:** A strong password is necessary, but it isn't enough. It's better that there be no road to it at all. If the internet can't see the database... it can't attack it directly.

**Basel:** And before the diagram, one minute about addresses. Every device on the network has an address, an IP, just as a building has a number on the street. And the network has a range of addresses, just like the whole neighbourhood.

**Basel:** And we write it like this: ten, zero, zero, zero, slash sixteen. And the number sixteen defines the size of the range: the smaller it is, the bigger the range. Slash sixteen means more than sixty-five thousand addresses.

**Hala:** Sixty-five thousand addresses... for one store?

**Basel:** Private addresses carry no fees, so take space that's enough for growth. And pay attention to two points: the network's main address can't be changed later, and don't choose the same addresses as the office network, because you might connect them together.

**Basel:** That's why we start from a private network of your own, called a Virtual Private Cloud, abbreviated VPC. You drew its boundaries, and nobody enters it except with your permission.

**Basel:** Inside it, the first section: a Public Subnet. This is the store's front, and the internet reaches it. And we put a Web Server in it, on EC2.

**Basel:** In front of it, the Load Balancer. Its definition: a service that receives customers' requests and distributes them across the healthy servers, so that one server doesn't carry the whole load.

**Basel:** Below, a Private Subnet. It has no direct road from the internet. And inside it, the database: the customers and the orders. The Web Server reaches it... and the internet does not.

**Basel:** And now Eid night came back. The rush rises... and the Auto Scaling group adds a second server automatically. One request: from the customer, to the balancer, to the server, to the database. A complete journey... inside your private network.

**Hala:** Now I can explain it to management. Every piece has a reason.

**Basel:** And that's the point. And before the meeting, we fix three details the engineers will ask about.

**Basel:** What makes the network public? Not its name. What makes it public is a road written in the Route Table, pointing to the Internet Gateway. Is there a road? Public. Isn't there? Private.

**Basel:** The database needs to download an update from the internet. And it has no direct road. What's the solution?

**Basel:** A NAT Gateway. It allows the servers in the private network to start a connection towards the internet, and doesn't allow the internet to start a connection towards them. Outbound connection only.

**Basel:** And the last detail: protection. You have two levels. The Security Group, at the level of each server. And the Network Access Control List, the Network ACL, at the level of the whole subnet.

**Hala:** Why two? Isn't one enough?

**Basel:** Because the way they work is different. The Security Group remembers the connection state: you allowed the request in, it allows the reply out automatically. And the second doesn't remember state, so you have to write it a rule for entering, and a rule for leaving.

**Basel:** And what is a Port? Imagine the server is a port — a harbour — with numbered berths. The ship carrying wood goes to berth number two, because it's equipped for wood. And the ship carrying oil must go to berth number thirty-three, because that's the one equipped for oil. Meaning the ship's cargo is what determines the berth number. And it's the same story between the customer and the server: the type of request is what determines the port number. Start with the Security Group, and open only what you need. For the website: the secure web port, four hundred and forty-three. And for the database: from the Web Server, only.

**Basel:** And the company that has an office and wants to connect it to this network? It has two options. An encrypted tunnel over the internet, a VPN: quick to install, and its cost is lower. Or a private line dedicated to it, AWS Direct Connect: more expensive, and it needs time, but its performance is stable.

**Hala:** The bank we said was hybrid... takes the private line.

**Basel:** A correct conclusion. And if you have more than one private network, you can connect them together, and the names to look for are: VPC Peering for two networks, and Transit Gateway when they become many.

**Basel:** And the last piece in the network: the name. The customer doesn't memorize numbers; he memorizes the store's name. And that's the work of the Domain Name System, abbreviated DNS. And it's like the contacts list in your phone: you save the name with the number, you call by the name, and the phone is what brings the number. And the DNS service at AWS is called Amazon Route 53: you give it the website's name, it gives you its address.

**Basel:** And its function isn't limited to that. It checks your site continuously, and if the primary copy doesn't answer, it directs the customers to the backup copy. And it can direct each customer to the Region closest to him in terms of latency.

**Basel:** And why is it called fifty-three? Because that's the port number for the names service, DNS. Like the berth number in the harbour example.

**Hala:** Network question: the database server... do we put it in the Public Subnet or the Private Subnet? And if it needs to download an update from the internet, where does it go out from?

**Basel:** In the Private Subnet, so nobody reaches it from the internet directly. And if it needs to go out to the internet, it goes out through the NAT Gateway: a one-way door, for exiting only.

*[Lab instructions, in the video at [31:01](https://youtu.be/j6G-9dzPNBk?t=1861)]*

## Compute: EC2, Lambda and containers

[31:48](https://youtu.be/j6G-9dzPNBk?t=1908)

**Basel:** The Web Server in the diagram, we said it's EC2. Now let's study it in detail.

**Basel:** When you run an EC2 server, you answer a few questions. Which system image? That's called an AMI, a ready copy containing the operating system. And which size? Meaning how much processor and how much memory.

**Basel:** And the size's name has a meaning: t3.large. The 't' is the family. The three is the generation. And 'large' is the size. And each family has a use: there's one for general use, one for compute, and one for memory.

**Basel:** And you also answer: in which network do we put it? Which Security Group? And which Role? And all of these concepts have passed with us.

**Basel:** And there's an important field many people skip: User Data. You write commands in it, and the server executes them as soon as it starts: install a Web Server, put a copy of the site, run it. And with that, every new server comes out identical to the next.

**Hala:** Let's take the biggest size, for Eid night.

**Basel:** This is a habit inherited from the days of purchased servers: you bought for five years, so you took the biggest. Not here. Start small, monitor it, and make it bigger when it needs it. In minutes.

**Basel:** And the server has a life cycle: it runs, it stops, or it's deleted. Stopping means you run it again and find your disk. Deleting is final, and usually the main disk is deleted with it. So read the option carefully before confirming.

**Basel:** But the most important question: do you even need a server at all?

**Basel:** The product team uploads an image for every new product, and the image is large. It has to be resized before it's displayed. The process takes two seconds, and repeats ten times a day.

**Hala:** Twenty seconds a day... and I pay for a server twenty-four hours?

**Basel:** And that's exactly the case for AWS Lambda. You give it the code, only. When an image arrives, it runs, resizes it, and stops. And you pay for the execution time only.

**Basel:** And the first million requests a month are free. But it has a limit: fifteen minutes maximum for a single execution. So if your task takes an hour, it's not the suitable choice.

**Hala:** They call it 'serverless'. So there are no servers?

**Basel:** There are servers, but AWS is the one managing them: the updates, the scaling, and the failures. You're responsible for the code and its permissions.

**Basel:** And between the two, there are Containers. The problem they solve is known to every developer: the application works on my machine, and doesn't work on the server. Because the language version is different, or a library is missing. The container solves it like this: you put the application, and everything it needs with it — the libraries and the settings — in one sealed box. Like a shipping container in the harbour: its size is standard, so any ship and any crane can handle it, whatever is inside it. And likewise the software container: it works the same way on your machine, on the server, and in the cloud. And the well-known tool for building it is called Docker.

**Basel:** And what's the difference between it and the virtual server, the Virtual Machine? The virtual server carries a complete operating system, so its size is in gigabytes, and it needs minutes to start. The container shares the operating system of the server beneath it, so its size is much smaller, and it starts in seconds. And when you have a hundred containers, you need a system to manage them: run them, distribute them, and replace the ones that fail. Either Amazon ECS, or Amazon EKS if your team works with Kubernetes. And if you don't want to manage the servers beneath them, there's AWS Fargate.

**Basel:** And some teams have the website's code, and don't want to manage these details. For them there's the AWS Elastic Beanstalk service: you give it the code, and it prepares the servers, the balancer, and the scaling.

**Basel:** So how do you choose? You want full control? EC2. A short task that runs when an event happens? Lambda. An application divided into containers? ECS or EKS.

**Basel:** Exam question: a developer has code in the Java language, and wants the site to run quickly, without preparing the servers himself. What does he choose?

**Basel:** Elastic Beanstalk. The keyword: he has the code, and doesn't want to prepare the servers.

**Hala:** Compute activity: every time a customer uploads an image, we want code that resizes it, and it takes only two seconds. Do we run Amazon EC2 for it all day, or AWS Lambda?

**Basel:** AWS Lambda. The code runs only when needed, and you pay for the running time. A server running all day for a task that lasts two seconds is waste.

*[Lab instructions, in the video at [36:33](https://youtu.be/j6G-9dzPNBk?t=2193)]*

## Storage: S3 and EBS

[37:18](https://youtu.be/j6G-9dzPNBk?t=2238)

**Basel:** The store has three types of files. The server's own files, changing every moment. And the product images, thousands of images. And the invoices of the old years, which we must keep for auditing.

**Basel:** And for each type, a service. The server's files on Amazon EBS: a disk attached to the server, fast, with the operating system on it.

**Basel:** But pay attention: the disk exists in one Availability Zone. So we take a copy of it, called a Snapshot. And it's a picture of the disk at a specific moment in time, like a screenshot of a WhatsApp conversation: it preserves the conversation as it was at that moment, even if it changed or was deleted afterwards. And if something happens to the disk, we make a new one from the picture, even in another Availability Zone.

**Basel:** And the product images on Amazon S3. You put any file in it: images, video, backups. The file is called an object, and the store is called a bucket. And a single object can reach fifty terabytes.

**Basel:** And here we must understand two types of storage. The first: block-level storage, and that's EBS. The file is divided into small equal blocks. If you change one letter in a file whose size is a gigabyte, only the block containing the letter changes. The second: object-level storage, and that's S3. The whole file is one object, with metadata about it. If you change the same letter, you have to upload the whole file again. So blocks are for data that changes constantly, like the operating system and the database. And objects are for files that are stored whole and read whole, like images, video, and backups.

**Basel:** And S3 has a use many people overlook: it can host a complete website, if its pages are static. Without any server. A page like 'Eid offers coming soon', for example.

**Hala:** And if a file is lost?

**Basel:** S3 is designed for durability, called eleven nines: ninety-nine, point, and after it nine nines. Meaning if you stored ten million files, you're expected to lose one file... every ten thousand years.

**Hala:** Done, I don't need a backup!

**Basel:** Durability protects you from hardware failure. It doesn't protect you from human error. If a team member deletes the images folder, it gets deleted. That's why there's a setting called Versioning: it keeps the previous versions when you modify or delete.

**Basel:** And remember the customers' file that was leaked. Today, new stores are closed to the public from the moment they're created. So any opening to the public... will be a deliberate decision, recorded in its owner's name.

**Basel:** And the old invoices on S3 Glacier. An archive, very cheap. But there's a trade-off: the cheaper it is, the more you wait. From a type that opens in fractions of a second, to a type that needs twelve hours.

**Basel:** And the advantage is that you write the rule once: after a month, move the file to the cheaper class. After a year, to the archive. And S3 carries it out automatically.

**Basel:** And one case remains: ten servers need the same folder at the same moment. That's Amazon EFS, a shared file system, and it expands automatically.

**Hala:** Three things and three services: the product images, the database's Disk, and files that more than one server shares. Distribute them across Amazon S3, Amazon EBS, and Amazon EFS.

**Basel:** The images on Amazon S3, because it's Object Storage. The database's disk on Amazon EBS, because it's Block Storage. And the shared files on Amazon EFS: one file system that more than one server shares.

*[Lab instructions, in the video at [40:57](https://youtu.be/j6G-9dzPNBk?t=2457)]*

## Databases: RDS and DynamoDB

[41:31](https://youtu.be/j6G-9dzPNBk?t=2491)

**Basel:** The images are in the store. And the orders? Who ordered, what he ordered, and whether he paid or not. That needs a database.

**Hala:** Let's install MySQL on the server, and save money.

**Basel:** The licence is free, but the operation isn't. After that, you're responsible for the installation, the updates, the backup, testing the restore, and responding to failures at any hour.

**Basel:** The Amazon RDS service takes all of that. You choose the engine, like MySQL or PostgreSQL, and you take care of your tables. This is the Platform as a Service we talked about.

**Basel:** And there are two words everyone confuses. Multi-AZ: a ready backup copy in another Availability Zone, which takes over if the first goes down. And Read Replica: a copy of the database for reading only, read-only. Queries and reports go to it, and writing stays on the main database, and this is how the load on it is lightened.

**Basel:** One is for availability, and one is for performance. Don't confuse them in design, or in the exam.

**Hala:** And if I'm on RDS... is Multi-AZ running by itself?

**Basel:** No. You choose it, and you pay for it. Remember the rule: available, not automatic. And for the orders database, this is a decision we take from day one.

**Basel:** And if you want the same MySQL or PostgreSQL, but with higher performance and built for the cloud, there's Amazon Aurora.

**Basel:** And here we distinguish between two types of databases. The first: SQL, relational databases. The data is in tables, with fixed columns defined in advance, and the tables are connected to each other. Suitable for orders and payments, because every order has the same fields, and accuracy in them is a condition. And that's RDS and Aurora. The second: NoSQL, non-relational. It has no fixed columns: every item carries only the fields it needs, and you reach it with a key. Suitable for data whose shape changes, and for very large volumes. So the rule: orders, payments, inventory, and customer accounts go to SQL. And the shopping cart, user sessions, and browsing history go to NoSQL. The cart is a clear example: every customer's cart is different.

**Basel:** Here is Amazon DynamoDB. It has no fixed columns; you give it a key and it returns the answer in fractions of a second, whether you have a hundred customers or a hundred million.

**Basel:** And when management asks you: which product did we sell most, in the last five years? That's not an order, that's analysis. And it has Amazon Redshift, a data warehouse.

**Hala:** Orders: RDS. Cart: DynamoDB. Five-year analysis: Redshift.

**Basel:** Completely correct. And this is how the architectural decision is written: the need first, then the service.

**Hala:** Database question: we have the orders and the payments, and we have the shopping cart that changes every second. Which one goes on Amazon RDS, and which one on Amazon DynamoDB?

**Basel:** Orders and payments on Amazon RDS: connected data that must be accurate, and that's SQL's work. The cart on Amazon DynamoDB: simple, fast data, a key and a value, and that's NoSQL's work.

*[Lab instructions, in the video at [44:49](https://youtu.be/j6G-9dzPNBk?t=2689)]*

## Load balancing and Auto Scaling

[45:34](https://youtu.be/j6G-9dzPNBk?t=2734)

**Basel:** Eid night, the following year. The same rush. The same time, eight o'clock. But this time, the site is built right. Let's follow what happens.

**Basel:** First, who notices? Amazon CloudWatch. It measures the load on the servers continuously. And we set it a rule: if the processor exceeds sixty percent... send us an alert, by email, or by an SMS message. And the sending happens through the Amazon SNS service.

**Basel:** The alert reaches Auto Scaling. We defined three numbers for it: the minimum is two, the maximum is ten, and the desired is two. The load rose? It adds a server. Then another server.

**Basel:** And the Load Balancer sees the new servers, and distributes to them. And if a server fails the health check, it stops sending customers to it. And Auto Scaling replaces it with a new server.

**Basel:** And the balancer has two main types, and the difference between them is in the level it works at. The first: Application Load Balancer, which works at the application level, layer seven. Meaning it reads the request itself: the address and the path. So it can direct checkout page requests to one group of servers, and image requests to another group. And it's the suitable one for websites. The second: Network Load Balancer, which works at the network level, layer four. It doesn't read the request's content; it directs the connection by the address and the Port number only. That's why it's faster, it withstands millions of connections per second, and it has a fixed IP address. Suitable for games, trading systems, and streaming. Our store is a website, so our choice is the first.

**Basel:** Ten o'clock. The rush eased. The ten became two. And the cost... returned to its level.

**Hala:** And nobody touched anything?

**Basel:** Nobody. And the operations team was following the monitoring dashboard, and the orders were flowing.

**Basel:** And why is the minimum two, not one? Because each one is in an Availability Zone. Remember the power outage at an entire Availability Zone.

**Basel:** Amazon's technical director, Werner Vogels, has a famous saying: everything fails, all the time. It's not pessimism. It's a design principle. You design and you build knowing that it will fail.

**Basel:** And a question in numbers: a site that runs ninety-nine point nine percent of the time. Is that enough?

**Hala:** Excellent! Almost a hundred percent.

**Basel:** That's about nine hours of downtime a year. And if it goes down on Eid night, they'll be the most expensive nine hours you have. Add one more nine, and it becomes less than an hour. And every additional nine has a price, so ask management: how much do you lose in every hour of downtime?

**Basel:** And AWS gathered all this experience in a framework called Well-Architected. Six questions you ask of any system: do we know how to operate it? Is it secure? Does it recover from failures? Is it fast enough? Do we pay only for what's needed? And do we consume less energy?

**Basel:** And there's a service that examines your account and identifies the gaps: AWS Trusted Advisor. An account without two-step verification? It alerts you. An unused server you're paying for? It alerts you. Depending on the support plan you have.

**Hala:** So we answer the six... and we relax?

**Basel:** We review them periodically, because the system changes, and the customers change. And before every Eid, run a load test. And stop a server deliberately at a quiet time, and watch how the system behaves. It's better for it to fail at a time you chose... than for it to fail on Eid night.

**Hala:** Last activity: Eid night, and the CPU reached ninety percent. Arrange three services in the order they work in: Elastic Load Balancing, Amazon CloudWatch, and Amazon EC2 Auto Scaling.

**Basel:** First, Amazon CloudWatch notices the rise and triggers an Alarm. Second, Amazon EC2 Auto Scaling adds servers. Third, Elastic Load Balancing distributes the requests across the old and the new.

*[Lab instructions, in the video at [49:44](https://youtu.be/j6G-9dzPNBk?t=2984)]*

## Review and next step

[50:32](https://youtu.be/j6G-9dzPNBk?t=3032)

**Basel:** Now we return to the diagram. Pause the video, and explain it out loud, as if you were in a meeting with management.

**Hala:** The customer writes the store's name, and Route 53 gives him the address. The product images reach him from CloudFront. And the order goes to the Load Balancer, and it distributes it across servers in two Availability Zones.

**Hala:** And the server asks the database, in the Private Subnet. And if the rush increases, Auto Scaling adds servers. And every one has its own permission... and that's it.

**Basel:** From one server in a small room... to this diagram. And without buying any device.

**Basel:** Three quick questions, in exam style. The first: a company stores records it must keep for seven years, and rarely opens them. Where?

**Basel:** The answer: S3 Glacier. Because it's a low-cost archive, for data that's rarely opened. The second question: according to the Shared Responsibility Model, who is responsible for the physical protection of the data centers: AWS, or the customer?

**Basel:** The answer: AWS. It is responsible for the security of the cloud itself: the buildings, the hardware, and the network. And the customer is responsible for what he puts inside it: his data, and his access permissions. The third question: you have a processing task that can tolerate interruption, like resizing images, and you want the lowest possible cost. Which purchasing option in EC2 do you choose?

**Basel:** The answer: Spot Instances. A discount of up to ninety percent, in return for AWS being able to reclaim them after a two-minute warning. If you answered the three, you've understood the foundation.

**Basel:** And if you want the certificate: it's called AWS Certified Cloud Practitioner. Sixty-five questions, in ninety minutes, and its fee is one hundred dollars. And before you pay, look for a discount coupon, an Exam Voucher: AWS offers discounts from time to time, reaching fifty percent, through its training programs like AWS Skill Builder. So check the current offers. And this lesson covers the foundation, but not the whole exam. You have to try it yourself, and solve questions.

**Basel:** Your homework today is specific: carry out the labs in order, from zero to six, and delete every resource after each lab. The full lab sheets are in the description.

**Basel:** And write to me in the comments: in your company, what's the first system you'd move to the cloud? And why?

**Hala:** And I have a meeting with management... and I'm ready.

**Basel:** And you have a diagram, numbers, and a reason for every decision. See you in the next lesson.


Written by Dr. Basel Magableh. Both voices are AI-generated: in the English lesson the narrator is a stock AI voice, and in the Arabic lesson it is an AI version of Dr. Basel's own voice. Hala is an AI character.

This is an independent lesson. It is not made, sponsored or endorsed by Amazon Web Services or AWS Academy. AWS and its service names are trademarks of Amazon.com, Inc. or its affiliates. The store is a teaching case and its numbers are illustrative. Prices and offers change, so check the AWS website before you decide anything.
