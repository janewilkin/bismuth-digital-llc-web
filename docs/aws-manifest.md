<!-- manifest-spec: v1 -->

# AWS Application Manifest — Bismuth Digital LLC Website

> For use by [bismuth-aws-org](https://github.com/janewilkin/bismuth-aws-org) to provision and maintain infrastructure.
>
> **Infrastructure repo**: `janewilkin/bismuth-aws-org`

## Application Overview

| Field | Value |
|-------|-------|
| **Project name** | Bismuth Digital LLC Website |
| **Project tag** | `bismuth-web` |
| **Source repo** | `janewilkin/bismuth-digital-llc-web` |
| **Application type** | Static site (single-page HTML, no build step) |
| **Deployment tool** | GitHub Actions (`aws s3 sync` + CloudFront invalidation) |
| **Environments** | Production |
| **Region** | us-east-1 |

## Hosting Requirements

### Static Site (S3 + CloudFront)

The site is a single `index.html` file with embedded CSS and SVG. No build step, no dependencies. GitHub Actions syncs the repo root to S3 on push to `main`.

#### S3 Buckets

| Environment | Bucket Name | Purpose |
|-------------|-------------|---------|
| Prod | `bismuth-bismuth-web-prod-us-east-1` | Static site content |

**Bucket configuration:**
- Private — all public access blocked (CloudFront OAC serves content)
- Versioning enabled
- Server-side encryption: SSE-S3
- No static website hosting (CloudFront handles routing)
- No lifecycle rules needed (site content is < 1 MB)

#### CloudFront Distributions

| Environment | Domain | Purpose |
|-------------|--------|---------|
| Prod | `bismuth.digital` | Public-facing company landing page |

**Distribution configuration:**
- Origin: S3 bucket via Origin Access Control (OAC)
- Viewer protocol: HTTPS only (redirect HTTP to HTTPS)
- TLS minimum: TLSv1.2_2021
- Cache policy: `CachingOptimized` (managed policy)
- Compress objects automatically: enabled
- Default root object: `index.html`
- IPv6 enabled
- Price class: `PriceClass_100` (North America + Europe only — minimizes cost)
- Alternate domain names (CNAMEs): `bismuth.digital`, `www.bismuth.digital`

#### ACM Certificates

| Environment | Domain | SANs |
|-------------|--------|------|
| Prod | `bismuth.digital` | `*.bismuth.digital` |

- Region: us-east-1 (required for CloudFront)
- Validation method: DNS (Route53)

#### Route53 DNS Records

DNS zone to be created in bismuth-aws-org at `prod/_global/dns/bismuth-digital/`.

**Records created by the static-site module:**

| Environment | Record | Type | Target |
|-------------|--------|------|--------|
| Prod | `bismuth.digital` | A (alias) | CloudFront distribution |
| Prod | `bismuth.digital` | AAAA (alias) | CloudFront distribution |
| Prod | `www.bismuth.digital` | CNAME | `bismuth.digital` |

#### S3 Bucket Policy

Allow CloudFront OAC read access:
```json
{
  "Statement": [{
    "Effect": "Allow",
    "Principal": { "Service": "cloudfront.amazonaws.com" },
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::bismuth-bismuth-web-prod-us-east-1/*",
    "Condition": {
      "StringEquals": {
        "AWS:SourceArn": "arn:aws:cloudfront::ACCOUNT_ID:distribution/DISTRIBUTION_ID"
      }
    }
  }]
}
```

## Deployment Integration

### GitHub Actions workflow

The workflow triggers on push to `main` and uses OIDC to assume a scoped IAM role for deployment.

**Workflow steps:**
1. Checkout code
2. Configure AWS credentials via OIDC (`aws-actions/configure-aws-credentials`)
3. `aws s3 sync . s3://BUCKET_NAME --exclude '.git/*' --exclude '.github/*' --exclude 'docs/*' --exclude '.claude/*' --exclude 'workflow/*' --delete`
4. `aws cloudfront create-invalidation --distribution-id DISTRIBUTION_ID --paths '/*'`

### IAM permissions required for deployment

The GitHub Actions OIDC role needs:

```json
{
  "Statement": [
    {
      "Sid": "S3Deploy",
      "Effect": "Allow",
      "Action": [
        "s3:ListBucket",
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject"
      ],
      "Resource": [
        "arn:aws:s3:::bismuth-bismuth-web-prod-us-east-1",
        "arn:aws:s3:::bismuth-bismuth-web-prod-us-east-1/*"
      ]
    },
    {
      "Sid": "CloudFrontInvalidation",
      "Effect": "Allow",
      "Action": "cloudfront:CreateInvalidation",
      "Resource": "arn:aws:cloudfront::*:distribution/*"
    }
  ]
}
```

### OIDC Trust Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {
      "Federated": "arn:aws:iam::ACCOUNT_ID:oidc-provider/token.actions.githubusercontent.com"
    },
    "Action": "sts:AssumeRoleWithWebIdentity",
    "Condition": {
      "StringEquals": {
        "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
      },
      "StringLike": {
        "token.actions.githubusercontent.com:sub": "repo:janewilkin/bismuth-digital-llc-web:ref:refs/heads/main"
      }
    }
  }]
}
```

## Proposed Terragrunt Layout

```
bismuth-aws-org/
├── modules/
│   └── static-site/              # Reusable module (already exists)
├── _envcommon/
│   └── services/
│       └── static-site.hcl       # Shared config (already exists)
├── prod/
│   ├── _global/
│   │   └── dns/
│   │       └── bismuth-digital/  # New DNS zone
│   │           └── terragrunt.hcl
│   └── us-east-1/
│       └── services/
│           └── bismuth-web/      # New static site deployment
│               └── terragrunt.hcl
```

**Note:** This project reuses the existing `modules/static-site/` module from the trans-disco deployment. No new modules are needed. The OIDC provider and GitHub Actions IAM role may require a new module or additions to an existing one if not already provisioned.

## Expected Module Outputs

| Output | Description | Consumer |
|--------|-------------|----------|
| `s3_bucket_name` | Bucket name for content sync | GitHub Actions workflow |
| `cloudfront_distribution_id` | Distribution ID for cache invalidation | GitHub Actions workflow |
| `cloudfront_domain_name` | CloudFront domain (e.g., `d1234.cloudfront.net`) | Verification |
| `acm_certificate_arn` | Certificate ARN | Reference |
| `site_url` | Full HTTPS URL (`https://bismuth.digital`) | Verification |

## Dependencies

| Dependency | Status | Notes |
|------------|--------|-------|
| Route53 zone — `bismuth.digital` | ❌ Not built | Provision in `prod/_global/dns/bismuth-digital/` |
| Domain registration — `bismuth.digital` | ❓ Pending | Register in management account, point NS to prod zone |
| S3 bucket — Prod | ❌ Not built | `bismuth-bismuth-web-prod-us-east-1` |
| ACM certificate — Prod | ❌ Not built | `bismuth.digital` + `*.bismuth.digital` |
| CloudFront distribution — Prod | ❌ Not built | HTTPS, OAC, PriceClass_100 |
| GitHub OIDC provider | ❓ Pending | May already exist in prod account from other workflows |
| GitHub Actions IAM role | ❌ Not built | Scoped to this repo + S3 + CloudFront |

## Cost Estimate

| Resource | Monthly Cost |
|----------|-------------|
| S3 storage (< 1 MB) | ~$0.01 |
| CloudFront transfer (< 1 GB/mo) | ~$0.09 |
| Route53 hosted zone | $0.50 |
| Route53 queries (< 100K) | ~$0.04 |
| ACM certificate | Free |
| **Total** | **~$0.64/mo** |

## Non-Requirements

These are explicitly **not needed** for this application:

- **No build step** — site is a single HTML file with embedded CSS/SVG
- **No QA environment** — simple landing page, changes are low-risk
- **No server-side compute** — no Lambda, ECS, or EC2
- **No database** — no data storage
- **No WAF** — public landing page, no sensitive content
- **No CloudFront Functions** — no URL rewriting needed (single index.html), no auth
- **No access logging** — minimal traffic, not needed at this stage
- **No lifecycle rules** — site content is trivially small

---

## Verification Log

| Date | Manifest Version | Verified By | Status | Notes |
|------|-----------------|-------------|--------|-------|
| *(no entries yet)* | | | | |

> **Log format:** After each `terragrunt plan` or `terragrunt apply` against this manifest's resources in bismuth-aws-org, add a row recording the date, which version of the manifest was checked, who verified, and the outcome. This creates an audit trail between the manifest and the actual AWS state.
