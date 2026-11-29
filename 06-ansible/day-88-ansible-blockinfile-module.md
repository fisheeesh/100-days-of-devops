# Day 88: Ansible Blockinfile Module

## Question

The Nautilus DevOps team wants to install and set up a simple `httpd` web server on all app
servers in `Stratos DC`. Additionally, they want to deploy a sample web page for now using
Ansible only. Therefore, write the required playbook to complete this task. Find more details
about the task below.

We already have an `inventory` file under `/home/thor/ansible` directory on `jump host`. Create a
`playbook.yml` under `/home/thor/ansible` directory on `jump host` itself.

1. Using the playbook, install `httpd` web server on all app servers. Additionally, make sure its
   service should up and running.
2. Using `blockinfile` Ansible module add some content in `/var/www/html/index.html` file. Below
   is the content:

   `Welcome to XfusionCorp!`

   `This is  Nautilus sample file, created using Ansible!`

   `Please do not modify this file manually!`
3. The `/var/www/html/index.html` file's user and group `owner` should be `apache` on all app
   servers.
4. The `/var/www/html/index.html` file's permissions should be `0755` on all app servers.

> `Note:`
>
> i. Validation will try to run the playbook using command
> `ansible-playbook -i inventory playbook.yml` so please make sure the playbook works this way
> without passing any extra arguments.
>
> ii. Do not use any custom or empty `marker` for `blockinfile` module.

## Solution

```bash
cd /home/thor/ansible
vi playbook.yml
```

```yaml
---
- name: Install httpd and create index.html file
  hosts: all
  become: true
  tasks:
  - name: Install httpd package
    yum:
      name: httpd
      state: present

  - name: Start and enable httpd service
    service:
      name: httpd
      state: started
      enabled: yes

  - name: Create a custom index.html
    blockinfile:
      create: yes
      path: /var/www/html/index.html
      block: |
        Welcome to XfusionCorp!

        This is  Nautilus sample file, created using Ansible!

        Please do not modify this file manually!
      owner: apache
      group: apache
      mode: '0755'
```

Check the syntax, then run it:

```bash
ansible-playbook playbook.yml --syntax-check
# [WARNING]: provided hosts list is empty, only localhost is available...
# no inventory was passed, so `all` matched nothing

ansible-playbook -i inventory playbook.yml --syntax-check
# playbook: playbook.yml

ansible-playbook -i inventory playbook.yml
```

Verify on a host:

```bash
ssh banner@stapp03
sudo systemctl status httpd          # active (running)
ls -lah /var/www/html/
# -rwxr-xr-x 1 apache apache 179 Nov 29 07:44 index.html
```

## Why

| Piece | Why |
|:--|:--|
| `blockinfile` rather than `copy` | It manages a marked block as one unit, so re-running updates that block in place instead of appending the text again. |
| `create: yes` | The default is `no`, which makes the task fail when the file does not exist. A fresh httpd install may have no `index.html` at all. |
| Leaving the markers alone (note ii) | `blockinfile` wraps the block in `# BEGIN ANSIBLE MANAGED BLOCK` and `# END ANSIBLE MANAGED BLOCK` comments so it can find the block next time. Those defaults are what validation looks for. |
| `state: started` plus `enabled: yes` | Requirement 1 asks for running. `enabled` additionally brings it back after a reboot. |

## Notes

- `--syntax-check` without `-i` warns that the hosts list is empty, because `all` matches nothing when there is no inventory. Pass `-i inventory` for the check to mean anything.
- `block: |` keeps the text exactly as typed, including the double space in "This is  Nautilus" and any blank lines. Copy the content straight from the task rather than retyping it.
- `owner`, `group` and `mode` on the `blockinfile` task apply to the file itself, so requirements 3 and 4 need no separate `file` task.
- The markers mean a second run finds the existing block and reports `changed=0` rather than duplicating the content.
