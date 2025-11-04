## Overview

This repository contains:
- **Jenkins CI pipeline** that demonstrates running build steps inside Docker containers, printing Node.js and Maven versions.
- **Ansible playbook** and roles to provision a local Linux host with Docker Engine, Docker Compose plugin, and Nginx.

The setup is intended for a Linux environment (Ubuntu/Debian-based) and a Jenkins agent with Docker available.

## Repository structure

```
.
├── Jenkinsfile
└── ansible/
    ├── playbook.yml
    └── roles/
        ├── docker/
        │   └── tasks/main.yml
        ├── docker_compose/
        │   └── tasks/main.yml
        └── nginx/
            └── tasks/main.yml
```

## Jenkins pipeline

- **Location**: `Jenkinsfile`
- **Stages**:
  - Prints Node.js version inside `node:14.1` container.
  - Prints Maven version inside `maven:3.8.8-eclipse-temurin-17` container.
- **Why Docker?** Ensures consistent toolchain versions on any Jenkins agent that has Docker.

### Prerequisites (Jenkins/agent)
- Jenkins controller and at least one Linux agent.
- The agent that runs the job must have:
  - Docker Engine installed and the Jenkins agent user permitted to run Docker.
  - Network egress to pull images `node:14.1` and `maven:3.8.8-eclipse-temurin-17`.

### How to run
1. In Jenkins, create a Pipeline job pointing to this repository.
2. Use the default Script from SCM so Jenkins picks up the `Jenkinsfile`.
3. Build the job. The console log will include lines like:
   - `Node <major.minor> Rana`
   - `Maven <version> Rana`

### Notes
- The pipeline uses `docker.image(...).inside { ... }` which requires the Docker daemon on the agent.
- No credentials, parameters, or secrets are required for this demo pipeline.

## Ansible provisioning

- **Entry point**: `ansible/playbook.yml`
- **Hosts**: `localhost` using `connection: local`
- **Roles applied**:
  - `docker`: Installs Docker Engine and enables service.
  - `docker_compose`: Ensures Docker Compose plugin is available.
  - `nginx`: Installs and starts Nginx and verifies port 80.

### Prerequisites (local machine)
- Ubuntu/Debian-based Linux.
- Python and Ansible installed.
- Ability to `sudo` (the playbook uses `become: yes`).

Install Ansible on Ubuntu:

```bash
sudo apt update
sudo apt install -y ansible python3-apt
```

### Running the playbook
From the repository root:

```bash
cd ansible
ansible-playbook playbook.yml -K
```

- The `-K` flag prompts for your sudo password if required.
- After completion:
  - `docker --version` should print an installed version.
  - `docker compose version` should succeed.
  - Nginx should be active and listening on port 80.

### Verifying services

```bash
# Docker Engine
sudo systemctl status docker --no-pager

# Docker Compose (plugin)
docker compose version

# Nginx service and HTTP check
sudo systemctl status nginx --no-pager
curl -I http://127.0.0.1/
```

## Troubleshooting

- **Jenkins cannot run Docker**: Ensure the agent user is in the `docker` group and the Docker daemon is running. You may need to re-login after adding the user to the group.
- **Image pull failures**: Confirm internet access and that your environment can reach Docker Hub.
- **Ansible apt-key/apt-repo issues**: Ensure system clock is correct and `ca-certificates` is installed (it is handled by the role’s prerequisites).
- **Nginx port conflict**: If port 80 is in use, stop the conflicting service or adjust your environment before running the playbook.

## Security considerations
- The playbook runs with elevated privileges (`become: yes`). Review tasks before running in production.
- Docker and Nginx are installed from official repositories.

## License

Add your project license here (e.g., MIT, Apache-2.0).

## Maintainers

- Add maintainer names and contact info here.

