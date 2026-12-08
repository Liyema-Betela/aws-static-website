
# AWS Static Website Hosting with Automated CI/CD

## Project Overview

This project demonstrates how to build, host, and automatically deploy a personal portfolio website using Amazon Web Services (AWS) and GitHub Actions.

The website is hosted on Amazon S3 and delivered through Amazon CloudFront over HTTPS.

A CI/CD pipeline automates deployments whenever approved changes are merged into the `main` branch of the GitHub repository.

The project also uses AWS IAM OpenID Connect (OIDC) authentication to allow GitHub Actions to access AWS securely without storing long-term AWS access keys.

## Live Website

**Website:** https://d1j6rsha1d6xor.cloudfront.net

**GitHub Repository:** https://github.com/Liyema-Betela/aws-static-website

## Architecture

The deployment workflow follows this process:

1. Website source code is maintained in GitHub.
2. New changes are developed in the `development` branch.
3. Changes are pushed to GitHub.
4. A Pull Request is created to merge changes into `main`.
5. Changes are reviewed before manually merging.
6. GitHub Actions automatically starts the deployment workflow after changes reach `main`.
7. GitHub authenticates with AWS using IAM OIDC.
8. Website files are uploaded to Amazon S3.
9. CloudFront cache is automatically invalidated.
10. Visitors receive the updated website through CloudFront.

## Project Screenshots

### Live Portfolio Website
![Live Portfolio Website](screenshots/Live%20portfolio%20website.png)

### Successful GitHub Actions Deployment
![Successful GitHub Actions Deployment](screenshots/Successful%20GitHub%20Actions%20deployment.png)

### AWS CloudFront Distribution
![AWS CloudFront Distribution](screenshots/AWS%20CloudFront%20distribution.png)

### GitHub Pull Request
![GitHub Pull Request](screenshots/GitHub%20Pull%20Request.png)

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

GitHub Actions is configured to automatically deploy the website whenever code is pushed to the `main` branch.

The pipeline performs the following tasks:

- Checks out the latest repository code.
- Authenticates with AWS using GitHub OIDC.
- Uploads website files to the S3 bucket.
- Creates a CloudFront cache invalidation.

This removes the need for manual website uploads and manual cache invalidations.

## Git Branching and Pull Request Workflow

This project uses a Git branching strategy to manage website updates and protect the production environment.

### Branches

- `main`: Production branch containing the live website.
- `development`: Branch used for developing and testing new changes.

### Development Process

1. Switch to the `development` branch.
2. Make changes to the website or project files.
3. Commit the changes locally.
4. Push changes to the `development` branch.
5. Create a Pull Request from `development` into `main`.
6. Review the changes on GitHub.
7. Manually merge the Pull Request into `main` when satisfied.

### Branch Protection

The `main` branch is protected using GitHub Rulesets.

The protection rules include:

- Require a Pull Request before merging.
- Require conversations to be resolved before merging.
- Block force pushes.
- Restrict deletion of the protected branch, if enabled.

This workflow helps prevent unreviewed changes from reaching the production website.

## Security Configuration

The project uses AWS IAM OIDC federation to establish a trusted connection between GitHub Actions and AWS.

Key security measures include:

- No long-term AWS access keys stored in GitHub.
- Temporary AWS credentials through AWS STS.
- IAM trust policy restricted to the specific GitHub repository and `main` branch.
- Limited IAM permissions for S3 uploads and CloudFront invalidations.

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
- AWS IAM access management.
- Secure GitHub-to-AWS authentication using OIDC.
- CI/CD pipeline implementation.
- Automated deployments using GitHub Actions.
- Git branching and version control.
- Pull Request workflows.
- AWS CLI operations.

## Author

**Liyema Betela**

AWS | Cloud | DevOps | Engineer

GitHub: https://github.com/Liyema-Betela

Email: betelaliyema@gmail.com
