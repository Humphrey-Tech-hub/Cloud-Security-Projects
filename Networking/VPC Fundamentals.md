# Build and secure an AWS network (VPC fundamentals)

## Objectives

Design a basic AWS network, explain how traffic flows, and identify common network security misconfigurations.

## Project: Build a segmented AWS network

## Lab A — Design first

Using Lucidchart, design the architecture first

    1. Create a VPC: 10.0.0.0/16
    2. Create two subnets:
       - Public: 10.0.1.0/24
       - Private: 10.0.2.0/24
    3. Design an Internet Gateway attached to the VPC.
    4. Design two route tables:
       - Public route table: 0.0.0.0/0 → Internet Gateway.
       - Private route table: no direct 0.0.0.0/0 route to the Internet Gateway.
    5. Associate each route table with its respective subnet.
    6. Design security groups:
       - Web server: HTTPS (443) from intended clients; HTTP (80) only if needed.
       - SSH (22): restricted to your own IP if required.
       - Application server: access only from the web server's security group on the required application port.

*Do not expose SSH or application ports to 0.0.0.0/0.*

<img width="1158" height="604" alt="image" src="https://github.com/user-attachments/assets/8a061992-0834-4991-ba23-6e38b3190b2b" />


