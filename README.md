# AWS Secure Network Infrastructure

A hands-on AWS Cloud Engineering project that builds a segmented network for a public web server, a private application server and a separate analytics network. The project demonstrates routing, controlled access, private S3 connectivity and VPC peering using real AWS resources.

## Architecture

![KH Network Infrastructure architecture](architecture/architecture.png)

**Region:** Europe (Stockholm), `eu-north-1`  
**Environment:** Training lab · Amazon Linux 2023 · AWS Management Console

The diagram shows logical traffic flows, not every subnet or route table entry.

## Objectives

- Deploy public and private subnets across two Availability Zones.
- Provide public web access and outbound internet access for private workloads.
- Manage a private EC2 instance through EC2 Instance Connect Endpoint without assigning it a public IPv4 address.
- Access an S3 report through a gateway endpoint using a scoped IAM role.
- Connect two VPCs through private IP routing and validate connectivity.

## Network design

| Component | Configuration / purpose |
|---|---|
| Main VPC | `KH-Project-vpc` — `10.20.0.0/16` |
| Availability Zones | `eu-north-1a`, `eu-north-1b`; two public and two private subnets |
| Public web EC2 | `10.20.1.251` — public HTTP and SSH administration |
| Private application EC2 | `10.20.4.66` — private HTTP and SSH through the connection endpoint |
| Internet Gateway | Public internet connectivity |
| Regional NAT Gateway | Outbound internet access for private workloads |
| S3 Gateway Endpoint | Route to regional S3 without traversing NAT |
| EC2 Instance Connect Endpoint | IAM-authorized private SSH access |
| Analytics VPC | `KH-Analytics-vpc` — `10.30.1.0/24` |
| Analytics EC2 | `10.30.1.133` — private peering test target |

### Routing

The public subnet route table directs external IPv4 traffic to the Internet Gateway. The private subnet containing the application server uses the following final routes.

| Destination | Target | Purpose |
|---|---|---|
| `10.20.0.0/16` | local | Main VPC traffic |
| `0.0.0.0/0` | Regional NAT Gateway | Outbound internet |
| S3 managed prefix list | S3 Gateway Endpoint | Regional S3 API traffic |
| `10.30.1.0/24` | VPC peering connection | Analytics network |

The analytics subnet needs a return route to `10.20.0.0/16` through the same peering connection for the bidirectional test traffic. Routes must be added to the tables associated with the participating subnets, not merely to any table in the VPC.

## Implementation

1. Created the main VPC with the **VPC and more** wizard, two Availability Zones, public/private subnets, an Internet Gateway, a regional NAT Gateway and an S3 gateway endpoint.
2. Configured security groups for the web server, private application server and connection endpoint.
3. Launched public and private EC2 instances and deployed simple HTTP pages using Apache HTTP Server.
4. Connected to the public instance with SSH and to the private instance through EC2 Instance Connect Endpoint. Verified outbound HTTPS and private application access.
5. Created a training S3 bucket and attached an EC2 IAM role with read-only access to the report. Tested download and attempted upload.
6. Created the analytics VPC and EC2 instance, established VPC peering, updated the participating route tables and verified private ICMP connectivity.

## Security design

- The public web security group includes TCP 80 and TCP 22. Restrict public SSH to the administrator's trusted address; the source column in the screenshot is partly out of view.
- The private server has no public IP. Intended inbound rules permit SSH from the endpoint security group and HTTP from the web server security group.
- The connection endpoint security group has no inbound rules and allows outbound SSH to the private workload.
- IAM permissions govern S3 access independently of routing. Reading the report succeeds, while uploading a new object is denied.
- Peering connects VPCs through private routes; receiving security groups must also permit the intended traffic.

The lab uses plain HTTP for demonstration only. This is not a production deployment or a tested high-availability application.

## IAM policy example

[EC2 S3 read-only policy](policies/ec2-s3-read-only.example.json) — a reusable example consistent with the demonstrated access behavior, not an exported copy of the deployed policy. Replace the placeholder bucket name before use. It does not grant PutObject.

## Verification

See [detailed test results](tests/test-results.md).

| Evidence | Screenshot |
|---|---|
| VPC resource map | [01 — Network topology](screenshots/01-vpc-resource-map.png) |
| Private routes before peering | [02 — NAT and S3 endpoint](screenshots/02-private-route-table-nat-s3.png) |
| Public web security group | [03 — Inbound rules](screenshots/03-web-security-group.png) |
| EC2 Instance Connect Endpoint group | [04 — Outbound SSH](screenshots/04-connect-endpoint-security-group.png) |
| Public HTTP page | [05 — Browser result](screenshots/05-public-web-server.png) |
| Private internet access and Apache | [06 — NAT and HTTP tests](screenshots/06-private-server-nat-and-http-test.png) |
| Public-to-private application request | [07 — SSH and internal HTTP](screenshots/07-public-to-private-connectivity.png) |
| Read-only S3 permissions | [08 — Download allowed / upload denied](screenshots/08-s3-readonly-access-test.png) |
| Active peering connection | [09 — VPC Peering](screenshots/09-vpc-peering-active.png) |
| Final private route table | [10 — All four routes](screenshots/10-private-route-table-final.png) |
| Private VPC-to-VPC traffic | [11 — Successful ping](screenshots/11-vpc-peering-connectivity-test.png) |

Screenshots show different stages of the lab. AWS account identifiers, public IP addresses and local machine details have been redacted in the screenshots. Private network addresses remain visible to explain routing.

## Troubleshooting

- **SSH private key permissions:** SSH rejected a key on the Windows-mounted filesystem because its permissions were too open. Copying the key to the Linux home directory and restricting permissions with `chmod 400` resolved the issue.
- **Private SSH connection:** The instance had no public IPv4 address, so the public connection method was unsuitable. Selecting the private EC2 Instance Connect Endpoint and correcting security group rules enabled the connection.
- **Apache not responding:** The private application page existed but the HTTP service was not running. Enabling and starting `httpd` resolved the local connection failure.
- **Peering ping failed:** The initial test dropped all packets. The private route table associated with the actual application subnet needed a peering route; after correcting routing and allowing intended ICMP traffic, four replies were received.

## Cleanup

After saving the evidence, terminate the lab EC2 instances when no longer needed, remove the project peering connection and its routes, delete unused endpoints, delete the regional NAT Gateway and release any manually allocated unused Elastic IPs. Empty and delete the training S3 bucket, remove unused project IAM roles/security groups and delete the project VPCs if they are no longer required. Confirm resource deletion and check Billing for ongoing charges. Cleanup has not been verified in this repository.

## Lessons learned

- A route table determines where a packet goes; a security group determines whether traffic is permitted.
- Private subnets can reach the internet through NAT without exposing a public address on each server.
- EC2 Instance Connect Endpoint and the S3 Gateway Endpoint solve different access problems.
- VPC peering needs non-overlapping networks, correct routes in both directions and appropriate security rules.
- Successful application and network tests provide stronger evidence than resource creation alone.
