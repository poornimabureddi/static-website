# Static Website Hosting with CI/CD on AWS S3

## Overview
A responsive portfolio website hosted on AWS S3 with automated CI/CD deployment via GitHub Actions.

## Features
- Responsive HTML/CSS portfolio website
- Auto-deploy to AWS S3 on every git push
- IAM permissions and bucket policies configured
- Route 53 domain routing ready
- Zero manual deployment needed

## Tech Stack
- HTML / CSS
- AWS S3 (Static Hosting)
- GitHub Actions (CI/CD)
- AWS IAM
- Route 53

## How to Deploy

### 1. Create S3 Bucket
```bash
aws s3 mb s3://your-bucket-name
aws s3 website s3://your-bucket-name --index-document index.html
```

### 2. Add GitHub Secrets
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `S3_BUCKET_NAME`

### 3. Push to Main Branch
```bash
git add .
git commit -m "Deploy website"
git push origin main
```
GitHub Actions will auto-deploy! ✅

## Author
B. Poornima | DevOps Engineer
