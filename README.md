**AWS VPC Enterprise Network Design**

**Project Overview**

This project demonstrates the design and implementation of a scalable, production-ready VPC architecture on AWS.
The goal was to build a network that is secure, expandable, and aligned with enterprise CIDR and routing best practices.
The VPC supports multiple workload types such as admin access, web services, application tiers, internal tools, and container platforms.

**Objectives**

Design a long-term scalable VPC
Use unequal subnet sizes based on workload demand
Implement correct routing and controlled internet access
Ensure private subnet isolation
Follow enterprise CIDR planning best practices
Build an auditable and secure network foundation

**Business Scenario**

The organization required a shared cloud network platform to host:

Admin & bastion services
Internet-facing edge/load balancers
Web tier services
Application backends
Container platforms
Internal shared services

**VPC Configuration**

VPC CIDR: 10.0.0.0/16

This provides 65,536 IP addresses and large future expansion space.
<img width="1920" height="1080" alt="Screenshot 2026-01-28 150230" src="https://github.com/user-attachments/assets/63a97f3b-5a05-4e01-ad66-9b0b0224c22c" />

**Subnet Design**

Largest subnets were allocated first to avoid fragmentation and overlap.

Subnet	             CIDR	            Size
Shared		          10.0.0.0/19	    8192 IPs
Platform	          10.0.32.0/20	  4096 IPs
App	Application     10.0.48.0/21	  2048 IPs
Web	Web tier	      10.0.56.0/22	  1024 IPs
Edge	Ingress/LB	  10.0.60.0/23	  512 IPs
Admin	Bastion/Ops	  10.0.62.0/24	  256 IPs

<img width="1920" height="1080" alt="2" src="https://github.com/user-attachments/assets/444ba03b-8189-4ddc-b8b0-2e63671c6e27" />


**Internet Gateway**

One Internet Gateway was created and attached to the VPC.
Internet access was intentionally limited to public subnets only.

<img width="1920" height="1080" alt="8" src="https://github.com/user-attachments/assets/415788a9-6215-4d97-a0c9-ced874d5d3e2" />


**Route Table Architecture**

Public Route Table
Associated Subnets: Admin, Edge

Routes:

10.0.0.0/16 → local
0.0.0.0/0 → Internet Gateway
These subnets allow outbound internet access.

Private Route Table

Associated Subnets: Web, App, Platform, Shared

Routes:

10.0.0.0/16 → local only
❌ No default internet route

Security Behavior (Network-Level)

Only Admin and Edge subnets can reach the internet
Private subnets have no internet access
Internal VPC communication works via local routing

<img width="1920" height="1080" alt="3" src="https://github.com/user-attachments/assets/dfae7967-5bd0-4924-affb-2b3b801413f5" />
<img width="1920" height="1080" alt="4" src="https://github.com/user-attachments/assets/c547fd79-e933-4d54-9125-17712b106885" />
<img width="1920" height="1080" alt="5" src="https://github.com/user-attachments/assets/359b9d6b-9832-43a4-9e47-0a09ea35f36c" />
<img width="1920" height="1080" alt="6" src="https://github.com/user-attachments/assets/e9996f52-2879-451b-90e5-4cc1eb6c8a82" />
<img width="1920" height="1080" alt="7" src="https://github.com/user-attachments/assets/9508ab5b-c22c-4022-99d1-8a3a8e3598cb" />


**Validation Tests**

<img width="1920" height="1080" alt="10" src="https://github.com/user-attachments/assets/4591d74e-7034-4f4b-b888-12f5d8215a33" />

Public Subnet Tests

Successful:
curl to public websites: curl -L https://google.com
ping external IPs: ping 8.8.8.8

Result:
Outbound internet connectivity confirmed.

Private Subnet Tests

No instance is created in private subnet. Showing as timedout.

Result:
Private isolation confirmed.

Internal Communication

Instances across subnets could communicate using private IPs.

Result:
Local VPC routing works correctly.

**Failure & Audit Scenarios**

If IGW is Detached

Public subnet instances lose internet access immediately
Internal routing remains functional

If Private Subnet Uses Public RT

Private resources gain internet route
Potential exposure risk
Common enterprise misconfiguration scenario

Incorrect CIDR Boundaries

Starting a /19 at a wrong IP breaks alignment and can cause overlap or AWS rejection.

Future Scalability

Large unused CIDR space remains available for:

Database tiers
Analytics workloads
Multi-AZ expansion
Dev/Test environments
Additional service tiers

The /16 design ensures long-term growth.



Author

Sivaiah Jagadapi
DevOps & Cloud Enthusiast
