### docker container attach

run a Python container (c1) in detached mode
```console
docker container run --name c1 -it --detach python
```
attach to the c1 container
```console
docker container attach c1
```