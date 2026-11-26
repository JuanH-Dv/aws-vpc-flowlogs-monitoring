<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# VPC Monitoring with Flow Logs

**Project Link:** [View Project](https://nextwork.ai/projects/6954a600-a89e-56b0-886b-7054da118a3b)

---

## Introducing Today's Project!

### ✍️ What are we here to do today?

In this project, I will learn how to monitor and analyze traffic in my AWS VPCs using VPC Flow Logs and Amazon CloudWatch.

### What is Amazon VPC?

Amazon VPC is a networking service that lets me create my own logically isolated virtual network inside AWS, where I define things like IP address ranges, subnets, route tables and gateways for my cloud resources. It is useful because it gives me fine-grained control over how my resources connect to the internet and to each other.

### How I used Amazon VPC in this project

In today's project, I used Amazon VPC to create two separate networks, launch an EC2 instance in each and connect them through VPC peering with routes that enabled private communication. I also enabled VPC Flow Logs to capture network traffic records and sent them to Amazon CloudWatch Logs,

### One thing I didn't expect in this project was...

One thing I didn't expect in this project was that even AWS services need explicit permission to work together. To send VPC Flow Logs to CloudWatch Logs, I needed an IAM role with a trust policy allowing the VPC Flow Logs service to assume it, along with permissions to publish the logs. This helped me understand that being part of AWS does not automatically give a service access to other AWS resources.

### This project took me...

This project took me about 90 minutes to complete

## In the first part of my project...

### Step 1 - Set up VPCs

In this step, I will create two new VPCs from scratch using the VPC wizard in the AWS console.

### Step 2 - Launch EC2 instances

In this step, I will launch one EC2 instance into each of my two VPCs so I have a compute resource sitting inside each network. I will do this because I need real instances on both sides of the peering connection to run connectivity tests (like ping or SSH) and prove that traffic can successfully flow between VPC 1 and VPC 2 over the private peering link.

### Step 3 - Set up Logs

In this step, I will create a dedicated CloudWatch Log Group called NextWorkVPCFlowLogsGroup and then configure a VPC Flow Log on my VPC to capture all inbound and outbound traffic with a 1-minute aggregation interval, sending it directly to that log group, because this is what allows me to record every network interaction happening in my VPC so I can later query and analyze that traffic data using CloudWatch Logs Insights.

### Step 4 - Set IAM permissions for Logs

In this step, I will create a custom IAM policy and IAM role to grant VPC flow Logs the specific permissions it needs to write traffic data to my CloudWatch Log Group, because AWS services cannot access other services by default. Without this role, my VPC Flow Log would have no authorization to send log data to CloudWatch.

## Multi-VPC Architecture

I started my project by launching two new VPCs using the “VPC and more” creation option, which automatically set up each VPC with its own basic networking components in a single workflow. I created both VPCs during this step so I would have two separate, non-overlapping networks ready for VPC peering later, and at this point each VPC included one public subnet created by the wizard.

The CIDR blocks for VPCs 1 and 2 are unique, non-overlapping ranges (for example, 10.1.0.0/16 for VPC 1 and 10.2.0.0/16 for VPC 2), so that every private IP address inside each VPC is distinct. They have to be unique because VPC peering cannot be created between VPCs if their CIDR blocks overlap, and overlapping IP ranges would cause routing conflicts where AWS could not reliably decide which VPC to send traffic to.

### I also launched EC2 instances in each subnet

My EC2 instances' security groups allow inbound All ICMP - IPv4 traffic from 0.0.0.0/0 (anywhere), and by default allow all outbound traffic. This is because I need my to instances to be able to send and receive ping (ICMP) requests across the VPC peering connection.

![Multi-VPC Architecture](https://nextwork.ai/juanmhdez/uploads/6954a600-a89e-56b0-886b-7054da118a3b_e7fa8775)

## Logs

Logs are like a diary for my computer systems, they automatically record everything  that happens inside them, from users logging in to errors appearing. In other words, logs are the go-to resource for understanding what's going on in my VPC network, troubleshooting connectivity problems and keeping track of who is sending traffic where.

Log groups are containers in AWS CloudWatch that act like big folders where I keep related logs together, logs from the same source or application go into the same log group.

![Logs](https://nextwork.ai/juanmhdez/uploads/6954a600-a89e-56b0-886b-7054da118a3b_e8398869)

### ✍️ What is a flow log?

Flow logs are a type of VPC "dairy" that record information about network traffic going into and out of your VPC, subnets, or specific network interfaces. They capture details such as source and destination IP addressees, ports, protocol, number of bytes and whether the traffic was accepted or rejected by your network controls. By sending there records to destinations like Amazon CloudWatch Logs, flow logs lets you monitor, analyze and troubleshoot how traffic moves through your network over time.

## IAM Policy and Roles

I created an IAM policy because VPC Flow Logs need explicit permission to interact with CloudWatch, without it, the service has no authorization to create log groups, write log events, or describe existing log streams.

I also created an IAM role because the policy is not enough, I need a way to assign those permissions specifically to the VPC Flow Logs service so it can act on my behalf.

A custom trust policy is a specific type of IAM policy that very narrowly defines who is allowed to assume a role. In this project, I used a custom policy to ensure that only the VPC Flow Logs service can assume my IAM role, preventing any other AWS service or user from using it,

![IAM Policy and Roles](https://nextwork.ai/juanmhdez/uploads/6954a600-a89e-56b0-886b-7054da118a3b_4334d777)

## In the second part of my project...

### Step 5 - Ping testing and troubleshooting

In this step, I will use instance 1 in VPC 1 to send ping traffic to instance 2 in VPC 2 using both its private and public IP addresses because this generates real network traffic that tests whether the existing VPC peering and routing configuration actually allows private communication between the two VPCs,

### Step 6 - Set up a peering connection

In this step, I will create a VPC peering connection between my two existing VPCs so they can communicate with each other over private IP addresses instead of the public internet.

### Step 7 - Analyze flow logs

In this step, I will review the flow logs recorded for the VPC 1's public subnet and analyze them using Amazon CloudWatch Logs Insights because they provide visibility into the traffic to and from its network interfaces. I will examine source and destination IP addresses, identify accepted and rejected traffic, and investigate the traffic generated by my ping tests to better understand network activity and troubleshoot connectivity issues.

## Connectivity troubleshooting

My first ping test between my EC2 instances had no replies, which means that even though both instances are running and their security groups allow ICMP, the network path between the two VPCs is not correctly configured yet, so traffic cannot reach the destination over the private IP.

![Connectivity troubleshooting](https://nextwork.ai/juanmhdez/uploads/6954a600-a89e-56b0-886b-7054da118a3b_99d4ba42)

I could receive ping replies if I ran the ping test using the other instance's public IP address, which means that both EC2 instances and their security groups are correctly configured to allow ICMP traffic and the instances are reachable over the internet, but the private connectivity path over the VPC peering link is still misconfigured.

## Connectivity troubleshooting

Looking at VPC 1's route table, I identified that the ping test with Instance 2's private address failed because there was no route to VPC 2's CIDR block. The existing local route only covered addresses within the VPC 1, and the default route to the internet gateway did not provide connectivity wo Instance 2's private address. To enable private communication, I need to create and accept a VPC peering connection and update both VPCs' route tables to direct traffic destined for the other VPC through that connection.

### To solve this, I set up a peering connection between my VPCs

I also updated both VPCs' route tables so that traffic destined for the other VPC would be directed through the VPC peering connection.

![Connectivity troubleshooting](https://nextwork.ai/juanmhdez/uploads/6954a600-a89e-56b0-886b-7054da118a3b_7316a13d)

## Connectivity troubleshooting

I received ping replies from Instance 2's private IP address! This means private connectivity between the two instances is working through the VPC peering connection. The successful test confirms that the instances can communicate using their private IP addresses without relying on their public IP addresses.

![Connectivity troubleshooting](https://nextwork.ai/juanmhdez/uploads/6954a600-a89e-56b0-886b-7054da118a3b_4ec7821f)

## Analyzing flow logs

Flow logs tell us about traffic flowing to and from the network interfaces in VPC 1's public subnet. Each default flow log record includes the log version, AWS account ID, network interface ID, source and destination IP addressees, source and destination ports, and protocol number. It also records the number of packets and bytes transferred, the start and end timestamps, whether the traffic was accepted or rejected (ACCEPT or REJECT), and the logging status, such as OK, NODATA, or SKIPDATA. These fields help me identify where traffic came from, and whether it was allowed.

For example, the flow log I've captured tells us about the traffic recorded at the network interface in VPC 1, including its source and destination IP addresses, protocol, packet and byte counts, and the time interval covered. Its action field shows whether that traffic was accepted or rejected, helping me understand which communication was permitted or blocked.

![Analyzing flow logs](https://nextwork.ai/juanmhdez/uploads/6954a600-a89e-56b0-886b-7054da118a3b_d116818e)

## Logs Insights

Logs Insights is a query and analysis tool in Amazon CloudWatch that helps me search and analyze log data. In this project, I use it to examine VPC 1's flow logs, filter traffic by source or destination IP address, identify accepted and rejected connections, and summarize network activity. This makes it easier to investigate my ping test and troubleshoot connectivity issues without reviewing every log record individually.

I ran the query Top 10 byte transfers by source and destination IP addresses. This query analyzes the flow logs collected on EC2 instance 1 and returns the top 10 pairs of IP addresses based on the amount of data transferred between them.

![Logs Insights](https://nextwork.ai/juanmhdez/uploads/6954a600-a89e-56b0-886b-7054da118a3b_3e1e79a1)
