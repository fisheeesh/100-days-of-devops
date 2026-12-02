# Day 91: Ansible Lineinfile Module

## Question

The Nautilus DevOps team want to install and set up a simple `httpd` web server on all app servers
in `Stratos DC`. They also want to deploy a sample web page using Ansible. Therefore, write the
required playbook to complete this task as per details mentioned below.

We already have an `inventory` file under `/home/thor/ansible` directory on `jump host`. Write a
playbook `playbook.yml` under `/home/thor/ansible` directory on `jump host` itself. Using the
playbook perform below given tasks:

1. Install `httpd` web server on all app servers, and make sure its service is up and running.
2. Create a file `/var/www/html/index.html` with content:

   `This is a Nautilus sample file, created using Ansible!`
3. Using `lineinfile` Ansible module add some more content in `/var/www/html/index.html` file.
   Below is the content:

   `Welcome to xFusionCorp Industries!`

   Also make sure this new line is added at the top of the file.
4. The `/var/www/html/index.html` file's user and group `owner` should be `apache` on all app
   servers.
5. The `/var/www/html/index.html` file's permissions should be `0655` on all app servers.

> `Note:` Validation will try to run the playbook using command
> `ansible-playbook -i inventory playbook.yml` so please make sure the playbook works this way
> without passing any extra arguments.

## Solution

```bash
cd /home/thor/ansible
ansible all -i inventory -m ping
vi playbook.yml
```

```yaml
---
- name: Install httpd service and create custom index.html file
  hosts: all
  become: true
  tasks:
  - name: Install httpd service
    yum:
      name: httpd
      state: present

  - name: Start and enable httpd service
    service:
      name: httpd
      state: started
      enabled: yes

  - name: Create custom index.html
    copy:
      dest: /var/www/html/index.html
      content: This is a Nautilus sample file, created using Ansible!
      force: no

  - name: Add new line at the top of index.html
    lineinfile:
      path: /var/www/html/index.html
      line: Welcome to xFusionCorp Industries!
      insertbefore: BOF
      owner: apache
      group: apache
      mode: '0655'
```

```bash
ansible-playbook -i inventory playbook.yml --syntax-check
ansible-playbook -i inventory playbook.yml
```

Verify:

```bash
ssh tony@stapp01
sudo systemctl status httpd

curl localhost
# Welcome to xFusionCorp Industries!
# This is a Nautilus sample file, created using Ansible!
```

## Why

| Piece | Why |
|:--|:--|
| `copy` with `content:` | Writes the file straight from the playbook, with no source file needed on the control node. |
| `insertbefore: BOF` | Requirement 3 says the new line goes at the top. BOF is beginning of file; without it `lineinfile` appends to the end. |
| `owner`, `group` and `mode` on the lineinfile task | Those attributes apply to the file itself, so the last task to touch it leaves the required ownership and permissions. |
| `force: no` on the copy | Makes it create-only. See the first note: without it, the two file tasks undo each other on every run. |

## Notes

- **Without `force: no` the two tasks fight.** `copy` with `content` enforces exact file contents, so on a second run it rewrites the file back to the single line, and `lineinfile` then puts the Welcome line back. The end state is correct every time, but both tasks report `changed` forever. `force: no` makes `copy` write only when the file is absent, which restores the `changed=0` second run you have seen since Day 82.
- `curl localhost` is the better check than `ls`, because requirement 3 is about line **order** and only the output shows it.
- `0655` is an odd mode (`rw-r-xr-x`), but it is what the task asks for.
- `lineinfile` matches on the whole line, so a second run finds the line already present and leaves it alone rather than adding a duplicate.
