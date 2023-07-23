### Ping
```
ansible -m ping localhost
```
```
ansible -m ansible.builtin.ping localhost
```

***

### Create a File
```
ansible -m ansible.builtin.file --args "dest=hello.txt state=touch" localhost
```
***

### Create a Directory
```
ansible -m ansible.builtin.file --args "dest=hello state=directory" localhost
```
```console
omidmohajerani@OM Ansible % ansible -m ansible.builtin.file --args "dest=hello state=directory" localhost
localhost | CHANGED => {
    "changed": true,
    "gid": 20,
    "group": "staff",
    "mode": "0755",
    "owner": "omidmohajerani",
    "path": "hello",
    "size": 64,
    "state": "directory",
    "uid": 501
}
```

***

### Get Help
```
ansible-doc file 
```
![ansible-doc](https://github.com/Omid-Mohajerani/Ansible/blob/main/screenshots/002_ansible-doc.png?raw=true)

***

### Copy
```
ansible -m copy -a "dest=hello content=world" localhost
```
![](https://github.com/Omid-Mohajerani/Ansible/blob/main/screenshots/003_Ansible_copy.png?raw=true)
***

### Check Mode
```
ansible -m copy -a "dest=hello content=world" localhost --check
```
![](https://github.com/Omid-Mohajerani/Ansible/blob/main/screenshots/004_Ansible_check_mode.png?raw=true)
***

### Diff Mode
```
ansible -m copy -a "dest=hello content=world" localhost --check --diff
```
![](https://github.com/Omid-Mohajerani/Ansible/blob/main/screenshots/005_Ansible_diff_mode.png?raw=true)
***

### timezone
```
sudo ansible -m timezone -a "name=Europe/Berlin" localhost
```
![](https://github.com/Omid-Mohajerani/Ansible/blob/main/screenshots/006_Ansible_timezone.png?raw=true)
***

### command
```
ansible -m command -a 'date' localhost
```
![](https://github.com/Omid-Mohajerani/Ansible/blob/main/screenshots/007_Ansible_command.png?raw=true)

***

### ansible-config dump
```
ansible-config dump --only-changed
```
![](https://github.com/Omid-Mohajerani/Ansible/blob/main/screenshots/008_ansible-config-dump.png?raw=true)

***

### ansible-inventory
```
ansible-inventory --list
```
![](https://github.com/Omid-Mohajerani/Ansible/blob/main/screenshots/009_ansible-inventory.png?raw=true)
```
ansible-inventory --list --yaml
```
OUTPUT:
```console
omidmohajerani@OM Ansible % ansible-inventory --list --yaml
all:
  children:
    ungrouped:
      hosts:
        68.183.76.59: {}
```
***
### -u
```
ansible -m ping  -u=root all
```
OUTPUT:
```console
68.183.76.59 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python"
    },
    "changed": false,
    "ping": "pong"
}
```
***
### Get facts
```
ansible -m setup all -u root
```
we can filter the facts
```
ansible -m setup all -u root -a "filter=ansible_distribution*"
```
OUTPUT:
```console
omidmohajerani@OM Ansible % ansible -m setup all -u root -a "filter=ansible_distribution*"
68.183.76.59 | SUCCESS => {
    "ansible_facts": {
        "ansible_distribution": "CentOS",
        "ansible_distribution_file_parsed": true,
        "ansible_distribution_file_path": "/etc/redhat-release",
        "ansible_distribution_file_variety": "RedHat",
        "ansible_distribution_major_version": "7",
        "ansible_distribution_release": "Core",
        "ansible_distribution_version": "7.9",
        "discovered_interpreter_python": "/usr/bin/python"
    },
    "changed": false
}
```
***
###  ansible-doc -t keyword 
```
ansible-doc -t keyword hosts
```
OUTPUT:
```console
omidmohajerani@OM Ansible % ansible-doc -t keyword hosts
hosts:
  applies_to:
  - Play
  description: A list of groups, hosts or host pattern that translates into a list
    of hosts that are the play's target.
  priority: -2
  template: explicit
  type: list
```