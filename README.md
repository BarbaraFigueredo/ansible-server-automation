# Ansible Server Automation

A practical DevOps lab focused on Linux server configuration and automation using Ansible.

## Overview

This project demonstrates how to automate the configuration of a Linux web server using Ansible.

The automation installs Nginx, deploys a custom HTML page, configures the web server through Jinja2 templates, and ensures that the Nginx service is running and enabled at system startup.

The lab uses `localhost` as the managed host, allowing the automation workflow to be tested in a local Linux environment.

## Technologies

- Linux (Ubuntu)
- Ansible
- Nginx
- YAML
- Jinja2
- HTML
- Git

## Project Structure

```text
ansible-server-automation/
├── inventory/
│   ├── hosts.ini
│   └── group_vars/
│       └── webservers.yml
├── playbooks/
│   └── configure-server.yml
├── templates/
│   └── nginx-default.conf.j2
├── files/
│   └── index.html
└── README.md
```

## Automation Features

- Nginx installation and configuration
- Variable-based configuration using `group_vars`
- Dynamic configuration with Jinja2 templates
- HTML application deployment
- Nginx configuration validation
- Service management with Ansible
- Handler execution when configuration changes
- Idempotent automation

## Configuration

The Nginx listening port is defined in:

`inventory/group_vars/webservers.yml`

```yaml
---
nginx_port: 8082
```

The Jinja2 template uses this variable to generate the Nginx configuration dynamically.

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/ansible-server-automation.git
cd ansible-server-automation
```

### 2. Check the inventory

```bash
cat inventory/hosts.ini
```

### 3. Run the playbook

```bash
ansible-playbook -i inventory/hosts.ini playbooks/configure-server.yml -K
```

The `-K` option prompts for the sudo password required to execute privileged tasks.

### 4. Access the application

Open:

`http://localhost:8082`

Or test it using:

```bash
curl http://localhost:8082
```

## Validation

The playbook validates the Nginx configuration using `nginx -t` and ensures that the service is running and enabled at startup.

The project was also tested through repeated playbook executions. When the desired configuration was already applied, Ansible reported no additional changes.

## Learning Objectives

This lab was developed to practice infrastructure automation concepts, including:

- Ansible inventories and host groups
- Variables and group variables
- Jinja2 templates
- Ansible modules and handlers
- Linux service management
- Privilege escalation
- Idempotency and configuration management

## Scope

This repository represents a local hands-on lab for learning and demonstrating Ansible automation. It does not represent a production deployment or a multi-server environment.

## Screenshots

### Nginx Application

The application page served by Nginx after Ansible configuration.

![Nginx Application](screenshots/nginx-working.png)

### Ansible Execution

Successful Ansible playbook execution, demonstrating server configuration and idempotency.

![Ansible Execution](screenshots/ansible-execution.png)