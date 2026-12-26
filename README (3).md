# Website Automation & Deployment using Docker and Jenkins

A static website packaged with Docker, deployed to AWS EC2 through a Jenkins CI/CD pipeline, with infrastructure managed by Terraform and monitored by CloudWatch.

## Architecture

```mermaid
flowchart LR
    Dev[Developer] -->|git push| Git[GitHub]
    Git -->|webhook| J[Jenkins]
    J -->|build, validate, push| Hub[GitHub Container Registry]
    J -->|SSH deploy| EC2
    Hub -->|pull image| EC2
    TF[Terraform] -->|provisions| VPC
    subgraph VPC[AWS VPC - public subnet]
        EC2[EC2: Docker + Nginx]
    end
    User[Visitor] -->|HTTP 80| EC2
    EC2 -->|metrics| CW[CloudWatch dashboard and alarms]
    CW -->|SNS| Mail[Email alert]
```

## Features

- Automated build, validation and deployment with a Jenkins pipeline
- Containerized application using Docker
- VPC, subnet, security group and EC2 provisioned with Terraform
- CloudWatch dashboard with CPU and status-check alarms

## Tech Stack

AWS (VPC, EC2, CloudWatch, SNS), Terraform, Jenkins, Docker, GitHub Container Registry, Git

## Project Structure

```
.
├── app/            # Website source
├── terraform/      # Infrastructure code
├── Dockerfile
└── Jenkinsfile
```

## Prerequisites

- AWS account with the AWS CLI configured, and an EC2 key pair
- Terraform installed
- A Jenkins server with Docker, plus the Pipeline, Git, GitHub and SSH Agent plugins
- A GitHub personal access token (classic) with the `write:packages` scope

## Setup

**1. Create the infrastructure**

```bash
git clone https://github.com/ruthramoorthikrishnaswamy-ship-it/Website-Automation-Deployment-using-Docker-and-Jenkins.git
cd Website-Automation-Deployment-using-Docker-and-Jenkins/terraform
terraform init
terraform apply -var="key_name=YOUR_KEY" -var="jenkins_cidr=JENKINS_IP/32" -var="alert_email=you@example.com"
```

Confirm the SNS subscription email to receive alerts.

**2. Configure Jenkins**

- Add a username/password credential with ID `ghcr` (username `ruthramoorthikrishnaswamy-ship-it`, password: the GitHub token).
- Add an SSH private key credential with ID `ec2-ssh-key` (username `ec2-user`).
- Create a Pipeline job from this repository using `Jenkinsfile`, with the GitHub hook trigger enabled.
- In GitHub, add a webhook: `http://JENKINS_IP:8080/github-webhook/`

**3. Deploy**

Run **Build with Parameters** and enter the EC2 `public_ip`. The first run registers the parameters, so set their default values in `Jenkinsfile` for webhook builds.

Open `http://EC2_PUBLIC_IP` to view the site.

## Cleanup

```bash
terraform destroy -var="key_name=YOUR_KEY" -var="jenkins_cidr=JENKINS_IP/32" -var="alert_email=you@example.com"
```

## Author

**Ruthramoorthi**, B.Sc. Computer Technology, Rathinam College
GitHub: [ruthramoorthikrishnaswamy-ship-it](https://github.com/ruthramoorthikrishnaswamy-ship-it)
