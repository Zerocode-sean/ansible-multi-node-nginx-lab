# Ansible Multi-Node Nginx Lab

A hands-on Ansible lab for configuring multiple Linux servers with Nginx and deploying a customized web page to each host.

## Lab Topology

| Inventory group | Host | Address | User |
| --- | --- | --- | --- |
| `debian` | `node1` | `192.168.47.4` | `sean` |
| `kali` | `node2` | `192.168.49.3` | `darkcoder` |
| `linux_servers` | `node1`, `node2` | — | — |

The playbooks target the `linux_servers` parent group, while host-specific variables customize the generated page.

## Features

- Installs Nginx on Debian-based Linux hosts
- Starts and enables the Nginx service
- Deploys a custom HTML page using an Ansible template
- Uses separate host variables for each managed node
- Supports Nginx configuration reloads through a handler

## Project Structure

```text
.
├── ansible.cfg
├── inventory/
│   ├── hosts.ini
│   ├── group_vars/linux_servers.yml
│   └── host_vars/
│       ├── node1.yml
│       └── node2.yml
├── playbooks/
│   ├── nginx-deploy.yml
│   └── system-info.yml
├── templates/
│   └── index.html
├── docs/
├── requirements.yml
└── .pre-commit-config.yaml
```

## Prerequisites

- Ansible installed on the control machine
- SSH access to all managed hosts
- Python 3 installed on the managed hosts
- Sudo privileges for the SSH users
- Network connectivity between the control machine and managed hosts

Verify Ansible and SSH access:

```bash
ansible --version
ssh sean@192.168.47.4
ssh darkcoder@192.168.49.3
```

## Configure Inventory

The inventory is in `inventory/hosts.ini`. Update the host addresses and SSH users to match your environment.

From the project root, inspect the inventory:

```bash
ansible-inventory --list
ansible-inventory --host node1
ansible-inventory --host node2
```

Test connectivity:

```bash
ansible linux_servers -m ansible.builtin.ping
```

## Variables

Shared variables are in `inventory/group_vars/linux_servers.yml`:

```yaml
nginx_package: nginx
nginx_service: nginx
nginx_web_root: /var/www/html
```

Host-specific variables are stored in `inventory/host_vars/` and control the title, message, and environment displayed on each server.

## Deploy Nginx

Run the deployment playbook:

```bash
ansible-playbook playbooks/nginx-deploy.yml
```

Limit deployment to one host:

```bash
ansible-playbook playbooks/nginx-deploy.yml --limit node1
```

Then open one of the following addresses in a browser:

- <http://192.168.47.4>
- <http://192.168.49.3>

## Gather System Information

Run the system information playbook:

```bash
ansible-playbook playbooks/system-info.yml
```

This play gathers facts and displays each node's operating system and version.

## Check Mode and Verbosity

Preview changes without applying them:

```bash
ansible-playbook playbooks/nginx-deploy.yml --check
```

Increase output detail when troubleshooting:

```bash
ansible-playbook playbooks/nginx-deploy.yml -v
```

## Pre-Commit Checks

The repository uses pre-commit hooks for whitespace, YAML validation, private-key detection, yamllint, and ansible-lint.

Install hooks:

```bash
pre-commit install
```

Run every hook manually:

```bash
pre-commit run --all-files
```

## Troubleshooting

### Host is unreachable

- Confirm the virtual machine is running
- Verify the IP address in `inventory/hosts.ini`
- Confirm SSH connectivity outside Ansible
- Check firewall rules on both the control machine and managed host

### Authentication fails

- Verify `ansible_user` and SSH credentials
- Set up an SSH key for passwordless access if required
- Test with:

```bash
ssh -v <user>@<host-address>
```

### Privilege escalation fails

The Nginx tasks use `become: true`. The SSH user must have passwordless sudo or an appropriate vault variable for the sudo password.

### Inventory is not found

Run commands from the project root and confirm `ansible.cfg` contains:

```ini
inventory = ./inventory/hosts.ini
```

## License

See `LICENSE` for license information.
