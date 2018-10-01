@"
# ThousandEyes Network Monitor

## Overview
Real-time network topology visualization system built during my tenure at Cisco ThousandEyes (2018-2021). This system monitors network infrastructure and displays live topology changes for enterprise clients.

## My Role
Full-Stack Cloud Engineer responsible for:
- Building React-based network topology visualization
- Implementing Python backend services on AWS ECS
- Optimizing API performance using Redis caching
- Developing WebSocket connections for real-time updates
- Managing infrastructure with Terraform

## Tech Stack
| Layer | Technology |
|-------|------------|
| Frontend | React, TypeScript, WebSocket |
| Backend | Python, FastAPI |
| Cloud | AWS ECS, RDS, S3 |
| Cache | Redis |
| Database | PostgreSQL |
| Infrastructure | Terraform, Docker |

## Key Achievement
- Reduced API response time by 40% through Redis caching and query optimization

## Project Structure
\`\`\`
├── ecs/                 # ECS task definitions
├── services/           
│   ├── backend/        # FastAPI application
│   └── frontend/       # React application
├── terraform/          # Infrastructure as Code
├── docker-compose.yml  # Local development
├── docker-compose.prod.yml
├── buildspec.yml       # CI/CD pipeline
└── deploy.sh           # Deployment script
\`\`\`

## Run Locally
\`\`\`bash
docker-compose up
\`\`\`

## Deployment
AWS ECS with Terraform and CodeBuild CI/CD pipeline.
"@ | Out-File -FilePath README.md -Encoding utf8