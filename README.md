# Deployment Pipeline

## Features
- GitHub Actions CI (lint, test, docker build)
- Feature branch workflow
- Semantic versioning
- Rollback simulation

## Commands
```bash
docker build -t app .
docker run -p 5000:5000 app
