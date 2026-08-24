# Ansible

This directory will contain idempotent playbooks for preparing the Linux VM:

- base packages and updates
- Docker installation and daemon validation
- user and SSH configuration
- firewall rules
- k3d, kubectl, and Helm installation
- disk and service checks

Secrets will use Ansible Vault or an external secret mechanism and will never be committed.
