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

## Setup

This lab uses one Linux control node running Ansible and two or more managed nodes reached over SSH.

### 1. Set up the control node

Install Python 3 and pip on the control node.

```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-venv openssh-client
```

#### WSL users: create and activate a virtual environment

When Ansible is installed through WSL, always use a Python virtual environment. This keeps Ansible and its Python dependencies separate from the system installation.

From the project directory:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install ansible
ansible --version
```

The virtual environment must be activated whenever you run Ansible commands:

```bash
source .venv/bin/activate
```

Deactivate it when you finish:

```bash
deactivate
```

### 2. Prepare each managed node

Run these steps on every Debian or Kali Linux managed node:

```bash
sudo apt update
sudo apt install -y python3 openssh-server sudo
sudo systemctl enable --now ssh
```

Confirm that the SSH service is listening:

```bash
sudo systemctl status ssh
```

Each SSH user in the inventory must also have passwordless sudo for Nginx and service management:

```bash
sudo visudo
```

Add a line containing the managed-node username, for example:

```text
sean ALL=(ALL) NOPASSWD:ALL
```

Use a similar entry for `node-2` on the second managed node. Restrict sudo privileges to the required commands for a production environment.

### 3. Create an SSH key on the control node

Create an SSH key pair if one does not already exist:

```bash
ssh-keygen -t ed25519
```

Press Enter to accept the default key location and optionally enter a passphrase.

### 4. Copy SSH keys to the managed nodes

Use `ssh-copy-id` to enable passwordless authentication from the control node:

```bash
ssh-copy-id user@host
ssh-copy-id user@host
```

The first connection will ask to accept the host key and request the managed-node user's password. Subsequent SSH and Ansible connections should authenticate without a password.

Test the connections directly:

```bash
ssh user@host
ssh user@host
```

Exit each SSH session by typing `exit`.

### 5. Configure the inventory

Update `inventory/hosts.ini` with the IP addresses and SSH users for your managed nodes:

```ini
[debian]
node1 ansible_host=IP ansible_user=hostname

[kali]
node2 ansible_host=IP ansible_user=hostname

[linux_servers:children]
debian
kali

[linux_servers:vars]
ansible_python_interpreter=/usr/bin/python3
```

Inspect the effective inventory:

```bash
ansible-inventory --list
ansible-inventory --host node1
ansible-inventory --host node2
```

### 6. Ping the managed nodes from the control node

Ensure the Ansible virtual environment is activated, then test passwordless SSH through Ansible:

```bash
source .venv/bin/activate
ansible linux_servers -m ansible.builtin.ping
```

A successful setup displays `SUCCESS` and `"ping": "pong"` for every managed node. This confirms that Ansible can reach the inventory hosts, authenticate over SSH, and execute Python on them.

## Prerequisites

- Ansible running from an activated Python virtual environment on WSL or Linux
- SSH access to all managed hosts
- Python 3 installed on the managed hosts
- Passwordless SSH configured with `ssh-copy-id`
- Sudo privileges for the SSH users
- Network connectivity between the control node and managed nodes

Verify Ansible and SSH access:

```bash
ansible --version
ssh user@host-ip
ssh user@host-ip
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

## Technical documentation ,  Lessons Learnt && Troubleshooting Guides

For Technical documentation, troubleshooting guides and lessons learnt throughout this project , [ See](docs/troubleshooting.md)
## License

See `LICENSE` for license information.
