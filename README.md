<p align="center">
  <img src="./pipeline.svg" width="100%" alt="Omar Sherif — DevOps student. Test, build, then check the running container on /up." />
</p>

<p align="center">
  <strong>I build CI pipelines and test what happens after the container starts.</strong>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/omersherif404">LinkedIn ↗</a> &nbsp; · &nbsp;
  <a href="https://github.com/omarmaher2005p-create/openwa-docker-deployment">OpenWA deployment guide ↗</a>
</p>

## My toolkit

<p align="center">
  <img src="https://skillicons.dev/icons?i=linux,bash,git,githubactions,docker,php,laravel,mysql&amp;theme=dark" width="470" alt="Linux, Bash, Git, GitHub Actions, Docker, PHP, Laravel and MySQL" />
</p>

<p align="center">Currently learning &nbsp; <code>Kubernetes</code> &nbsp; <code>AWS</code></p>

## Laravel CI in practice

On a team project, I built a GitHub Actions workflow that runs PHPUnit with SQLite, builds a Docker image, then checks for HTTP 200 on `/up`.

| 🧪 Testing | ⚡ Docker builds | 💚 Container health |
| :--- | :--- | :--- |
| **53 / 53 passed** | **80s → 48s** | **HTTP 200** |
| Restoring missing seeders fixed 24 failing feature tests locally. | The Docker job took 40% less time in a warm-cache run with Buildx. | A retry loop gives Apache time to start and captures logs if the check fails. |

## [OpenWA on Docker Compose ↗](https://github.com/omarmaher2005p-create/openwa-docker-deployment)

I documented how to run the OpenWA WhatsApp API Gateway with Docker Compose and troubleshoot deployment issues.
