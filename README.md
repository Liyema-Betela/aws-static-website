
# AWS Static Website Hosting with Automated CI/CD

## Project Overview

This project demonstrates how to build, host, and automatically deploy a personal portfolio website using Amazon Web Services (AWS) and GitHub Actions.

The website is hosted on Amazon S3 and delivered securely through Amazon CloudFront. A CI/CD pipeline automates website deployments whenever changes are pushed to the main branch of the GitHub repository.

The project also uses AWS IAM OpenID Connect (OIDC) authentication to allow GitHub Actions to access AWS securely without storing long-term AWS access keys.

## Live Website

**Website:** https://d1j6rsha1d6xor.cloudfront.net

**GitHub Repository:** https://github.com/Liyema-Betela/aws-static-website

## Architecture

The deployment workflow follows this process:

1. Website source code is maintained in GitHub.
2. Changes are pushed to the main branch.
3. GitHub Actions automatically starts the deployment workflow.
4. GitHub authenticates with AWS using IAM OIDC.
5. Website files are uploaded to Amazon S3.
6. CloudFront cache is automatically invalidated.
7. Visitors receive the updated website through CloudFront.

## AWS Services Used

| Service | Purpose |
|---|---|
| Amazon S3 | Stores and hosts website files |
| Amazon CloudFront | Distributes website content over HTTPS |
| AWS IAM | Manages permissions and access |
| AWS IAM OIDC | Provides secure authentication between GitHub and AWS |
| AWS STS | Provides temporary security credentials |

## Technologies Used

- HTML5
- CSS3
- Git
- GitHub
- GitHub Actions
- YAML
- AWS CLI
- Amazon S3
- Amazon CloudFront
- AWS IAM
- OpenID Connect (OIDC)

## CI/CD Pipeline

GitHub Actions is configured to automatically deploy the website whenever code is pushed to the main branch.

The pipeline performs the following tasks:

- Checks out the latest repository code.
- Authenticates with AWS using GitHub OIDC.
- Uploads website files to the S3 bucket.
- Creates a CloudFront cache invalidation.

This removes the need for manual website uploads and manual cache invalidations.

## Security Configuration

The project uses AWS IAM OIDC federation to establish a trusted connection between GitHub Actions and AWS.

Key security measures include:

- No long-term AWS access keys stored in GitHub.
- Temporary AWS credentials through AWS STS.
- IAM trust policy restricted to the specific GitHub repository and main branch.
- Least-privilege permissions for S3 uploads and CloudFront invalidations.

## Project Structure

```text
aws-static-website/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── index.html
├── style.css
└── README.md
```

## Skills Demonstrated

- Static website hosting on AWS.
- CloudFront content distribution.
- Infrastructure access management using AWS IAM.
- Secure GitHub-to-AWS authentication using OIDC.
- CI/CD pipeline implementation.
- Automated deployments using GitHub Actions.
- AWS CLI operations.
- Git version control.

## Author

**Liyema Betela**

Cloud|DevOps|Engineer

GitHub: https://github.com/Liyema-Betela

Email: betelaliyema@gmail.com
