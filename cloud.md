# Cloud Networking Fundamentals: VPCs, Subnets, and Traffic Flow

## 1. Introduction

Cloud computing allows us to create servers, databases, and other resources without managing physical hardware. But creating a virtual server is only one part of deploying an application.

The server also needs network connectivity.

We must decide:

- Which resources can communicate with each other?
- Which resources can be reached from the internet?
- How does traffic reach a particular server?
- How do we prevent unauthorized connections?
- How can a private database communicate with a backend server without being exposed publicly?

Cloud networking provides the tools to answer these questions.

This document introduces common networking concepts using Amazon Web Services (AWS) as an example. Other cloud providers offer similar concepts, though their names and implementations may differ.

## 2. What is a Virtual Private Cloud?

A **Virtual Private Cloud (VPC)** is an isolated virtual network in a cloud environment.

In AWS, a VPC is a logically isolated network where you can launch resources such as virtual servers and configure how they communicate.

A VPC has an IP address range, defined using a CIDR block.

Example:

```text
VPC IPv4 CIDR: 10.0.0.0/16
```

This range contains many private IPv4 addresses that can be assigned to resources inside the VPC.

A VPC is not a physical network in your office. It is a network environment configured through the cloud provider.

## 3. Understanding CIDR Notation

CIDR stands for Classless Inter-Domain Routing.

CIDR notation describes an IP address range.

Example:

```text
10.0.1.0/24
```

The `/24` indicates that the first 24 bits identify the network portion of the address.

For a typical IPv4 subnet:

- `10.0.1.0` is the network address.
- `10.0.1.255` is the broadcast address.
- `10.0.1.1` through `10.0.1.254` are the usual assignable host addresses.

Cloud providers may reserve some addresses within each subnet, so the number of addresses available to resources can be smaller than the total range.

## 4. What is a Subnet?

A subnet is a smaller IP address range inside a VPC.

Subnets help organize resources and control how network traffic flows.

For example:

```text
VPC: 10.0.0.0/16
│
├── Public subnet:  10.0.1.0/24
├── Private subnet: 10.0.2.0/24
└── Private subnet: 10.0.3.0/24
```

In AWS, each subnet belongs to one Availability Zone.

A common design is to place internet-facing resources in public subnets and internal resources in private subnets.

The terms *public* and *private* describe routing and reachability. A subnet does not become public merely because its name contains the word "public."

## 5. Public and Private Subnets

### Public subnet

A subnet is considered public when its associated route table has a route to an Internet Gateway for internet-bound traffic.

A server in a public subnet generally also needs a public IP address and suitable security rules to be reachable from the internet.

Common uses:

- Public web servers.
- Load balancers.
- Bastion hosts, when required.

### Private subnet

A private subnet does not have a direct route to an Internet Gateway for general internet access.

Common uses:

- Application servers that should not accept direct internet connections.
- Databases.
- Internal services.
- Background workers.

A private resource may still access the internet through a NAT Gateway if the network is configured for that purpose.

## 6. Internet Gateway

An **Internet Gateway (IGW)** enables communication between a VPC and the internet.

In AWS, an Internet Gateway is attached to a VPC.

A route table can use it as a target for internet-bound traffic.

Example route:

```text
Destination: 0.0.0.0/0
Target:      Internet Gateway
```

`0.0.0.0/0` represents all IPv4 destinations.

A route to an Internet Gateway does not automatically make every resource publicly reachable. The resource also needs appropriate addressing and security configuration.

## 7. Route Tables

A route table contains rules that determine where network traffic should be sent.

Each route has:

- A destination IP range.
- A target, such as a local route, Internet Gateway, or NAT Gateway.

Example:

| Destination | Target | Purpose |
|---|---|---|
| `10.0.0.0/16` | Local | Communication within the VPC |
| `0.0.0.0/0` | Internet Gateway | Route internet-bound traffic |

A subnet is associated with a route table. The routes in that table help determine where traffic from resources in that subnet can go.

## 8. NAT Gateway

A **Network Address Translation (NAT) Gateway** allows resources in a private subnet to initiate connections to external destinations without allowing those external destinations to initiate new connections directly to the private resources.

For example, a private application server might need to download operating-system updates.

A NAT Gateway can allow the server to access the required external service while keeping the server without a public IP address.

Simplified flow:

```text
Private Server
      |
      v
Private Route Table
      |
      v
NAT Gateway
      |
      v
Internet Gateway
      |
      v
Internet
```

A NAT Gateway is not a replacement for security rules. It also does not provide a general inbound path from the internet to the private server.

## 9. Security Groups

A **Security Group** acts as a virtual firewall for supported cloud resources.

In AWS, security groups control inbound and outbound traffic for associated network interfaces.

Security groups are stateful: when an allowed connection is established, response traffic is automatically allowed.

Example web server rules:

| Direction | Protocol | Port | Source |
|---|---|---|---|
| Inbound | TCP | 443 | `0.0.0.0/0` |
| Inbound | TCP | 22 | Trusted administrator IP only |
| Outbound | As required | As required | Application dependencies |

For a public web server, HTTPS traffic on port 443 may be allowed from the internet.

SSH access should not normally be open to every IP address. Use a restricted source range or a managed access method.

## 10. Network ACLs

A **Network Access Control List (Network ACL or NACL)** is another network traffic control mechanism in AWS.

A NACL applies to a subnet and supports inbound and outbound rules.

Unlike security groups, NACLs are stateless. Return traffic must be allowed by the relevant rules as well.

A simplified comparison:

| Feature | Security Group | Network ACL |
|---|---|---|
| Applies to | Network interfaces / associated resources | Subnets |
| Stateful | Yes | No |
| Rules | Allow rules | Allow and deny rules |
| Typical role | Resource-level traffic control | Subnet-level traffic control |

Security groups are commonly the main control for deciding which connections a server accepts. NACLs can provide an additional subnet-level layer.

## 11. A Basic Cloud Network Architecture

Consider a simple web application with a public-facing load balancer, private application servers, and a private database.

```text
                         INTERNET
                             |
                             v
                     INTERNET GATEWAY
                             |
                             v
                   PUBLIC SUBNETS
                   Load Balancer
                             |
                             v
                   PRIVATE SUBNETS
                   Application Servers
                             |
                             v
                    PRIVATE DATABASE
```

The load balancer accepts permitted public traffic and forwards requests to the application servers.

The application servers communicate with the database over the VPC network.

The database does not need to accept direct connections from the public internet.

This separation reduces unnecessary exposure and makes network access easier to reason about.

## 12. Availability Zones and High Availability

An Availability Zone (AZ) is an isolated location within an AWS Region.

A Region contains multiple Availability Zones.

Deploying application resources across multiple Availability Zones can improve resilience if one zone experiences a failure.

Example:

```text
                 AWS REGION
                     |
          -----------------------
          |                     |
          v                     v
     Availability Zone A   Availability Zone B
          |                     |
          v                     v
     App Server A           App Server B
```

High availability requires more than deploying two servers. The application also needs appropriate load balancing, data availability, health checks, and failure handling.

## 13. Common Networking Mistakes

### Putting every resource in a public subnet

This can expose internal resources unnecessarily.

Prefer placing databases and internal services in private subnets unless there is a clear requirement for public access.

### Opening every port

Allowing traffic from all sources may make a resource easier to reach, but it also increases its attack surface.

Allow only the protocols, ports, and sources required.

### Confusing a public subnet with a public server

A subnet's route table does not by itself make every resource publicly accessible. Public addressing and security rules also matter.

### Forgetting return traffic

When configuring stateless network ACLs, remember that response traffic must be allowed by the relevant rules.

### Ignoring network costs

Cloud networking can create costs through NAT Gateways, data transfer, load balancers, and other services. Architecture should consider both security and cost.

## 14. Practical Experiment

Design a small cloud network for a student portal.

The portal needs:

- A public web entry point.
- Two application servers.
- A PostgreSQL database.
- Outbound internet access for application updates.
- No direct public access to the database.

Your tasks:

1. Create a VPC using a private IPv4 CIDR range.
2. Create public and private subnets in at least two Availability Zones.
3. Attach an Internet Gateway to the VPC.
4. Configure route tables for the public subnets.
5. Place the application servers in private subnets.
6. Place the database in private subnets.
7. Configure security groups so the database accepts connections only from the application servers.
8. Explain whether the application servers need a NAT Gateway.
9. Draw the traffic flow from a user's browser to the database and back.
10. Identify which resources should be reachable from the internet.

If you use AWS for this experiment, review the expected costs before creating resources. NAT Gateways and some other networking services can incur charges even when traffic is low. Delete unneeded resources after testing.

## 15. Questions to Test Your Understanding

1. What is a VPC?
2. What does a CIDR block represent?
3. How does a subnet differ from a VPC?
4. What makes a subnet public in AWS?
5. What is the role of an Internet Gateway?
6. Why might a private server need a NAT Gateway?
7. What does a route table do?
8. How does a security group differ from a Network ACL?
9. Why should a database usually be placed in a private subnet?
10. How can deploying across multiple Availability Zones improve resilience?

## 16. Final Thoughts

Cloud networking determines how cloud resources communicate and which connections are allowed.

A VPC provides the network environment. Subnets organize IP address ranges. Route tables direct traffic. Gateways connect the network to external destinations. Security groups and network ACLs control traffic.

Understanding these concepts makes it easier to deploy applications securely and troubleshoot connectivity problems.

Before deploying a cloud application, always ask two questions:

**Where does this traffic need to go?**

**Who should be allowed to send it?**
