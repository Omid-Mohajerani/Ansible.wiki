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
![Ansibe Creating folder](https://raw.githubusercontent.com/Omid-Mohajerani/Ansible/main/screenshots/001_Ansible_creating_directory.png)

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
![](https://github.com/Omid-Mohajerani/Ansible/blob/main/screenshots/010_ansible-inventory-yaml.png?raw=true)
***
### -u
```
ansible -m ping  -u=root all
```
![](https://github.com/Omid-Mohajerani/Ansible/blob/main/screenshots/011_ansible_user.png?raw=true)
***
### Get facts
```
ansible -m setup all -u root
```
we can filer the facts
```
ansible -m setup all -u root -a "filter=ansible_distribution*"
```