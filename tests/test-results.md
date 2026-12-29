# Connectivity and Security Test Results

**Environment:** AWS Europe (Stockholm), `eu-north-1`  
**Date:** 2026-12-29

All outcomes below are based on the captured training session. Public IP addresses have been redacted.

| Test | Source / action | Observed result | Status |
|---|---|---|---|
| Public HTTP | Browser → public EC2 | KH Project - Public Web Server | Pass |
| Private SSH | AWS Console via EC2 Instance Connect Endpoint | Connected to `10.20.4.66` | Pass |
| Private internet egress | Private EC2 → external HTTPS site | HTTP 200 | Pass |
| Local private HTTP | Private EC2 → localhost | Private application page | Pass |
| Internal HTTP | Public EC2 → `10.20.4.66:80` | Private application page | Pass |
| S3 list and download | Private EC2 using instance role | Report listed and downloaded | Pass |
| S3 upload restriction | Private EC2 using instance role | AccessDenied for PutObject | Pass |
| Cross-VPC reachability | Private EC2 → `10.30.1.133` | 4/4 received; 0% loss | Pass |

## 1. Public and private HTTP

[Public browser screenshot](../screenshots/05-public-web-server.png)

Private server:
```bash
systemctl is-active httpd
curl http://localhost
```

Observed: `active` and `<h1>KH Project - Private Application Server</h1>`.

From the public server:
```bash
hostname -I
curl --connect-timeout 5 http://10.20.4.66
```

Observed: source private IP `10.20.1.251` and the private application page.

[Internal HTTP and SSH evidence](../screenshots/07-public-to-private-connectivity.png)

## 2. Private internet egress

```bash
hostname -I
curl -s -o /dev/null -w "HTTP Status: %{http_code}\n" --connect-timeout 5 https://www.google.com
curl https://checkip.amazonaws.com
```

Observed: `10.20.4.66`, HTTP 200 and an external egress address (redacted). The private route table shows the NAT target.

[Runtime evidence](../screenshots/06-private-server-nat-and-http-test.png) · [Routing evidence](../screenshots/02-private-route-table-nat-s3.png)

## 3. Read-only S3 access

Executed from the private application server using its instance role:
```bash
aws s3 ls s3://kh-network-project-2026
aws s3 cp s3://kh-network-project-2026/report.txt /tmp/report.txt
cat /tmp/report.txt
aws s3 cp /tmp/report.txt s3://kh-network-project-2026/test-upload.txt
```

Observed: `report.txt` listed and downloaded. Upload failed with `AccessDenied` because no identity-based policy allowed `s3:PutObject`.

The S3 prefix-list route points to the gateway endpoint. This configuration and successful API calls support the intended private S3 path; a NAT-disabled isolation test or flow-level traffic capture was not performed.

[S3 evidence](../screenshots/08-s3-readonly-access-test.png)

## 4. VPC Peering

```bash
ping -c 4 10.30.1.133
```

Initial attempts: 100% packet loss. Final attempt: 4 packets transmitted, 4 received, 0% packet loss. Average round-trip time: 1.246 ms.

[Active peering](../screenshots/09-vpc-peering-active.png) · [Final private route table](../screenshots/10-private-route-table-final.png) · [Ping result](../screenshots/11-vpc-peering-connectivity-test.png)

## Limitations

The tests demonstrate the specific interactions above, not exhaustive firewall coverage, load balancing, failover, production hardening or every possible IAM operation. The screenshots do not include every security group or the analytics return route configuration. No claims are made about those unrecorded details beyond the successful tested connectivity.
