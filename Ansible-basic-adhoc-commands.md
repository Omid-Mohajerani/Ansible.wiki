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


***

### Copy
```
ansible -m copy -a "dest=hello content=world" localhost
```
```console
omidmohajerani@OM Ansible % ansible -m copy -a "dest=hello content=world" localhost
localhost | CHANGED => {
    "changed": true,
    "checksum": "7c211433f02071597741e6ff5a8ea34789abbf43",
    "dest": "./hello",
    "gid": 20,
    "group": "staff",
    "md5sum": "7d793037a0760186574b0282f2f435e7",
    "mode": "0644",
    "owner": "omidmohajerani",
    "size": 5,
    "src": "/Users/omidmohajerani/.ansible/tmp/ansible-tmp-1690131107.305643-79569-229553537072073/source",
    "state": "file",
    "uid": 501
}
omidmohajerani@OM Ansible % cat hello
world%
```
***

### Check Mode
```
ansible -m copy -a "dest=hello content=world" localhost --check
```
```console
omidmohajerani@OM Ansible % cat hello
world%
omidmohajerani@OM Ansible % ansible -m copy -a "dest=hello content=omid" localhost --check
localhost | CHANGED => {
    "changed": true
}
omidmohajerani@OM Ansible % cat hello
world%
omidmohajerani@OM Ansible %
```
***

### Diff Mode
```
ansible -m copy -a "dest=hello content=world" localhost --check --diff
```
```console
omidmohajerani@OM Ansible % cat hello
world%
omidmohajerani@OM Ansible % ansible -m copy -a "dest=hello content=omid" localhost --check --diff
--- before: hello
+++ after: /Users/omidmohajerani/.ansible/tmp/ansible-local-79719y9s1v_rl/tmpy_rxmx63
@@ -1 +1 @@
-world
\ No newline at end of file
+omid
\ No newline at end of file

localhost | CHANGED => {
    "changed": true
}
omidmohajerani@OM Ansible % cat hello
world%
omidmohajerani@OM Ansible %
```
***

### timezone
```
ansible -m timezone -a "name=Europe/Berlin" 
```

***

### command
```
ansible -m command -a 'date' localhost
```
```console
omidmohajerani@OM Ansible % ansible -m command -a 'date' localhost
localhost | CHANGED | rc=0 >>
Sun Jul 23 18:57:17 CEST 2023
```

***

### ansible-config dump
```
ansible-config dump --only-changed
```
```console
omidmohajerani@OM Ansible % ansible-config dump --only-changed
CONFIG_FILE() = /Users/omidmohajerani/Ansible/ansible.cfg
DEFAULT_HOST_LIST(/Users/omidmohajerani/Ansible/ansible.cfg) = ['/Users/omidmohajerani/Ansible/my_inventory']
```

***

### ansible-inventory
```
ansible-inventory --list
```
```console
omidmohajerani@OM Ansible % ansible-inventory --list
{
    "_meta": {
        "hostvars": {}
    },
    "all": {
        "children": [
            "ungrouped"
        ]
    },
    "ungrouped": {
        "hosts": [
            "68.183.76.59"
        ]
    }
}
omidmohajerani@OM Ansible % ansible-inventory --graph
@all:
  |--@ungrouped:
  |  |--68.183.76.59
omidmohajerani@OM Ansible %
```
```
ansible-inventory --list --yaml
```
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
***
### ansible-galaxy 
#### collection list
```
ansible-galaxy collection list
```
#### collection install
```
ansible-galaxy collection install community.general
```
***
### forks
```console
ansible -m ping --forks 1 all
```
### Get Ansible Facts
```console
ansible -i inventory/test/ 192.168.0.1 -m ansible.builtin.setup
```
```console
omid@Ansilbe$ ansible -i inventory/test/ 192.168.0.1 -m ansible.builtin.setup | grep os_family
        "ansible_os_family": "RedHat",
omid@Ansilbe$ ansible -i inventory/test/ 192.168.0.1 -m ansible.builtin.setup | grep ansible_distribution_major_version
        "ansible_distribution_major_version": "8",
```