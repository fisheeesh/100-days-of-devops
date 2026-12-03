# Day 92: Managing Jinja2 Templates Using Ansible

## Question

One of the Nautilus DevOps team members is working on to develop a role for `httpd` installation
and configuration. Work is almost completed, however there is a requirement to add a jinja2
template for `index.html` file. Additionally, the relevant task needs to be added inside the role.
The inventory file `~/ansible/inventory` is already present on `jump host` that can be used.
Complete the task as per details mentioned below:

a. Update `~/ansible/playbook.yml` playbook to run the `httpd` role on `App Server 1`.

b. Create a jinja2 template `index.html.j2` under `/home/thor/ansible/role/httpd/templates/`
directory and add a line `This file was created using Ansible on <respective server>` (for example
`This file was created using Ansible on stapp01` in case of `App Server 1`). Also please make sure
not to hard code the server name inside the template. Instead, use `inventory_hostname` variable
to fetch the correct value.

c. Add a task inside `/home/thor/ansible/role/httpd/tasks/main.yml` to copy this template on
`App Server 1` under `/var/www/html/index.html`. Also make sure that `/var/www/html/index.html`
file's permissions are `0644`.

d. The user/group owner of `/var/www/html/index.html` file must be respective sudo user of the
server (for example `tony` in case of `stapp01`).

> `Note:` Validation will remove `httpd` and `/var/www/html/index.html` from `App Server 1` and
> then run your playbook from scratch using the command `ansible-playbook -i inventory
> playbook.yml`, so please make sure the playbook works this way without passing any extra
> arguments. Everything is graded from the result of that run.

## Solution

```bash
cd /home/thor/ansible
cat inventory
vi playbook.yml
```

```yaml
---
- hosts: stapp01
  become: true
  roles:
    - role/httpd
```

The template:

```bash
vi role/httpd/templates/index.html.j2
```

```jinja
This file was created using Ansible on {{ inventory_hostname }}
```

The role task:

```bash
vi role/httpd/tasks/main.yml
```

```yaml
---
- name: install the latest version of HTTPD
  yum:
    name: httpd
    state: latest

- name: Start service httpd
  service:
    name: httpd
    state: started

- name: Create index.html by using template
  template:
    src: index.html.j2
    dest: /var/www/html/index.html
    mode: '0644'
    owner: "{{ ansible_user }}"
    group: "{{ ansible_user }}"
```

```bash
ansible-playbook -i inventory playbook.yml --syntax-check
ansible-playbook -i inventory playbook.yml

curl stapp01
# This file was created using Ansible on stapp01
```

## Why

| Piece | Why |
|:--|:--|
| `{{ inventory_hostname }}` in the template | Requirement b forbids hard coding the name. This is the key from the inventory, so it renders `stapp01` without needing a gathered fact. |
| `template` rather than `copy` | `template` renders the Jinja2 before transferring. `copy` would ship the literal `{{ inventory_hostname }}` text to the server. |
| `src: index.html.j2` with no path | Inside a role, `template` looks in that role's own `templates/` directory, so the bare filename is enough. |
| `owner`/`group` as `{{ ansible_user }}` | Requirement d wants the host's sudo user, and the inventory already holds it per host. |

## Notes

- **`hosts` must be `stapp01`.** Validation strips httpd and `/var/www/html/index.html` from App Server 1 and reruns the playbook from scratch, so a play aimed at any other host grades as a fail even if an earlier run looked fine.
- The play needs `become: true`. Installing httpd and writing under `/var/www/html` are both root operations, and the role tasks here carry no `become` of their own.
- `state: latest` upgrades whenever a newer build exists, so it can keep reporting `changed`. `present` is the idempotent choice. Either passes this task, because validation always starts from a clean host.
- `inventory_hostname` is the inventory key rather than a gathered fact, which is the same reason it beats `ansible_hostname` for the dict lookups on Day 90.
