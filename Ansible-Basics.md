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
ansible -m ansible.builtin.file --args "dest=hello.txt state=directory" localhost
```
