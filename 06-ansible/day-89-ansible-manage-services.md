# Day 89: Ansible Manage Services

## Question

Developers are looking for dependencies to be installed and run on Nautilus app servers in
Stratos DC. They have shared some requirements with the DevOps team. Because we are now managing
packages installation and services management using Ansible, some playbooks need to be created
and tested. As per details mentioned below please complete the task:

a. On `jump host` create an Ansible playbook `/home/thor/ansible/playbook.yml` and configure it
to install `vsftpd` on all app servers.

b. After installation make sure to start and enable `vsftpd` service on all app servers.

c. The inventory `/home/thor/ansible/inventory` is already there on `jump host`.

d. Make sure user `thor` should be able to run the playbook on `jump host`.

> `Note:` Validation will try to run playbook using command
> `ansible-playbook -i inventory playbook.yml` so please make sure playbook works this way,
> without passing any extra arguments.

## Solution

```bash
cd /home/thor/ansible

cat inventory
# stapp01 ansible_host=stapp01 ansible_ssh_pass=Ir0nM@n  ansible_user=tony
# stapp02 ansible_host=stapp02 ansible_ssh_pass=Am3ric@  ansible_user=steve
# stapp03 ansible_host=stapp03 ansible_ssh_pass=BigGr33n ansible_user=banner

ls -lah
# -rw-r--r-- 1 thor thor inventory
# -rw-r--r-- 1 thor thor playbook.yml      <- requirement d

ansible all -i inventory -m ping
```

```bash
vi playbook.yml
```

```yaml
---
- name: Install and Start vsftpd server
  hosts: all
  become: true
  tasks:
  - name: Install vsftpd server
    yum:
      name: vsftpd
      state: present

  - name: Enable and Start vsftpd
    service:
      name: vsftpd
      state: started
      enabled: yes
```

```bash
ansible-playbook -i inventory playbook.yml
```

## Why

| Piece | Why |
|:--|:--|
| `yum` with `state: present` | Installs when missing, leaves it alone otherwise, so a second run reports `changed=0`. |
| `state: started` **and** `enabled: yes` | Two separate things. Started is now; enabled is after a reboot. Requirement b asks for both. |
| `become: true` | Installing a package and managing a service are both root-level operations. |

## Notes

- Requirement d is about file ownership on the jump host. `ls -lah` showing `thor thor` on both files is the whole check, and creating them while logged in as thor already satisfies it.
- Same started-versus-enabled distinction as `crond` on Day 6: a unit can be enabled but dead, or running but disabled, and the two are set independently.
- This inventory uses `ansible_ssh_pass`, the older alias for `ansible_password`. Both work.
