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
