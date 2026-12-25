# ansible-plays

Small Ansible playbooks for practising the basics: variables, facts, files and packages.

## Playbooks

| File | What it does |
| --- | --- |
| `hello.yml` | Prints a greeting from a variable |
| `debug.yml` | Prints each host name and IP address |
| `create_dir.yml` | Creates `/mnt/app` with owner `nahid`, group `root`, mode `0770` |
| `webserver.yml` | Installs the latest `tree` package with `yum`, connecting as `sysadmin` |

## How to run

You need Ansible on your machine and SSH access to the target hosts. Make your own inventory file, for example `hosts.ini`:

```ini
server1 ansible_host=192.0.2.10
```

Check first without changing anything, then run:

```bash
ansible-playbook -i hosts.ini create_dir.yml --check
ansible-playbook -i hosts.ini create_dir.yml
```

`create_dir.yml` and `webserver.yml` use `become: yes`, so your user needs sudo (add `-K` if sudo asks for a password). The user `nahid` should exist on the host, or change the owner.
