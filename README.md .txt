# Secure Docker-Based Lab Environment on AWS

## Project Overview

This project demonstrates a secure and scalable lab environment using Docker containers hosted on AWS EC2 instances. It focuses on deploying cybersecurity tools in isolated containers with enforced security best practices.

## Repository Structure

- Dockerfiles/ : Contains Dockerfile and docker-compose.yml for container setup.
- scripts/ : Automation scripts for AWS EC2 provisioning, IAM user creation, and installing cybersecurity tools.
- configs/ : AWS Security Group and IAM policy JSON files.
- documentation/ : Interim and final project reports, checklists, and guides.
- logs/ : Results from various vulnerability scans and penetration tests.
- tests/ : Scripts used for penetration testing and vulnerability assessments.

## Prerequisites

- AWS account with appropriate permissions.
- AWS CLI installed and configured.
- Docker Engine and Docker Compose installed locally (optional for local testing).
- Basic knowledge of Docker, AWS EC2, and CLI commands.

## Setup Instructions

1. Clone this repository:
 \`\`\`bash
   git clone https://github.com/bozashiva-art/aws-docker-secure-lab.git
   cd aws-docker-secure-lab
   \`\`\`

2. Launch AWS EC2 instance and configure security groups using:
   \`\`\`bash
   ./scripts/aws-ec2-setup.sh
   \`\`\`

3. Install cybersecurity tools inside the instance:
   \`\`\`bash
   ./scripts/install-tools.sh
   \`\`\`

4. Configure IAM users and AWS CLI:
   \`\`\`bash
   ./scripts/iam-user-config.sh
   \`\`\`

5. Deploy Docker containers including Wireshark and others:
   \`\`\`bash
   ./scripts/container-deploy.sh
   \`\`\`

## Usage

- Use Docker Compose for managing multi-container setups:
  \`\`\`bash
  docker-compose up -d
  \`\`\`
