# Day 90: Managing ACLs Using Ansible

## Question

There are some files that need to be created on all app servers in `Stratos DC`. The Nautilus
DevOps team want these files to be owned by user `root` only however, they also want that the app
specific user to have a set of permissions on these files. All tasks must be done using Ansible
only, so they need to create a playbook. Below you can find more information about the task.

Create a playbook named `playbook.yml` under `/home/thor/ansible` directory on `jump host`, an
`inventory` file is already present under `/home/thor/ansible` directory on `Jump Server` itself.

1. Create an empty file `blog.txt` under `/opt/sysops/` directory on app server 1. Set some `acl`
   properties for this file. Using `acl` provide `read '(r)'` permissions to `group tony` (i.e
   `entity` is `tony` and `etype` is `group`).
2. Create an empty file `story.txt` under `/opt/sysops/` directory on app server 2. Set some `acl`
   properties for this file. Using `acl` provide `read + write '(rw)'` permissions to `user steve`
   (i.e `entity` is `steve` and `etype` is `user`).
3. Create an empty file `media.txt` under `/opt/sysops/` on app server 3. Set some `acl`
   properties for this file. Using `acl` provide `read + write '(rw)'` permissions to
   `group banner` (i.e `entity` is `banner` and `etype` is `group`).

> `Note:` Validation will try to run the playbook using command
> `ansible-playbook -i inventory playbook.yml` so please make sure the playbook works this way,
> without passing any extra arguments.

## Solution

```bash
cd /home/thor/ansible
ansible all -i inventory -m ping
vi playbook.yml
```

```yaml
---
- name: Create empty file and set ACLs
  hosts: all
  become: true

  # each host needs different values, so keep them in a dict keyed by host
  vars:
    acl_data:
      stapp01:
        path: /opt/sysops/blog.txt
        etype: group
        permissions: r
      stapp02:
        path: /opt/sysops/story.txt
        etype: user
        permissions: rw
      stapp03:
        path: /opt/sysops/media.txt
        etype: group
        permissions: rw

  tasks:
  - name: Create an empty file
    file:
      path: "{{ acl_data[inventory_hostname].path }}"
      state: touch
    # blog.txt belongs on stapp01 only, so skip any host not in the dict
    when: inventory_hostname in acl_data

  - name: Set ACLs on the file
    acl:
      # full path of the file the permissions apply to
      path: "{{ acl_data[inventory_hostname].path }}"
      entity: "{{ ansible_user }}"
      etype: "{{ acl_data[inventory_hostname].etype }}"
      permissions: "{{ acl_data[inventory_hostname].permissions }}"
      state: present
    when: inventory_hostname in acl_data
```

```bash
ansible-playbook -i inventory playbook.yml
```

Verify on a host:

```bash
ssh tony@stapp01
getfacl /opt/sysops/blog.txt
# group:tony:r--
```

## Why

| Piece | Why |
|:--|:--|
| A `vars` dict keyed by host | Each server needs a different file, etype and permission set. One dict lets a single pair of tasks cover all three, instead of six tasks with `when` clauses on each. |
| `become: true` | `/opt` is root-owned, and the task wants the files owned by root. |
| `entity: "{{ ansible_user }}"` | The entity is tony, steve and banner, which is each host's own login user and already in the inventory. |
| `state: present` on `acl` | Adds the ACL entry without touching the file's normal owner or mode, which is what "owned by root but readable by the app user" means. |

## Notes

- Prefer `inventory_hostname` over `ansible_hostname`. The first is the name from your inventory file; the second is a gathered fact reporting what the machine calls itself. If the two ever differ, every `when` quietly evaluates false and the playbook does nothing while still reporting success.
- Same caveat as Day 85 on `{{ ansible_user }}`: it works only because the entity happens to equal the login user. A different entity would need its own key in the dict.
- The `acl` module needs `setfacl` on the target, from the `acl` package. Without it the task fails complaining about the missing binary.
- `/opt/sysops` has to exist before the touch. It does in this lab, but a `file: state=directory` task ahead of it makes the playbook safe to run anywhere.
