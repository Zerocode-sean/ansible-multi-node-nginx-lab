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

During initial configuration and deployment, we encountered:

```text
/bin/sh: 1: sudo: not found
```

And later:

```text
Task failed: Missing sudo password
```

**Root causes:**

- Alpine Linux did not have `sudo` installed.
- Alpine used `su` for privilege escalation instead.
- Debian and Kali required their respective sudo passwords when Ansible executed privileged tasks.
- The three managed nodes did not share the same administrative credentials.

**Resolution:**

We configured Alpine's host variables to use `su`:

```yaml
ansible_become_method: su
ansible_become_user: root
```

For Debian and Kali, we retained the default `sudo` privilege-escalation method.

We then used Ansible Vault to encrypt each managed node's individual become password.

Example:

```bash
ansible-vault encrypt_string \
  --ask-vault-pass \
  --name 'ansible_become_password' \
  --prompt
```

The encrypted variable was stored in the corresponding host variables file.

We verified Alpine's privilege escalation using:

```bash
ansible node3 -m command -a "whoami" -b --ask-vault-pass
```

Expected result:

```text
node3 | CHANGED | rc=0 >>
root
```

**Lesson learned:**

SSH authentication and privilege escalation are separate operations.

Different managed nodes can use different privilege-escalation methods and administrative passwords. Ansible Vault provides a way to protect host-specific credentials without storing them in plaintext.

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
    ├── node2.yml
    └── node3.yml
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

## 7. Ansible Vault Decryption Failure

**Symptom:**

Ansible reported:

```text
Vault format unhexlify error: Non-hexadecimal digit found
```

**Investigation:**

The error originated from the encrypted `ansible_become_password` variable in Alpine's host variables file.

The initial Vault variable generation used an incorrect variable name. Subsequent editing also left the encrypted payload in a form Ansible could not decode.

**Resolution:**

We regenerated the encrypted variable using the correct name:

```bash
ansible-vault encrypt_string \
  --ask-vault-pass \
  --name 'ansible_become_password' \
  --prompt
```

We replaced the previous encrypted value with the complete generated output, preserving its structure and encrypted content.

We then successfully tested privilege escalation:

```bash
ansible node3 -m command -a "whoami" -b --ask-vault-pass
```

**Lesson learned:**

Ansible Vault encrypted strings must be stored with their complete generated structure. The variable name, Vault header, block-scalar syntax and encrypted payload must all be preserved.

A variable appearing in inventory output does not necessarily mean its encrypted contents can be decrypted successfully.

---

## 8. Package Manager Compatibility Across Linux Distributions

**Symptom:**

The Nginx installation task failed on Alpine with:

```text
Error executing command: [Errno 2] No such file or directory: b'update'
```

**Root cause:**

The original playbook used:

```yaml
ansible.builtin.apt:
  name: "{{ nginx_package }}"
  state: present
  update_cache: true
```

This module is designed for Debian-based distributions.

Alpine uses APK (Alpine Package Keeper), not APT.

**Resolution:**

We replaced the distribution-specific APT module with Ansible's generic package module:

```yaml
- name: Install Nginx
  ansible.builtin.package:
    name: "{{ nginx_package }}"
    state: present
```

This allowed Ansible to use the appropriate package manager on each managed node.

**Lesson learned:**

The generic `ansible.builtin.package` module is useful when the same package needs to be installed across different Linux distributions.

Distribution-specific package modules remain useful when particular package-manager features are required.

---

## 9. Controller-Side Template Path Error

**Symptom:**

The deployment failed with:

```text
Could not find or access '/templates/index.html' on the Ansible Controller.
```

**Root cause:**

The template task used an incorrect absolute source path:

```yaml
src: /templates/index.html
```

The actual template was stored inside the project's `templates/` directory.

Ansible was looking for the source file on the controller, not on the managed nodes.

**Resolution:**

We used the `playbook_dir` magic variable to construct the correct path:

```yaml
src: "{{ playbook_dir }}/../templates/index.html"
```

The complete task became:

```yaml
- name: Deploy custom Nginx homepage
  ansible.builtin.template:
    src: "{{ playbook_dir }}/../templates/index.html"
    dest: "{{ nginx_web_root }}/index.html"
    owner: root
    group: root
    mode: "0644"
  notify:
    - Reload Nginx
```

**Lesson learned:**

Ansible template sources are resolved on the control node, while the destination refers to the managed node.

Using `playbook_dir` helps create predictable paths independent of the directory from which the playbook is executed.

---

## Final Outcome

The lab has successfully progressed from a two-node deployment to a three-node, multi-distribution Ansible environment.

The current managed nodes are:

| Node | Distribution | Privilege escalation | Package manager |
|---|---|---|---|
| node1 | Debian 13 | sudo | APT |
| node2 | Kali Linux | sudo | APT |
| node3 | Alpine Linux | su | APK |

The deployment successfully completed the following tasks across all three managed nodes:

- SSH-based communication.
- System fact gathering.
- Host-specific privilege escalation.
- Nginx installation.
- Nginx service startup and enablement.
- Cross-distribution package management.

The lab also incorporates:

- Shared configuration through group variables.
- Host-specific configuration through host variables.
- Encrypted credentials using Ansible Vault.
- Jinja2-based HTML generation.
- Handler-based Nginx reloads.
- Automated deployment using a single playbook.

Pre-commit and Ansible Lint checks are passing, and the project has a GitHub Actions CI workflow.

**Next development milestone:** Refactor the existing Nginx deployment into a reusable Ansible role, while retaining support for all three Linux distributions.
