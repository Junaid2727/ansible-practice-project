# Ansible Practice Project

A hands-on Ansible project built on Azure VMs covering core automation concepts.

## Infrastructure
- 1 Ansible Control Node (Ubuntu 22.04)
- 1 Ansible Target Node (Ubuntu 22.04)
- Cloud Provider: Microsoft Azure

## Project Structure
ansible-project/
├── ansible.cfg          # Ansible configuration
├── inventory.ini        # Target hosts inventory
├── site.yml             # Main playbook using roles
├── secrets.yml          # Ansible vault encrypted secrets
├── handlers-playbook.yml # Handlers and notify practice
├── loops-playbook.yml   # Loops and conditions practice
├── vault-playbook.yml   # Ansible vault practice
└── roles/
    └── webserver/       # Nginx webserver role
        ├── tasks/       # Role tasks
        ├── handlers/    # Role handlers
        ├── templates/   # Jinja2 templates
        └── defaults/    # Default variables

## Concepts Covered
- Inventory management (static)
- Playbooks, plays and tasks
- Variables and defaults
- Handlers and notify
- Loops and conditions
- Ansible Vault for secrets management
- Ansible Roles with standard structure
- Jinja2 templates

## Prerequisites
- Ansible installed on control node
- SSH key based authentication configured
- Target nodes accessible via SSH

## Usage

### Run main playbook
ansible-playbook site.yml

### Run with vault password
ansible-playbook vault-playbook.yml --ask-vault-pass

### Test connectivity
ansible webservers -m ping

## Author
Tom | DevOps & Cloud Engineer
