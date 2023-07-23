### docker container attach

run a Python container (c1) in detached mode
```console
docker container run --name c1 -it --detach python
```
attach to the c1 container
```console
docker container attach mycontainername
```
For detaching we need to use Ctrl + P + Q 
*** 
### attach using bash
```console
docker container exec -i -t mycontainername bash
```
***
### Ansible docker examples 
#### loop
```yml
# docker container run --name c1 -it --detach python 

- name: Create containers to use as ansible managed nodes
  hosts: localhost
  
  tasks:
    - name: Create a container
      community.docker.docker_container:
        name: c1
        image: python
        interactive: true
        tty: true
    - name : Create 2 debian 12 containers
      community.docker.docker_container:
        name: "{{ item }}"
        image: debian:12
        interactive: true
        tty: true
      loop:
        - d1
        - d2
```
```
- name: Create containers to use as ansible managed nodes
  hosts: localhost
  
  tasks:
    - name: Create a container
      community.docker.docker_container:
        name: c1
        image: python
        interactive: true
        tty: true
    - name: Create 4 debian 12 containers
      community.docker.docker_container:
        name: "d{{ item }}"
        image: debian:12
        interactive: true
        tty: true
      loop: "{{ range(1, 5) }}"
```