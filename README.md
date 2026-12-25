# Roboshop-Ansible-V2

Automated configuration management for the **RoboShop** microservices e-commerce application on AWS using **Ansible Roles**, **Jinja2 templates**, **Ansible Vault**, and **AWS Secrets Manager** (V2).

## Overview

This repository upgrades the standalone V1 playbooks into a modular, reusable **Ansible Roles** architecture. Shared logic is centralized in the `common` role, sensitive credentials are managed via `group_vars/all/vault.yaml` and AWS Secrets Manager, and all 10 RoboShop components are orchestrated from a single entry-point playbook (`main.yaml`).

## Repository Structure

```text
Roboshop-Ansible-V2/
├── group_vars/
│   └── all/
│       ├── main.yaml
│       └── vault.yaml
├── roles/
│   ├── common/
│   │   └── tasks/
│   ├── mongodb/
│   ├── redis/
│   │   └── tasks/
│   ├── mysql/
│   │   └── tasks/
│   ├── rabbitmq/
│   ├── catalogue/
│   ├── user/
│   ├── cart/
│   ├── shipping/
│   ├── payment/
│   └── frontend/
├── ansible.cfg
├── inventory.ini
└── main.yaml
```

## File & Role Breakdown

| Category | Path | Purpose |
| :--- | :--- | :--- |
| **Ansible Config & Inventory** | `ansible.cfg`, `inventory.ini` | Ansible defaults (log path, vault settings, inventory) and target host definitions |
| **Variables & Secrets** | `group_vars/all/main.yaml`, `group_vars/all/vault.yaml` | Shared environment variables and encrypted Ansible Vault / AWS Secrets Manager credentials |
| **Master Playbook** | `main.yaml` | Entry-point playbook that executes the component roles across the target inventory |
| **Shared Role** | `roles/common/` | Reusable tasks shared across multiple RoboShop services |
| **Database & Broker Roles** | `roles/mongodb/`, `roles/redis/`, `roles/mysql/`, `roles/rabbitmq/` | Installs and configures stateful data stores and the message broker |
| **Backend Microservice Roles** | `roles/catalogue/`, `roles/user/`, `roles/cart/`, `roles/shipping/`, `roles/payment/` | Deploys and configures backend APIs with systemd units and templates |
| **Frontend Role** | `roles/frontend/` | Installs and configures Nginx reverse proxy (`roboshop.conf.j2`) for the web UI |

## Prerequisites

- **Ansible** installed on the control node
- **AWS CLI / IAM permissions** configured if fetching credentials from AWS Secrets Manager
- **Ansible Vault password** (configured via `ansible.cfg` or passed at runtime)
- Target **AWS EC2 instances** running and reachable via SSH (with your `.pem` key)

## Setup & Usage

### 1. Clone the repository

```bash
git clone [https://github.com/anilkumarpatnana/Roboshop-Ansible-V2.git](https://github.com/anilkumarpatnana/Roboshop-Ansible-V2.git)
cd Roboshop-Ansible-V2
```

### 2. Update inventory and variables

- Verify target host IPs or DNS names in `inventory.ini`.
- Ensure your SSH user, key path, and environment variables in `group_vars/all/main.yaml` match your environment.
- Confirm your Ansible Vault password file or prompt settings in `ansible.cfg` can decrypt `group_vars/all/vault.yaml`.

### 3. Run the master playbook

Execute the full stack
