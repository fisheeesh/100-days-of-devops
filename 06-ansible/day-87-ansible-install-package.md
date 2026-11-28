# Day 87: Ansible Install Package

## Question

The Nautilus Application development team wanted to test some applications on app servers in
`Stratos Datacenter`. They shared some pre-requisites with the DevOps team, and packages need to
be installed on app servers. Since we are already using Ansible for automating such tasks, please
perform this task using Ansible as per details mentioned below:

1. Create an inventory file `/home/thor/playbook/inventory` on `jump host` and add all app servers
   in it.
2. Create an Ansible playbook `/home/thor/playbook/playbook.yml` to install `chrony` package on
   `all app servers` using Ansible `yum` module.
3. Make sure user `thor` should be able to run the playbook on `jump host`.

> `Note:` Validation will try to run playbook using command
> `ansible-playbook -i inventory playbook.yml` so please make sure playbook works this way,
> without passing any extra arguments.

## Solution

```bash
cd /home/thor/playbook
vi inventory
```

```ini
[app_servers]
stapp01 ansible_user=tony ansible_password="Ir0nM@n"
stapp02 ansible_user=steve ansible_password="Am3ric@"
stapp03 ansible_user=banner ansible_password="BigGr33n"
```

```bash
ansible all -i inventory -m ping
```

```bash
vi playbook.yml
```

```yaml
---
- name: Install chrony on all app servers
  hosts: all
  become: true
  tasks:
    - name: Install chrony package
      yum:
        name: chrony
        state: present
```

```bash
ansible-playbook -i inventory playbook.yml
# changed the first time, changed=0 on a second run
```

## Why

| Piece | Why |
|:--|:--|
| `yum` with `state: present` | Installs the package if it is missing and leaves it alone if it is already there, which is what makes a second run report `changed=0`. |
| `become: true` | Installing a package writes system-wide, so it needs root on each host. |
| `hosts: all` | Requirement 2 says all app servers, and every host in this inventory is one. |
| Ping before the playbook | Confirms all three credentials work before starting a task that takes real time on each host. |

## Notes

- `state: present` against `state: latest`: present leaves an already-installed package untouched, while latest upgrades it whenever a newer version exists and so can keep reporting `changed`. The task asks for installed, so present is the right one.
- Requirement 3 is about where the files live. Created under `/home/thor/playbook` while logged in as thor, they are already thor's to run, with no sudo needed on the jump host.
- The `yum` module drives dnf underneath on RHEL 9. `ansible.builtin.dnf` is the current name, but the task explicitly says to use the yum module.
- Name tasks for what they do. The `name:` is what appears in the run output, so a leftover label from another playbook makes a failed run harder to read.
