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

This lab uses one Linux control node running Ansible and two or more managed nodes reached over SSH.darkcoder@DARKCODER:~/ansible-multi-node-nginx-lab$ git commit -m "Ansible Jinja2 templates"
[WARNING] Unstaged files detected.
[INFO] Stashing unstaged files to /home/darkcoder/.cache/pre-commit/patch1796567536-17796.
trim trailing whitespace.................................................Failed
- hook id: trailing-whitespace
- exit code: 1
- files were modified by this hook

Fixing playbooks/nginx-deploy.yml

fix end of files.........................................................Failed
- hook id: end-of-file-fixer
- exit code: 1
- files were modified by this hook

Fixing inventory/host_vars/node1.yml
Fixing inventory/host_vars/node2.yml
Fixing templates/index.html

check yaml...............................................................Passed
detect private key.......................................................Passed
yamllint.................................................................Passed
ansible-lint.............................................................Failed
- hook id: ansible-lint
- exit code: 2

INFO     Identified /home/darkcoder/ansible-multi-node-nginx-lab as project root due .git directory.
/home/darkcoder/.cache/pre-commit/repoj03jefpw/py_env-python3.12/lib/python3.12/site-packages/ansible/_internal/_ssh/_ssh_agent.py:18: CryptographyDeprecationWarning: DSA is deprecated and support will be removed in a future release. Use a more modern signature algorithm.
  from cryptography.hazmat.primitives.asymmetric.dsa import (
INFO     Collection paths was patched to include extra directories /home/darkcoder/.ansible/collections,/usr/share/ansible/collections,/home/darkcoder/.cache/pre-commit/repoj03jefpw/py_env-python3.12/lib/python3.12/dist-packages,/home/darkcoder/.cache/pre-commit/repoj03jefpw/py_env-python3.12/lib/python3/dist-packages,/home/darkcoder/.cache/pre-commit/repoj03jefpw/py_env-python3.12/local/lib/python3.12/dist-packages,/home/darkcoder/.cache/pre-commit/repoj03jefpw/py_env-python3.12/lib/python3.12/site-packages
INFO     Set ANSIBLE_LIBRARY=/home/darkcoder/ansible-multi-node-nginx-lab/.ansible/modules:/home/darkcoder/.ansible/plugins/modules:/usr/share/ansible/plugins/modules
INFO     Set ANSIBLE_COLLECTIONS_PATH=/home/darkcoder/ansible-multi-node-nginx-lab/.ansible/collections:/home/darkcoder/.ansible/collections:/usr/share/ansible/collections:/home/darkcoder/.cache/pre-commit/repoj03jefpw/py_env-python3.12/lib/python3.12/dist-packages:/home/darkcoder/.cache/pre-commit/repoj03jefpw/py_env-python3.12/lib/python3/dist-packages:/home/darkcoder/.cache/pre-commit/repoj03jefpw/py_env-python3.12/local/lib/python3.12/dist-packages:/home/darkcoder/.cache/pre-commit/repoj03jefpw/py_env-python3.12/lib/python3.12/site-packages
INFO     Set ANSIBLE_ROLES_PATH=/home/darkcoder/ansible-multi-node-nginx-lab/.ansible/roles:/home/darkcoder/.ansible/roles:/usr/share/ansible/roles:/etc/ansible/roles
INFO     Running ansible-galaxy collection install -v -r /home/darkcoder/ansible-multi-node-nginx-lab/requirements.yml
INFO     Loading ignores from .gitignore
INFO     Executing syntax check on playbook playbooks/system-info.yml (0.99s)
INFO     Executing syntax check on playbook playbooks/nginx-deploy.yml (1.02s)
WARNING  Listing 5 violation(s) that are fatal
schema[vars]: $ 'environment' does not match any of the regexes: '^(?!(False|None|True|and|any_errors_fatal|as|assert|async|await|become|become_exe|become_flags|become_method|become_user|break|check_mode|class|collections|connection|continue|debugger|def|del|diff|elif|else|environment|except|fact_path|finally|for|force_handlers|from|gather_facts|gather_subset|gather_timeout|global|handlers|hosts|if|ignore_errors|ignore_unreachable|import|in|is|lambda|max_fail_percentage|module_defaults|name|no_log|nonlocal|not|or|order|pass|port|post_tasks|pre_tasks|raise|remote_user|return|roles|run_once|serial|strategy|tags|tasks|throttle|timeout|try|validate_argspec|vars|vars_files|vars_prompt|while|with|yield)$)[a-zA-Z_][\\w]*$'. See https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_variables.html
inventory/host_vars/node1.yml:1  Returned errors will not include exact line numbers, but they will mention
the schema name being used as a tag, like ``schema[playbook]``,
``schema[tasks]``.

This rule is not skippable and stops further processing of the file.

If incorrect schema was picked, you might want to either:

* move the file to standard location, so its file is detected correctly.
* use ``kinds:`` option in linter config to help it pick correct file type.
[/]

var-naming[no-reserved]: Variables names must not be Ansible reserved names. (environment) (vars: environment)
inventory/host_vars/node1.yml:4:1

schema[vars]: $ 'environment' does not match any of the regexes: '^(?!(False|None|True|and|any_errors_fatal|as|assert|async|await|become|become_exe|become_flags|become_method|become_user|break|check_mode|class|collections|connection|continue|debugger|def|del|diff|elif|else|environment|except|fact_path|finally|for|force_handlers|from|gather_facts|gather_subset|gather_timeout|global|handlers|hosts|if|ignore_errors|ignore_unreachable|import|in|is|lambda|max_fail_percentage|module_defaults|name|no_log|nonlocal|not|or|order|pass|port|post_tasks|pre_tasks|raise|remote_user|return|roles|run_once|serial|strategy|tags|tasks|throttle|timeout|try|validate_argspec|vars|vars_files|vars_prompt|while|with|yield)$)[a-zA-Z_][\\w]*$'. See https://docs.ansible.com/projects/ansible/latest/playbook_guide/playbooks_variables.html
inventory/host_vars/node2.yml:1  Returned errors will not include exact line numbers, but they will mention
the schema name being used as a tag, like ``schema[playbook]``,
``schema[tasks]``.

This rule is not skippable and stops further processing of the file.

If incorrect schema was picked, you might want to either:

* move the file to standard location, so its file is detected correctly.
* use ``kinds:`` option in linter config to help it pick correct file type.
[/]

var-naming[no-reserved]: Variables names must not be Ansible reserved names. (environment) (vars: environment)
inventory/host_vars/node2.yml:4:1

syntax-check[specific]: conflicting action statements: ansible.builtin.template, handlers
playbooks/nginx-deploy.yml:20:7

Read documentation for instructions on how to ignore specific rule violations.

# Rule Violation Summary

  1 syntax-check profile:min tags:core,unskippable
  2 schema profile:min tags:core
  2 var-naming profile:min tags:idiom

Failed: 5 failure(s), 0 warning(s) in 8 files processed of 16 encountered.

[WARNING] Stashed changes conflicted with hook auto-fixes... Rolling back fixes...
[INFO] Restored changes from /home/darkcoder/.cache/pre-commit/patch1796567536-17796.
darkcoder@DARKCODER:~/ansible-multi-node-nginx-lab$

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

Use a similar entry for `darkcoder` on the second managed node. Restrict sudo privileges to the required commands for a production environment.

### 3. Create an SSH key on the control node

Create an SSH key pair if one does not already exist:

```bash
ssh-keygen -t ed25519
```

Press Enter to accept the default key location and optionally enter a passphrase.

### 4. Copy SSH keys to the managed nodes

Use `ssh-copy-id` to enable passwordless authentication from the control node:

```bash
ssh-copy-id sean@192.168.47.4
ssh-copy-id darkcoder@192.168.49.3
```

The first connection will ask to accept the host key and request the managed-node user's password. Subsequent SSH and Ansible connections should authenticate without a password.

Test the connections directly:

```bash
ssh sean@192.168.47.4
ssh darkcoder@192.168.49.3
```

Exit each SSH session by typing `exit`.

### 5. Configure the inventory

Update `inventory/hosts.ini` with the IP addresses and SSH users for your managed nodes:

```ini
[debian]
node1 ansible_host=192.168.47.4 ansible_user=sean

[kali]
node2 ansible_host=192.168.49.3 ansible_user=darkcoder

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
