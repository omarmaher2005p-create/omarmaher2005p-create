# Hi, I'm Omar Sherif 👋

I'm a DevOps student interested in what happens between a Git push and a running application. I build CI pipelines and test containers on Linux.

[LinkedIn](https://www.linkedin.com/in/omersherif404) · [OpenWA deployment guide](https://github.com/omarmaher2005p-create/openwa-docker-deployment)

## Projects

### Laravel CI with GitHub Actions

I built a two-job pipeline for a team project. The first job runs PHPUnit against an in-memory SQLite database. Once the tests pass, the second job builds a Docker image, starts a container and checks that Laravel returns HTTP 200 on `/up`.

| What I investigated | What I changed | Result |
| --- | --- | --- |
| Missing test data | Traced failures to missing Laravel seeders and restored them | All 53 feature tests passed locally |
| Repeated Docker builds | Enabled Buildx layer caching in GitHub Actions | Docker job time fell from 80s to 48s in a warm-cache run |

### [OpenWA deployment with Docker Compose](https://github.com/omarmaher2005p-create/openwa-docker-deployment)

I documented how to run the OpenWA WhatsApp API Gateway with Docker Compose and troubleshoot deployment issues.

## Tools and learning

**Working with** · Linux, Bash, Git, Docker, Docker Compose, GitHub Actions  
**Learning** · Kubernetes and AWS
