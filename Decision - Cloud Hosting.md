> **Spec Layer:** Decision | [Spec Index](README.md)

# Decision: Cloud Hosting

---

## AWS

The backend and all cloud infrastructure are hosted on AWS.

**Why:** Mature managed services for the required stack (compute, PostgreSQL via RDS, cold object storage via S3, CDN via CloudFront). Strong operational tooling (CloudWatch, IAM, VPC) and broad ecosystem support for .NET workloads.
