# Day 93: Using Ansible Conditionals

## Question

The Nautilus DevOps team had a discussion about, how they can train different team members to use
Ansible for different automation tasks. There are numerous ways to perform a particular task using
Ansible, but we want to utilize each aspect that Ansible offers. The team wants to utilise
Ansible's conditionals to perform the following task:

An `inventory` file is already placed under `/home/thor/ansible` directory on `jump host`, with
all the `Stratos DC app servers` included.

Create a playbook `/home/thor/ansible/playbook.yml` and make sure to use Ansible's `when`
conditionals statements to perform the below given tasks.

1. Copy `blog.txt` file present under `/usr/src/finance` directory on `jump host` to
   `App Server 1` under `/opt/finance` directory. Its user and group owner must be user `tony` and
   its permissions must be `0744`.
2. Copy `story.txt` file present under `/usr/src/finance` directory on `jump host` to
   `App Server 2` under `/opt/finance` directory. Its user and group owner must be user `steve`
   and its permissions must be `0744`.
3. Copy `media.txt` file present under `/usr/src/finance` directory on `jump host` to
   `App Server 3` under `/opt/finance` directory. Its user and group owner must be user `banner`
   and its permissions must be `0744`.

> `NOTE:` You can use `ansible_nodename` variable from gathered facts with `when` condition.
> Additionally, please make sure you are running the play for all hosts i.e use `- hosts: all`.
>
> `Note:` Validation will try to run the playbook using command
> `ansible-playbook -i inventory playbook.yml`, so please make sure the playbook works this way
> without passing any extra arguments.

## Solution

Check what the fact actually holds before writing a condition against it:

```bash
cd /home/thor/ansible
ansible all -i inventory -m ping
ansible all -i inventory -m setup -a 'filter=ansible_nodename'
```

```bash
vi playbook.yml
```

```yaml
---
- hosts: all
  become: true
  tasks:
  - name: Copy blog.txt to App Server 1
    copy:
      src: /usr/src/finance/blog.txt
      dest: /opt/finance/blog.txt
      owner: "{{ ansible_user }}"
      group: "{{ ansible_user }}"
      mode: '0744'
    when: ansible_nodename == 'stapp01'

  - name: Copy story.txt to App Server 2
    copy:
      src: /usr/src/finance/story.txt
      dest: /opt/finance/story.txt
      owner: "{{ ansible_user }}"
      group: "{{ ansible_user }}"
      mode: '0744'
    when: ansible_nodename == 'stapp02'

  - name: Copy media.txt to App Server 3
    copy:
      src: /usr/src/finance/media.txt
      dest: /opt/finance/media.txt
      owner: "{{ ansible_user }}"
      group: "{{ ansible_user }}"
      mode: '0744'
    when: ansible_nodename == 'stapp03'
```

```bash
ansible-playbook -i inventory playbook.yml --syntax-check
ansible-playbook -i inventory playbook.yml

ssh tony@stapp01
ls -l /opt/finance
# -rwxr--r-- 1 tony tony blog.txt
```

## Why

| Piece | Why |
|:--|:--|
| `when: ansible_nodename == 'stapp01'` | The play runs against every host, so each task needs a condition saying where it actually applies. Hosts that do not match report `skipping`. |
| `- hosts: all` | The task's NOTE requires it. Targeting is done by the conditionals, not by the host list. |
| `owner`/`group` as `{{ ansible_user }}` | Each host's required owner is its own login user, which the inventory already holds. |
| `become: true` | `/opt` is root-owned, so writing there needs escalation on every host. |

## Notes

- `ansible all -i inventory -m setup -a 'filter=ansible_nodename'` shows what the fact holds before you write a condition against it. Guessing is how a `when` clause ends up false everywhere while the play still reports success.
- The task names `ansible_nodename`, so use it here. It is a **gathered fact**, which means facts must be collected for the condition to work at all. `inventory_hostname` needs no gathering and is the better default elsewhere, as on Day 90 and Day 92.
- Two shapes for the same problem: three tasks each with a `when`, as here, or one task reading a per-host dict, as on Day 90. The dict scales better with more hosts; explicit tasks read more plainly at three.
- `/opt/finance` has to exist on each host already, since `copy` will not create a missing parent directory.
