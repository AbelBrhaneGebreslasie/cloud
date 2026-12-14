# Cloud DevOps Week 2: Networking & IAM Fundamentals

## 1. Subnetting Challenge (`10.0.0.0/24` -> 4 Subnets)
- **Borrowed bits:** 2 bits ($2^2 = 4$ subnets)
- **New prefix:** `/26` ($24 + 2 = 26$)
- **Host bits remaining:** 6 bits ($32 - 26 = 6$)
- **Addresses per subnet:** 64 ($2^6 = 64$)
- **AWS usable hosts per subnet:** 59 ($64 - 5$ reserved addresses by AWS; conventional classroom usable hosts = 62)

| Subnet | CIDR | Network Address | Full Range | Conventional Usable | Broadcast | AWS Usable |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `10.0.0.0/26` | `10.0.0.0` | `10.0.0.0` – `10.0.0.63` | `.1` – `.62` | `10.0.0.63` | 59 |
| 2 | `10.0.0.64/26` | `10.0.0.64` | `10.0.0.64` – `10.0.0.127` | `.65` – `.126` | `10.0.0.127` | 59 |
| 3 | `10.0.0.128/26` | `10.0.0.128` | `10.0.0.128` – `10.0.0.191` | `.129` – `.190` | `10.0.0.191` | 59 |
| 4 | `10.0.0.192/26` | `10.0.0.192` | `10.0.0.192` – `10.0.0.255` | `.193` – `.254` | `10.0.0.255` | 59 |

## 2. Practical Lab: Diagnose DNS and IAM

### Scenario A: University Portal
1. **Domain name does not resolve:** DNS resolution layer.
2. **Domain resolves, but connection times out:** Network path, routing, firewall, or endpoint reachability layer.
3. **Browser reports a TLS certificate error:** TLS / HTTPS certificate validation layer.
4. **Server returns HTTP 403:** Application or access-control layer (request reached the server, but access is forbidden).

### Scenario B: Course Document (`arn:aws:s3:::example-bucket/course-notes.pdf`)
- **Relevant permission:** `s3:GetObject` scoped to `arn:aws:s3:::example-bucket/course-notes.pdf` (or `example-bucket/*`).
- **What `s3:GetObject` allows:** Retrieving/reading the object when permitted.
- **Why the request might still fail:** An applicable **Explicit Deny**, S3 bucket policy/controls, or network path/endpoint issues to S3.
- **Why `s3:GetObject` does not grant `s3:ListBucket`:** They are distinct actions with different resource scopes (`s3:ListBucket` applies to the bucket resource rather than individual object keys).
```[cite: 10]

ከለጠፍከው በኋላ **Commit changes...** -> **Commit changes** ብለህ አስቀምጠው። ካስቀመጥከው በኋላ የአሳሹን URL ኮፒ አድርገህ ለአማካሪህ መላክ ትችላለህ!
