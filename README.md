Day 2: EC2 ubuntu

After successfully launching the instance, and then trying to connect to it I found a blackhole route, I started the debugging by checking Security Groups and RouteTables

The issue stemmed from the VPC not having an internet gateway attached 

# Day 2: Ubuntu EC2 via AWS CLI, SSH & Linux Basics

## What I Built
- Generated an ED25519 SSH key pair (`day2-ubuntu-key`) via the AWS CLI and locked down local file permissions with `chmod 400`.
- Created a security group only allowing SSH (port 22) from my current public IP (`/32`).
- Queried the latest official Ubuntu 24.04 LTS AMI from SSM Parameter Store and launched a `t3.micro` EC2 instance from the terminal.

## Troubleshooting Log: Fixing an SSH Timeout (`blackhole` Route)
After launching the instance, `ssh` timed out on port 22. Here is how I traced and fixed it:
1. Checked my public IP and confirmed the security group already had my `/32` CIDR rule.
2. Inspected the VPC's main route table and found the `0.0.0.0/0` route pointing to an IGW in a `blackhole` state.
3. Checked `describe-internet-gateways` and confirmed the VPC had no active IGW.
4. Created a new IGW, attached it to the VPC, and updated the `0.0.0.0/0` route with `replace-route` 

## Linux Permissions & Services
- Practiced file permissions by creating `healthcheck.sh`, verifying `Permission denied` before adding execute rights (`chmod +x`), and running it.
- Checked background services with `systemctl status ssh`, installed `nginx`, verified the service status, and confirmed it responded with `HTTP/1.1 200 OK` locally.

## Cleanup
- Terminated the EC2 instance (`terminate-instances`) after finishing.
