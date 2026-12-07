# Troubleshooting and Lessons Learned

This document records technical challenges encountered while building the Ansible Multi-Node Nginx Lab, including their causes, resolutions and lessons learned.

## 1. SSH Authentication Failure

**Symptom:**

SSH public key installation using `ssh-copy-id` initially returned:

```text
Permission denied
```

**Investigation:**

The control node could not authenticate successfully against the managed node using the intended credentials.

**Resolution:**

We verified the managed-node SSH credentials and configured public key authentication successfully.

**Lesson learned:**

SSH connectivity should be established and tested independently before introducing Ansible automation.

---

## 2. Privilege Escalation Failures

**Symptoms:**

Ansible initially reported:

```text
/bin/sh: 1: sudo: not found
```

On the second managed node, it reported:

```text
Task failed: Missing sudo password
```

**Root causes:**

- Debian did not initially have the required sudo configuration.
- The Kali managed node required a privilege escalation password.

**Resolution:**

On Debian, we installed and configured sudo, added the managed user to the sudo group and verified privilege escalation.

On Kali, we verified sudo access for the managed user.

We subsequently executed the playbook using:

```bash
ansible-playbook playbooks/nginx-deploy.yml -K
```

**Lesson learned:**

Successful SSH authentication does not automatically grant administrative privileges. Ansible privilege escalation must be configured independently.

---

## 3. Ansible Variable Resolution Failure

**Symptom:**

The Nginx deployment failed with:

```text
'nginx_package' is undefined
```

**Investigation:**

The variables were defined in a group variables file, but Ansible was not loading them during playbook execution.

We initially identified a mismatch between the inventory group name and the group variables filename.

Further investigation showed that the group variables directory also needed to be associated correctly with the inventory source.

**Resolution:**

We organized the variables alongside the inventory:

```text
inventory/
├── hosts.ini
├── group_vars/
│   └── linux_servers.yml
└── host_vars/
    ├── node1.yml
    └── node2.yml
```

We verified variable resolution using:

```bash
ansible-inventory --host node1
```

**Lesson learned:**

Ansible variable discovery depends on inventory and playbook directory conventions. Correct YAML syntax alone does not guarantee that variables will be loaded.

---

## 4. YAML Parsing Error in the Playbook

**Symptom:**

The playbook initially failed to parse a Jinja2 variable expression.

**Root cause:**

The variable expression was not quoted:

```yaml
name: {{ nginx_package }}
```

**Resolution:**

We corrected it to:

```yaml
name: "{{ nginx_package }}"
```

**Lesson learned:**

Jinja2 expressions used as YAML scalar values should be quoted to avoid YAML parsing ambiguity.

---

## 5. Ansible Lint Python Version Compatibility

**Symptom:**

The Ansible Lint pre-commit hook initially failed because its environment attempted to use Python 3.13, which was unavailable on the control node.

**Root cause:**

The hook's configured Python interpreter did not match the available Python environment.

**Resolution:**

We explicitly configured the Ansible Lint hook to use Python 3.12:

```yaml
- repo: https://github.com/ansible/ansible-lint
  rev: v25.12.2
  hooks:
    - id: ansible-lint
      language_version: python3.12
```

**Lesson learned:**

Tooling environments and interpreter versions should be managed explicitly to avoid environment-dependent failures.

---

## 6. Empty Playbooks Detected by Ansible Lint

**Symptom:**

Ansible Lint reported:

```text
syntax-check[empty-playbook]
```

**Root cause:**

The initial project skeleton contained empty playbook files.

**Resolution:**

We populated the deployment playbook with actual Ansible tasks and retained the system information playbook for implementation.

**Lesson learned:**

Project scaffolding should distinguish between planned files and valid, executable automation.

---

## Final Outcome

All major issues encountered during the initial deployment were resolved.

The lab now supports:

- SSH-based communication with both managed nodes.
- Privilege escalation through Ansible.
- Automated Nginx installation.
- Shared configuration through group variables.
- Host-specific configuration through host variables.
- Jinja2-based HTML generation.
- Handler-based Nginx reloads.
- Remote HTTP verification.

Pre-commit and Ansible Lint checks are passing.
