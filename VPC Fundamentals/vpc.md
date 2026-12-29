# Objective
    Design a basic AWS network.
    Explain how traffic flows.
    Identify common network security misconfigurations.


## Resources to deploy
    VPC - Isolated your virtual network
    Subnet - Segment within a VPC, Private & Public
    Route table - Determines where traffic goes
    Internet Gateway (IGW) - Connects a VPC to the internet
    NAT Gateway - Enables private resources to initiate internet access, Provides outbound connectivity, not unsolicited inbound access
    Security Group - Stateful instance/resource firewall, Restricts traffic to resources
    Network ACL (NACL) - Stateless subnet-level traffic filter, Controls inbound and outbound subnet traffic
    VPC Flow Logs - Records network flow metadata, Helps investigate and monitor traffic

## Visual Network structure

<img width="1175" height="634" alt="image" src="https://github.com/user-attachments/assets/88c005b4-ea50-4b5c-bacb-c1de8c9652e2" />

https://lucid.app/lucidchart/76613197-a5fe-4ead-a513-7e675f4684d7/edit?viewport_loc=194%2C29%2C1944%2C1204%2C0_0&invitationId=inv_a6d66ced-65c2-4ea3-b61a-3ccbf46f9f1d

### Lab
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
     
_Do not expose SSH or application ports to 0.0.0.0/0._

<img width="2062" height="515" alt="image" src="https://github.com/user-attachments/assets/e4e9f437-7351-4801-a91d-607033f2ec38" />


