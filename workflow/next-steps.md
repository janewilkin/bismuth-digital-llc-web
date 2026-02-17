# Next Steps — Bismuth Digital LLC Website

Tracking current, planned, and completed work for deploying the site to AWS S3 + CloudFront.

## Completed

- [x] Create landing page (`index.html`)
- [x] Create AWS manifest (`docs/aws-manifest.md`) following bismuth-aws-org v1 spec
- [x] Replace GitHub Pages workflow with S3 deployment workflow (`.github/workflows/static.yml`)

## Current

- [ ] Register `bismuth.digital` domain in management account
- [ ] Create Route53 hosted zone at `prod/_global/dns/bismuth-digital/` in bismuth-aws-org

## Planned

- [ ] Deploy `modules/static-site/` for bismuth-web at `prod/us-east-1/services/bismuth-web/` in bismuth-aws-org
  - S3 bucket, CloudFront distribution, ACM certificate, Route53 records
- [ ] Set up GitHub OIDC provider in prod account (if not already provisioned)
- [ ] Create GitHub Actions IAM role scoped to this repo's S3 bucket + CloudFront
- [ ] Configure repository variables in GitHub:
  - `AWS_DEPLOY_ROLE_ARN` — the OIDC role ARN
  - `CLOUDFRONT_DISTRIBUTION_ID` — from `terragrunt output`
- [ ] Point NS records from domain registrar to the Route53 hosted zone
- [ ] First push to `main` to trigger deployment and verify end-to-end

## Post-Launch

- [ ] Update manifest verification log after first successful deployment
- [ ] Disable GitHub Pages if previously enabled on the repo
