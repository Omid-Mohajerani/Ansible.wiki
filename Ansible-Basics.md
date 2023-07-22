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