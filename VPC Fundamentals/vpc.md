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
