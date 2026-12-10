# Jenkins-Terra

A Jenkins pipeline and Terraform configuration that build an Nginx Docker image and run a restaurant landing page in a Docker container.

## Repository contents

| File | Purpose |
| --- | --- |
| `Jenkinsfile` | Defines the Jenkins pipeline stages for pulling source, initializing Terraform, planning, validating, and applying the configuration. |
| `main.tf` | Builds `my-docker-image:latest` from the repository Dockerfile and starts `my-running-container`. |
| `provider.tf` | Configures Terraform to use the Docker provider and the Docker socket. |
| `Dockerfile` | Creates an Nginx image containing `index.html` and `food4png.png`. |
| `index.html` | The static restaurant website served by Nginx. |
| `food4png.png` | Image displayed by the landing page. |

## How the pipeline works

The Jenkins pipeline uses `agent any` and runs these stages:

1. **Pull** — checks out `https://github.com/nivas-22/Jenkins-Terra.git`.
2. **terraform init** — downloads provider plugins and initializes the Terraform working directory.
3. **terraform plan** — creates an execution plan without changing infrastructure.
4. **terraform validate** — checks the Terraform configuration syntax and consistency.
5. **terraform apply** — runs `terraform ${Action} --auto-approve`, where `${Action}` is supplied by Jenkins as a build parameter.

## Jenkins setup

Create a parameterized Jenkins job and add a parameter named `Action`.

Use either:

- `apply` to create or update the Docker image and container.
- `destroy` to remove the infrastructure created by Terraform.

Because the apply stage constructs `terraform ${Action} --auto-approve`, the Jenkins agent must run commands in the repository directory and the `Action` value must be an allowed Terraform subcommand.

## Docker and network behavior

- The Docker image is named `my-docker-image:latest`.
- The container is named `my-running-container`.
- Nginx listens on container port `80`.
- Port `8081` on the Docker host maps to port `80` in the container.
- Open `http://localhost:8081` after Terraform successfully starts the container.

The Docker provider connects to Docker through:

```text
unix:///var/run/docker.sock
```

## Prerequisites

- Jenkins with Linux shell support
- Git
- Terraform
- Docker Engine
- Docker socket access on the Jenkins agent
- Jenkins build parameter named `Action`
- Network access to the Docker provider plugin and Git repository

## Run locally

From the repository root:

```bash
terraform init
terraform validate
terraform plan
terraform apply --auto-approve
```

Open `http://localhost:8081`.

To remove the Docker resources:

```bash
terraform destroy --auto-approve
```

## Notes

- `provider.tf` pins the Docker provider to version `2.16.0`.
- The Jenkins checkout URL belongs to `nivas-22/Jenkins-Terra.git`; verify that it points to the intended repository before running the pipeline.
- `Dockerfile` exposes port `8081`, but Nginx is actually configured to listen on its default HTTP port `80`. Terraform controls the host-to-container port mapping.
